# ARCHITECTURAL_BRIEF: airflow
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/apache/airflow.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 9232 analyzed artifact(s), 1032897 LOC.
- **Load-bearing artifact:** `providers/common/compat/src/airflow/providers/common/compat/sdk.py` -- 1217 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `clients/python/README.md` -- pulls in 157 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `dev/breeze/src/airflow_breeze/commands/pr_commands.py` at magnitude 12762.52 (structural weight, not risk).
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
| Total Artifacts | 12060 |
| Analyzed Artifacts (Scanned) | 9232 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2828 |
| Total LOC | 1032897 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 76.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5814 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.099 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.5999 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 562 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 6917 | 888717 | 74.9% |
| TYPESCRIPT | 776 | 51190 | 8.4% |
| JSON | 382 | 40031 | 4.1% |
| PLAINTEXT | 319 | 0 | 3.5% |
| YAML | 285 | 27750 | 3.1% |
| XML | 166 | 10 | 1.8% |
| MARKDOWN | 131 | 0 | 1.4% |
| SHELL | 88 | 3679 | 1.0% |
| JAVASCRIPT | 51 | 3773 | 0.6% |
| GO | 43 | 3686 | 0.5% |
| DOCKERFILE | 23 | 2155 | 0.2% |
| HTML | 20 | 611 | 0.2% |
| SQLITE | 11 | 54 | 0.1% |
| CSS | 11 | 11013 | 0.1% |
| CSV | 4 | 108 | 0.0% |
| HCL | 3 | 40 | 0.0% |
| PROTO | 1 | 46 | 0.0% |
| JAVA | 1 | 34 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 9232 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 39%, Large Core Modules (2) 15%, Declarative / Non-Code 12%, Large Core Modules (3) 7%, Many-Argument Workhorses Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 8775 | 95.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 450 | 4.9% |
| Static: Minified & Vendor Opaque Mass | 7 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2828*

**Composition by Extension & Reason:**
- `.rst`: 1349x Excluded (Unsupported Extension: '.rst'), 142x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 510x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 275x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 12x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: '.kubernetes-helm-yaml')
- `.txt`: 119x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 104x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Machine-Generated Source Code Signature: 75 LOC)
- `.yaml`: 16x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: pods), 3x Zero-Density Threshold (LOC: 83, Signals: 0)
- `.jinja2`: 31x Unsupported Format (.jinja2), 4x Excluded (Unsupported Extension: '.jinja2')
- `.py`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 76 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 2072 LOC)
- `.njk`: 20x Unsupported Format (.njk)
- `.go`: 2x Excluded (Machine-Generated Source Code Signature: 313 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1122 LOC), 1x Excluded (Machine-Generated Source Code Signature: 166 LOC)
- `.yml`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 2970 LOC), 1x Zero-Density Threshold (LOC: 99, Signals: 0)
- `.md5sum`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (Unsupported Extension: '.md5sum')
- `.ts`: 6x Excluded (Saturation: Line 4 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 9171 LOC), 1x Excluded (Machine-Generated Source Code Signature: 4350 LOC)
- `.json`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 14452 LOC), 1x Excluded (Massive Static Asset Blob: 15411 LOC)
- `.cfg`: 4x Unsupported Format (.cfg), 4x Excluded (Unsupported Extension: '.cfg')
- `.service`: 7x Unsupported Format (.service)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.2 | 36.2 | 49.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 13.4 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 6.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 96.2 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.6 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 7.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 41.2 | 12.7 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 8278 | 2019 | 2 | `dev/breeze/src/airflow_breeze/commands/pr_commands.py` |
| cleanup | 12508 | 2441 | 3 | `airflow-core/tests/unit/jobs/test_scheduler_job.py` |
| guards | 56308 | 3984 | 15 | `airflow-core/tests/unit/jobs/test_scheduler_job.py` |
| danger | 21850 | 3255 | 6 | `dev/breeze/src/airflow_breeze/commands/pr_commands.py` |
| concurrency | 11483 | 1208 | 1 | `airflow-core/src/airflow/ui/tests/e2e/pages/DagsPage.ts` |
| connectivity | 61341 | 5295 | 17 | `providers/google/tests/unit/google/cloud/operators/test_dataproc.py` |
| io | 4450 | 925 | 1 | `task-sdk/tests/task_sdk/api/test_client.py` |
| crypto | 78 | 55 | 0 | `airflow-core/src/airflow/api_fastapi/auth/tokens.py` |
| ipc | 701 | 196 | 0 | `dev/breeze/tests/integration_tests/test_airflow_release_validator_integration.py` |
| time | 4800 | 1191 | 1 | `airflow-core/tests/unit/jobs/test_scheduler_job.py` |
| serialization | 1944 | 682 | 0 | `airflow-ctl/tests/airflow_ctl/api/test_operations.py` |
| regex | 964 | 357 | 0 | `scripts/ci/prek/upgrade_important_versions.py` |
| events | 6950 | 1068 | 1 | `airflow-core/src/airflow/jobs/scheduler_job_runner.py` |
| tests | 79817 | 1917 | 19 | `providers/google/tests/unit/google/cloud/operators/test_dataproc.py` |
| docs | 24315 | 3785 | 7 | `providers/google/src/airflow/providers/google/cloud/hooks/vertex_ai/custom_job.py` |
| debt | 7515 | 1133 | 1 | `task-sdk/tests/task_sdk/definitions/decorators/test_setup_teardown.py` |
| mutation | 424660 | 6317 | 114 | `airflow-core/tests/unit/jobs/test_scheduler_job.py` |
| dead_code | 20995 | 2100 | 5 | `airflow-core/tests/unit/jobs/test_scheduler_job.py` |
| credential | 483 | 222 | 0 | `airflow-core/tests/unit/cli/commands/test_task_command.py` |
| threat | 19 | 16 | 0 | `providers/weaviate/tests/system/weaviate/example_weaviate_operator.py` |
| ml_ai | 220 | 110 | 0 | `airflow-core/src/airflow/ui/src/pages/Dag/Calendar/calendarUtils.ts` |
| ui | 6938 | 548 | 0 | `registry/src/css/main.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `task-sdk/tests/task_sdk/api/test_client.py` (Hits: 209)
- `airflow-ctl/tests/airflow_ctl/api/test_operations.py` (Hits: 140)
- `dev/breeze/src/airflow_breeze/commands/release_management_commands.py` (Hits: 53)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **sdk.py** (`providers/common/compat/src/airflow/providers/common/compat/sdk.py`) — 1217 inbound connections
2. **__init__.py** (`task-sdk/src/airflow/sdk/__init__.py`) — 716 inbound connections
3. **dag.py** (`task-sdk/src/airflow/sdk/definitions/dag.py`) — 619 inbound connections
4. **operator.py** (`task-sdk/src/airflow/sdk/bases/operator.py`) — 510 inbound connections
5. **system_tests.py** (`devel-common/src/tests_common/test_utils/system_tests.py`) — 453 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **README.md** (`clients/python/README.md`) — 157 outbound dependencies
2. **pytest_plugin.py** (`devel-common/src/tests_common/pytest_plugin.py`) — 99 outbound dependencies
3. **test_dag_serialization.py** (`airflow-core/tests/unit/serialization/test_dag_serialization.py`) — 83 outbound dependencies
4. **test_scheduler_job.py** (`airflow-core/tests/unit/jobs/test_scheduler_job.py`) — 81 outbound dependencies
5. **dag.py** (`task-sdk/src/airflow/sdk/definitions/dag.py`) — 77 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_run_tui_triage` **(Many-Argument Workhorses)** (@ `dev/breeze/src/airflow_breeze/commands/pr_commands.py`) -> Impact: **1666.2** | LOC: 1392
- `auto_triage` **(Many-Argument Workhorses)** (@ `dev/breeze/src/airflow_breeze/commands/pr_commands.py`) -> Impact: **701.4** | LOC: 799
- `_evaluate_trigger_rule` **(Many-Argument Workhorses)** (@ `airflow-core/src/airflow/ti_deps/deps/trigger_rule_dep.py`) -> Impact: **413.2** | LOC: 571
- `__init__` **(Many-Argument Workhorses)** (@ `providers/cncf/kubernetes/src/airflow/providers/cncf/kubernetes/operators/pod.py`) -> Impact: **282.1** | LOC: 174
- `_review_ready_prs_review_mode` **(Many-Argument Workhorses)** (@ `dev/breeze/src/airflow_breeze/commands/pr_commands.py`) -> Impact: **269.4** | LOC: 414
- `_run_startup_enrichment` **(Many-Argument Workhorses)** (@ `dev/breeze/src/airflow_breeze/commands/pr_commands.py`) -> Impact: **231.8** | LOC: 183
- `upgrade` **(Many-Argument Workhorses)** (@ `dev/breeze/src/airflow_breeze/commands/ci_commands.py`) -> Impact: **224.9** | LOC: 342
- `update_sbom_information` **(Many-Argument Workhorses)** (@ `dev/breeze/src/airflow_breeze/commands/sbom_commands.py`) -> Impact: **205.5** | LOC: 264
- `_process_pagination_batch` **(Many-Argument Workhorses)** (@ `dev/breeze/src/airflow_breeze/commands/pr_commands.py`) -> Impact: **193.1** | LOC: 188
- `__init__` **(Many-Argument Workhorses)** (@ `task-sdk/src/airflow/sdk/bases/operator.py`) -> Impact: **192.0** | LOC: 217

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `dev/breeze/src/airflow_breeze/commands` | 38 | 24363.28 | 20.74% | 1.91% |
| `providers/google/src/airflow/providers/google/cloud/operators` | 43 | 15076.74 | 32.97% | 38.29% |
| `providers/google/src/airflow/providers/google/cloud/hooks` | 47 | 14425.6 | 31.43% | 2.75% |
| `dev/breeze/src/airflow_breeze/utils` | 61 | 14259.9 | 36.78% | 1.04% |
| `providers/google/tests/unit/google/cloud/hooks` | 49 | 13412.4 | 23.86% | 0.0% |
| `providers/google/tests/unit/google/cloud/operators` | 45 | 12119.66 | 8.92% | 0.0% |
| `airflow-core/tests/unit/models` | 29 | 9082.96 | 13.0% | 0.0% |
| `scripts/ci/prek` | 112 | 8476.64 | 44.57% | 2.22% |
| `airflow-core/src/airflow/models` | 40 | 8257.66 | 25.28% | 5.56% |
| `providers/amazon/tests/unit/amazon/aws/operators` | 52 | 7875.82 | 19.91% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `providers/amazon/src/airflow/providers/amazon/aws/hooks/bedrock.py` -> **100.0%** Exposure
- `providers/amazon/src/airflow/providers/amazon/aws/sensors/sagemaker.py` -> **100.0%** Exposure
- `providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_branch.py` -> **100.0%** Exposure
- `providers/common/sql/src/airflow/providers/common/sql/hooks/sql.pyi` -> **100.0%** Exposure
- `task-sdk/src/airflow/sdk/definitions/operator_resources.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `airflow-core/src/airflow/api/common/airflow_health.py` -> **100.0%** Exposure
- `airflow-core/src/airflow/api/common/delete_dag.py` -> **100.0%** Exposure
- `airflow-core/src/airflow/api/common/mark_tasks.py` -> **100.0%** Exposure
- `airflow-core/src/airflow/api/common/trigger_dag.py` -> **100.0%** Exposure
- `airflow-core/src/airflow/api_fastapi/app.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `airflow-core/tests/unit/jobs/test_scheduler_job.py` -> **210** Orphaned Functions | **11** Duplicates
- `task-sdk/tests/task_sdk/definitions/decorators/test_setup_teardown.py` -> **43** Orphaned Functions | **109** Duplicates
- `providers/openlineage/tests/unit/openlineage/utils/test_utils.py` -> **147** Orphaned Functions | **2** Duplicates
- `task-sdk/tests/task_sdk/execution_time/test_task_runner.py` -> **119** Orphaned Functions | **20** Duplicates
- `airflow-core/tests/unit/models/test_taskinstance.py` -> **112** Orphaned Functions | **16** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `airflow-core/tests/unit/cli/commands/test_task_command.py` -> **100.0%** Exposure
- `providers/amazon/tests/unit/amazon/aws/utils/test_redshift.py` -> **100.0%** Exposure
- `providers/microsoft/azure/tests/unit/microsoft/azure/fs/test_msgraph.py` -> **100.0%** Exposure
- `providers/openai/tests/unit/openai/hooks/test_openai.py` -> **100.0%** Exposure
- `providers/pagerduty/tests/unit/pagerduty/hooks/test_pagerduty.py` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `52` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `47849` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `dev/breeze/src/airflow_breeze/commands/pr_commands.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.693)
- **Top Global Matches:** file_cluster_8: 10.693, file_cluster_6: 11.229, file_cluster_4: 18.594
- **Magnitude:** 12762.52 | **LOC:** 10954 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 67.9%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **47**; blast radius 0.108; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.8%), Complexity Load (formerly Cognitive Load) (81.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.2488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_run_tui_triage` **(Many-Argument Workhorses)** (Impact: 1666.2)
  * `auto_triage` **(Many-Argument Workhorses)** (Impact: 701.4)
  * `_review_ready_prs_review_mode` **(Many-Argument Workhorses)** (Impact: 269.4)
  * `_run_startup_enrichment` **(Many-Argument Workhorses)** (Impact: 231.8)
  * `_process_pagination_batch` **(Many-Argument Workhorses)** (Impact: 193.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 1615 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *Async & Concurrency (weighted view):* 42
* *State Mutation (weighted view):* 5168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1741`, Structural Keywords (return/def/void/export) `structural_boundaries: 882`, Calls & Signatures With Arguments `args: 184`, Function Declarations `func_start: 167`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 198`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 1938`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 104`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 167`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.108
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.001131
  * `Imports (Out-Degree: 17):` __future__, airflow_breeze.commands.common_options, airflow_breeze.utils.click_utils, airflow_breeze.utils.confirm, airflow_breeze.utils.console, airflow_breeze.utils.custom_param_types, airflow_breeze.utils.github, airflow_breeze.utils.llm_utils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `airflow-core/tests/unit/jobs/test_scheduler_job.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.667)
- **Top Global Matches:** file_cluster_12: 7.667, file_cluster_15: 8.094, file_cluster_16: 8.302
- **Magnitude:** 4574.42 | **LOC:** 9620 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 25.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **81**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (97.5%), Guard Balance (formerly Safety Score) (57.0%), Complexity Load (formerly Cognitive Load) (31.6%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 54.3396% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_find_executable_task_instances_executor_with_teams` **(Many-Argument Workhorses)** (Impact: 31.1)
    * *Intent:* """ Test that tasks are correctly routed to team-specific executors when multi-team is enabled """
  * `test_handle_stuck_queued_tasks_reschedule_sensors` **(Many-Argument Workhorses)** (Impact: 29.6)
    * *Intent:* """Reschedule sensors go in and out of running repeatedly using the same try_number Make sure that t...
  * `test_should_mark_empty_task_as_success` **(Defensive Guards)** (Impact: 24.4)
  * `test_handle_stuck_queued_tasks_multiple_attempts` **(Many-Argument Workhorses)** (Impact: 23.9)
    * *Intent:* """Verify that tasks stuck in queued will be rescheduled up to N times."""
  * `task_maker` **(Many-Argument Workhorses)** (Impact: 22.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 280 instances
* *Api Near Db Sink:* 4 instances
* *State Mutation (weighted view):* 2729
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 1568`, Calls & Signatures With Arguments `args: 293`, Function Declarations `func_start: 276`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, State Mutation `state_mutation: 2169`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 210`
* *Architecture:* Public / Exported Surface `api: 273`, Imports & Includes `import: 89`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 729`, Documentation Blocks `doc: 139`, Test Assertions `test: 383`, Resource Cleanup (close/free/dispose) `cleanup: 296`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 65):` __future__, airflow, airflow._shared.module_loading, airflow._shared.timezones, airflow.api_fastapi.auth.tokens, airflow.assets.manager, airflow.callbacks.callback_requests, airflow.callbacks.database_callback_sink...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dev/breeze/src/airflow_breeze/commands/release_management_commands.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.302)
- **Top Global Matches:** file_cluster_4: 7.302, file_cluster_6: 8.159, file_cluster_12: 14.162
- **Magnitude:** 2892.52 | **LOC:** 4438 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **67**; blast radius 0.046; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_python_client` **(Many-Argument Workhorses)** (Impact: 113.6)
  * `prepare_provider_documentation` **(Many-Argument Workhorses)** (Impact: 101.7)
  * `generate_issue_content_providers` **(Many-Argument Workhorses)** (Impact: 95.2)
  * `install_provider_distributions` **(Many-Argument Workhorses)** (Impact: 79.4)
  * `prepare_provider_distributions` **(Many-Argument Workhorses)** (Impact: 74.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 328 instances
* *State Mutation (weighted view):* 1151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 417`, Structural Keywords (return/def/void/export) `structural_boundaries: 380`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, Process Exit, Eval & Shell Execution `high_risk_execution: 50`, State Mutation `state_mutation: 495`
* *Architecture:* File & Network I/O `io: 53`, Public / Exported Surface `api: 75`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 81`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.046
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.000944
  * `Imports (Out-Degree: 35):` __future__, airflow_breeze.branch_defaults, airflow_breeze.commands.ci_image_commands, airflow_breeze.commands.common_options, airflow_breeze.commands.common_package_installation_options, airflow_breeze.commands.release_management_group, airflow_breeze.global_constants, airflow_breeze.params.build_ci_params...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `dev/breeze/src/airflow_breeze/utils/tui_display.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.851)
- **Top Global Matches:** file_cluster_6: 5.851, file_cluster_4: 10.077, file_cluster_8: 15.499
- **Magnitude:** 2415.3 | **LOC:** 1983 | **CtrlFlow:** 30.3% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.084; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.7%)
- **Documentation Coverage:** 9.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_interactive` **(Many-Argument Workhorses)** (Impact: 148.4)
  * `_build_detail_lines` **(Many-Argument Workhorses)** (Impact: 126.6)
    * *Intent:* """Build the full list of detail lines for a PR entry (not truncated)."""
  * `_build_pr_table` **(Many-Argument Workhorses)** (Impact: 110.5)
    * *Intent:* """Build the scrollable PR list table."""
  * `_read_tui_key` **(Compute Cores)** (Impact: 59.7)
    * *Intent:* """Read a keypress or mouse event and map it to a TUIAction, MouseEvent, or raw character. Returns `...
  * `_build_header` **(Many-Argument Workhorses)** (Impact: 49.3)
    * *Intent:* """Build the header as side-by-side main info (left) + status panel (right)."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 423 instances
* *State Mutation (weighted view):* 1402
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 417`, Structural Keywords (return/def/void/export) `structural_boundaries: 312`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 556`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 28`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 53`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000885
  * `Imports (Out-Degree: 4):` __future__, airflow_breeze.utils.confirm, airflow_breeze.utils.console, airflow_breeze.utils.pr_display, airflow_breeze.utils.pr_models, enum, io, os...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `devel-common/src/tests_common/pytest_plugin.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.447)
- **Top Global Matches:** file_cluster_4: 8.447, file_cluster_12: 8.707, file_cluster_16: 10.47
- **Magnitude:** 2409.82 | **LOC:** 3010 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 26.3%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **99**; blast radius 0.083; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.5%), Complexity Load (formerly Cognitive Load) (73.7%), Guard Balance (formerly Safety Score) (69.4%)
- **Documentation Coverage:** 73.1618% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dag_maker` **(Compute Cores)** (Impact: 154.8)
    * *Intent:* """ Fixture to help create DAG, DagModel, and SerializedDAG automatically. You have to use the dag_m...
  * `_create_task_instance` **(Many-Argument Workhorses)** (Impact: 95.3)
  * `maker` **(Many-Argument Workhorses)** (Impact: 79.4)
  * `create_dagrun` **(Many-Argument Workhorses)** (Impact: 61.0)
  * `run_task` **(Stateful Encapsulated Methods)** (Impact: 60.8)
    * *Intent:* """ Fixture to run a task without defining a dag file. This fixture builds on top of create_runtime_...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 280 instances
* *State Mutation (weighted view):* 955
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 651`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 395`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 115`, Imports & Includes `import: 185`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 41`, Test Assertions `test: 89`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.083
  * `Betweenness (structural):` 3.9e-05 | `Closeness (structural):` 0.001183
  * `Imports (Out-Degree: 68):` __future__, _pytest.config.findpaths, airflow, airflow._shared.module_loading, airflow._shared.secrets_masker, airflow._shared.timezones, airflow.configuration, airflow.dag_processing.dagbag...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `airflow-core/src/airflow/serialization/serialized_objects.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.687)
- **Top Global Matches:** file_cluster_4: 10.687, file_cluster_5: 11.234, file_cluster_12: 12.152
- **Magnitude:** 2013.54 | **LOC:** 2316 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **73**; blast radius 2.415; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.2%), Complexity Load (formerly Cognitive Load) (62.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.0%)
- **Documentation Coverage:** 60.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialize` **(Defensive Guards)** (Impact: 101.5)
  * `populate_operator` **(Many-Argument Workhorses)** (Impact: 99.0)
  * `deserialize` **(Compute Cores)** (Impact: 70.3)
    * *Intent:* """ Deserialize an object; helper function of depth first search for deserialization. :meta private:...
  * `conversion_v1_to_v2` **(Compute Cores)** (Impact: 70.1)
  * `_is_excluded` **(Many-Argument Workhorses)** (Impact: 59.0)
    * *Intent:* """ Determine if a variable is excluded from the serialized object. :param var: The value to check. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 267 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 378`, Structural Keywords (return/def/void/export) `structural_boundaries: 491`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 96`, State Mutation `state_mutation: 315`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 58`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 86`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.00363 | `Closeness (structural):` 0.127761
  * `Imports (Out-Degree: 52):` __future__, airflow, airflow._shared.module_loading, airflow._shared.timezones.timezone, airflow.callbacks.callback_requests, airflow.exceptions, airflow.models.connection, airflow.models.expandinput...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `task-sdk/tests/task_sdk/execution_time/test_task_runner.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.659)
- **Top Global Matches:** file_cluster_12: 8.659, file_cluster_15: 9.759, file_cluster_16: 10.755
- **Magnitude:** 1896.3 | **LOC:** 4744 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 36.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **53**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (82.1%), Guard Balance (formerly Safety Score) (51.5%), Complexity Load (formerly Cognitive Load) (13.9%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 67.8487% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_xcom_pull` **(Many-Argument Workhorses)** (Impact: 49.1)
  * `test_xcom_pull_return_values` **(Many-Argument Workhorses)** (Impact: 18.0)
  * `test_task_span_is_child_of_dag_run_span` **(Defensive Guards)** (Impact: 12.5)
    * *Intent:* """Full trace hierarchy: dag_run → task_run.my_task (API server) → worker.my_task (task runner)."""
  * `test_rendered_templates_mask_secrets_with_truncation` **(Defensive Guards)** (Impact: 12.4)
    * *Intent:* """Test that secrets are masked before truncation when rendered fields exceed max_templated_field_le...
  * `test_xcom_pull_with_include_prior_dates` **(Many-Argument Workhorses)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 58 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 767
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 758`, Calls & Signatures With Arguments `args: 232`, Function Declarations `func_start: 216`, Class / Struct Declarations `class_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 651`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 20`, Unreferenced Definitions `unreferenced_by_name: 119`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 270`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 225`, Documentation Blocks `doc: 107`, Test Assertions `test: 320`, Resource Cleanup (close/free/dispose) `cleanup: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` __future__, airflow._shared.observability.traces, airflow.api_fastapi.execution_api.routes.task_instances, airflow.listeners, airflow.providers.standard.operators.bash, airflow.providers.standard.operators.empty, airflow.providers.standard.operators.python, airflow.providers.standard.operators.trigger_dagrun...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `airflow-core/tests/unit/api_fastapi/core_api/routes/public/test_task_instances.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.306)
- **Top Global Matches:** file_cluster_15: 7.306, file_cluster_12: 8.366, file_cluster_16: 8.643
- **Magnitude:** 1843.56 | **LOC:** 6155 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **37**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.2%), Guard Balance (formerly Safety Score) (47.7%), Complexity Load (formerly Cognitive Load) (22.6%), Concurrency Surface (formerly Concurrency) (14.0%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_should_handle_task_instance_deletion` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `create_task_instances` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `test_should_respond_200_with_mapped_task_at_different_try_numbers` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `test_bulk_task_instances` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `test_mapped_task_should_respond_200` **(Many-Argument Workhorses)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 120 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 718
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 615`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 157`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 478`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 71`
* *Architecture:* Public / Exported Surface `api: 181`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 350`, Documentation Blocks `doc: 15`, Test Assertions `test: 333`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` __future__, airflow._shared.timezones.timezone, airflow.configuration, airflow.dag_processing.bundles.manager, airflow.dag_processing.dagbag, airflow.jobs.job, airflow.jobs.triggerer_job_runner, airflow.models...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `airflow-core/tests/unit/models/test_dagrun.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.74)
- **Top Global Matches:** file_cluster_15: 7.74, file_cluster_12: 7.815, file_cluster_13: 8.109
- **Magnitude:** 1818.5 | **LOC:** 3565 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 22.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **58**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.2%), Guard Balance (formerly Safety Score) (50.7%), Complexity Load (formerly Cognitive Load) (30.6%), Concurrency Surface (formerly Concurrency) (12.9%)
- **Documentation Coverage:** 77.6316% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_tis_considered_for_state` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* """ We use a convenience notation to wire up test scenarios: t<num> -- teardown task t<num>_ -- tear...
  * `create_dag_run` **(Many-Argument Workhorses)** (Impact: 20.7)
  * `test_schedulable_task_exist_when_rerun_removed_upstream_mapped_task` **(Defensive Guards)** (Impact: 19.8)
  * `test_mapped_task_rerun_with_different_length_of_args` **(Many-Argument Workhorses)** (Impact: 18.5)
  * `test_mapped_expand_kwargs` **(Defensive Guards)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 865
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 836`, Calls & Signatures With Arguments `args: 198`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 619`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 28`, Unreferenced Definitions `unreferenced_by_name: 99`
* *Architecture:* Public / Exported Surface `api: 188`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 276`, Documentation Blocks `doc: 45`, Test Assertions `test: 173`, Resource Cleanup (close/free/dispose) `cleanup: 130`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 41):` __future__, airflow, airflow._shared.observability.metrics.stats, airflow._shared.observability.traces, airflow._shared.timezones, airflow.callbacks.callback_requests, airflow.dag_processing.dagbag, airflow.models.dag...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `airflow-core/src/airflow/jobs/scheduler_job_runner.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.356)
- **Top Global Matches:** file_cluster_4: 7.356, file_cluster_6: 10.574, file_cluster_12: 11.854
- **Magnitude:** 1814.22 | **LOC:** 3261 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 12.5%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **76**; blast radius 0.234; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (98.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 30.9211% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_executable_task_instances_to_queued` **(Many-Argument Workhorses)** (Impact: 124.8)
    * *Intent:* """ Find TIs that are ready for execution based on conditions. Conditions include: - pool limits - D...
  * `process_executor_events` **(Many-Argument Workhorses)** (Impact: 117.8)
  * `_schedule_dag_run` **(Many-Argument Workhorses)** (Impact: 50.2)
  * `_try_to_load_executor` **(Many-Argument Workhorses)** (Impact: 45.7)
  * `_create_dag_runs` **(Many-Argument Workhorses)** (Impact: 38.9)
    * *Intent:* """Create a DAG run and update the dag_model to control if/when the next DAGRun should be created.""...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 213 instances
* *Api Near Db Sink:* 1 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 779
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 298`, Structural Keywords (return/def/void/export) `structural_boundaries: 359`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 56`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 353`, TODO / Stub Markers `planned_debt: 11`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 84`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.234
  * `Betweenness (structural):` 0.000742 | `Closeness (structural):` 0.107945
  * `Imports (Out-Degree: 53):` __future__, airflow, airflow._shared.logging.types, airflow._shared.observability.metrics.dual_stats_manager, airflow._shared.observability.metrics.stats, airflow._shared.timezones, airflow.api_fastapi.execution_api.datamodels.taskinstance, airflow.assets.evaluation...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `providers/fab/src/airflow/providers/fab/auth_manager/security_manager/override.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.236)
- **Top Global Matches:** file_cluster_12: 8.236, file_cluster_4: 8.482, file_cluster_5: 9.484
- **Magnitude:** 1770.4 | **LOC:** 2617 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **52**; blast radius 0.228; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (68.3%)
- **Documentation Coverage:** 26.9912% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `auth_user_ldap` **(Many-Argument Workhorses)** (Impact: 96.3)
    * *Intent:* """ Authenticate user with LDAP. NOTE: this depends on python-ldap module. :param username: the user...
  * `_sync_dag_view_permissions` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `auth_user_oauth` **(Many-Argument Workhorses)** (Impact: 39.0)
    * *Intent:* """ Authenticate user with OAuth. :userinfo: dict with user information (keys are the same as User m...
  * `add_permissions_view` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `get_oauth_user_info` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* """ There are different OAuth APIs with different ways to retrieve user info. All providers have dif...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 222 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 748
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 268`, Structural Keywords (return/def/void/export) `structural_boundaries: 428`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 304`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 101`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 117`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.228
  * `Betweenness (structural):` 0.00116 | `Closeness (structural):` 0.081554
  * `Imports (Out-Degree: 22):` __future__, airflow.models.dagbag, airflow.providers.common.compat.sdk, airflow.providers.common.compat.security.permissions, airflow.providers.fab.auth_manager.models, airflow.providers.fab.auth_manager.models.anonymous_user, airflow.providers.fab.auth_manager.security_manager.constants, airflow.providers.fab.auth_manager.views.auth_oauth...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `providers/google/src/airflow/providers/google/cloud/hooks/bigquery.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.656)
- **Top Global Matches:** file_cluster_5: 7.656, file_cluster_12: 8.867, file_cluster_7: 10.046
- **Magnitude:** 1765.52 | **LOC:** 2385 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **51**; blast radius 0.137; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (94.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 59.7561% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_prepare_query_configuration` **(Many-Argument Workhorses)** (Impact: 163.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 53.2)
  * `split_tablename` **(Many-Argument Workhorses)** (Impact: 38.7)
  * `update_table_schema` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `interval_check` **(Many-Argument Workhorses)** (Impact: 33.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 171 instances
* *Async & Concurrency (weighted view):* 91
* *State Mutation (weighted view):* 611
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 93`, State Mutation `state_mutation: 269`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 76`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 53`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 76`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.000274 | `Closeness (structural):` 0.067579
  * `Imports (Out-Degree: 18):` __future__, aiohttp, airflow.exceptions, airflow.providers.common.compat.lineage.hook, airflow.providers.common.compat.sdk, airflow.providers.common.sql.hooks.lineage, airflow.providers.common.sql.hooks.sql, airflow.providers.google.cloud.utils.bigquery...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `airflow-core/src/airflow/models/taskinstance.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.236)
- **Top Global Matches:** file_cluster_4: 6.236, file_cluster_12: 9.355, file_cluster_5: 10.88
- **Magnitude:** 1737.36 | **LOC:** 2394 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 31.2%
- **Blast Radius:** changing it is visible to **186** in-repo importer(s); it depends on **76**; blast radius 5.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (88.1%), Connectivity (formerly Api Exposure) (81.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 48.1752% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `register_asset_changes_in_db` **(Many-Argument Workhorses)** (Impact: 86.3)
  * `_check_and_change_state_before_execution` **(Many-Argument Workhorses)** (Impact: 84.3)
  * `clear_task_instances` **(Many-Argument Workhorses)** (Impact: 79.6)
  * `xcom_pull` **(Many-Argument Workhorses)** (Impact: 73.6)
  * `find_relevant_relatives` **(Many-Argument Workhorses)** (Impact: 32.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *Api Near Db Sink:* 2 instances
* *State Mutation (weighted view):* 741
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 240`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 287`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 58`, Imports & Includes `import: 90`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 55`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.022
  * `Betweenness (structural):` 0.002634 | `Closeness (structural):` 0.148239
  * `Imports (Out-Degree: 47):` __future__, airflow, airflow._shared.observability.metrics.dual_stats_manager, airflow._shared.observability.metrics.stats, airflow._shared.observability.traces, airflow._shared.timezones, airflow.api_fastapi.execution_api.datamodels.asset, airflow.assets.manager...
  * `Imported By (In-Degree: 186):` (Excluded from Brief to save tokens)

### `shared/configuration/src/airflow_shared/configuration/parser.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.456)
- **Top Global Matches:** file_cluster_5: 7.456, file_cluster_12: 7.642, file_cluster_7: 10.004
- **Magnitude:** 1708.02 | **LOC:** 2073 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **23**; blast radius 0.817; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.4%)
- **Documentation Coverage:** 36.9863% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_replace_section_config_with_display_sources` **(Many-Argument Workhorses)** (Impact: 75.3)
  * `_write_option_header` **(Many-Argument Workhorses)** (Impact: 54.6)
  * `_write_value` **(Many-Argument Workhorses)** (Impact: 48.6)
  * `as_dict` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `write` **(Many-Argument Workhorses)** (Impact: 42.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 191 instances
* *State Mutation (weighted view):* 618
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 253`, Structural Keywords (return/def/void/export) `structural_boundaries: 277`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 236`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 50`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 77`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.817
  * `Betweenness (structural):` 0.000118 | `Closeness (structural):` 0.105959
  * `Imports (Out-Degree: 4):` ..module_loading, .exceptions, __future__, airflow.providers_manager, airflow.sdk.providers_manager_runtime, collections.abc, configparser, contextlib...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `providers/openlineage/tests/unit/openlineage/utils/test_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.877)
- **Top Global Matches:** file_cluster_12: 6.877, file_cluster_7: 9.603, file_cluster_15: 9.873
- **Magnitude:** 1651.16 | **LOC:** 4169 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 77.8%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **34**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (80.7%), Complexity Load (formerly Cognitive Load) (57.6%), Guard Balance (formerly Safety Score) (51.6%)
- **Documentation Coverage:** 65.5172% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_tasks_details` **(I/O & Config Routines)** (Impact: 12.5)
  * `test_get_tasks_details_with_edge_labels` **(I/O & Config Routines)** (Impact: 10.3)
    * *Intent:* """ Comprehensive test for dag with labeled edges. See ``_build_labeled_edge_map`` docstring for cla...
  * `test_get_airflow_dag_run_facet` **(I/O & Config Routines)** (Impact: 7.0)
  * `test_get_tasks_large_dag` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* """Test how get_tasks behaves for a large dag with many dependent tasks."""
  * `test_get_dag_job_dependency_facet_with_events` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* """Test facet generation with asset events - tests full flow."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 148
* *State Mutation (weighted view):* 847
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 709`, Calls & Signatures With Arguments `args: 171`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 76`, State Mutation `state_mutation: 767`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 147`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 172`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 375`, Documentation Blocks `doc: 59`, Test Assertions `test: 203`, Resource Cleanup (close/free/dispose) `cleanup: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 26):` __future__, airflow, airflow.models.dag_version, airflow.models.dagrun, airflow.models.taskinstance, airflow.providers.common.compat.assets, airflow.providers.common.compat.sdk, airflow.providers.openlineage.conf...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `airflow-core/tests/unit/serialization/test_dag_serialization.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.513)
- **Top Global Matches:** file_cluster_15: 7.513, file_cluster_12: 7.976, file_cluster_11: 8.75
- **Magnitude:** 1648.32 | **LOC:** 4638 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 47.1%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **83**; blast radius 0.048; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (67.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (54.4%), Guard Balance (formerly Safety Score) (47.8%), Concurrency Surface (formerly Concurrency) (32.4%)
- **Documentation Coverage:** 50.8982% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_deserialized_task` **(Many-Argument Workhorses)** (Impact: 42.6)
  * `test_task_callback_boolean_optimization` **(Defensive Guards)** (Impact: 24.4)
    * *Intent:* """Test that task callbacks are optimized using has_on_*_callback boolean flags."""
  * `validate_deserialized_dag` **(Defensive Guards)** (Impact: 20.3)
    * *Intent:* """ Verify that all example DAGs work with DAG Serialization by checking fields between Serialized D...
  * `collect_dags` **(Compute Cores)** (Impact: 15.9)
    * *Intent:* """Collects DAGs to test."""
  * `test_mapped_operator_client_defaults_optimization` **(Many-Argument Workhorses)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 126 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 58
* *State Mutation (weighted view):* 707
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 854`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 152`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 455`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 158`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 115`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 352`, Documentation Blocks `doc: 83`, Test Assertions `test: 194`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 71`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.048
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.000108
  * `Imports (Out-Degree: 59):` __future__, airflow, airflow._shared.module_loading, airflow._shared.timezones, airflow.dag_processing.dagbag, airflow.exceptions, airflow.models.asset, airflow.models.connection...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `providers/databricks/tests/unit/databricks/hooks/test_databricks_base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.191)
- **Top Global Matches:** file_cluster_12: 9.191, file_cluster_13: 9.573, file_cluster_15: 10.142
- **Magnitude:** 1631.32 | **LOC:** 1890 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (83.1%), Guard Balance (formerly Safety Score) (51.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.3%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_a_get_sp_token_retry_error` **(Defensive Guards)** (Impact: 8.5)
  * `test_get_federated_token` **(Defensive Guards)** (Impact: 5.4)
    * *Intent:* """Test Kubernetes OIDC token federation flow."""
  * `test_a_get_federated_token` **(Many-Argument Workhorses)** (Impact: 4.9)
    * *Intent:* """Test async version of federated token exchange."""
  * `patched_method` **(Defensive Guards)** (Impact: 4.8)
  * `test_a_get_federated_token_databricks_error` **(Many-Argument Workhorses)** (Impact: 4.7)
    * *Intent:* """Test async error handling when Databricks token exchange fails."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 83 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 523
* *State Mutation (weighted view):* 665
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 414`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 649`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 96`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 166`, Async & Concurrency `concurrency: 108`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 147`, Documentation Blocks `doc: 37`, Test Assertions `test: 349`, Resource Cleanup (close/free/dispose) `cleanup: 79`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, aiohttp, aiohttp.client_exceptions, airflow.models, airflow.providers.common.compat.sdk, airflow.providers.databricks.hooks.databricks_base, datetime, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `airflow-core/tests/unit/models/test_taskinstance.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.593)
- **Top Global Matches:** file_cluster_12: 7.593, file_cluster_15: 7.817, file_cluster_13: 8.139
- **Magnitude:** 1547.88 | **LOC:** 3583 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 23.1%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **75**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.0%), Guard Balance (formerly Safety Score) (43.2%), Complexity Load (formerly Cognitive Load) (24.1%), Concurrency Surface (formerly Concurrency) (12.9%)
- **Documentation Coverage:** 78.6127% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_check_task_dependencies` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `test_outlet_multiple_asset_alias` **(Defensive Guards)** (Impact: 19.6)
  * `test_clear_task_instances_recalculates_dagrun_queued_deadlines` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* """Test that clearing tasks recalculates all (and only) DAGRUN_QUEUED_AT deadlines."""
  * `test_refresh_from_db` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `test_check_task_dependencies_for_mapped` **(Many-Argument Workhorses)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 709
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 904`, Calls & Signatures With Arguments `args: 182`, Function Declarations `func_start: 171`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 561`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 112`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 177`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 86`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 396`, Documentation Blocks `doc: 41`, Test Assertions `test: 216`, Resource Cleanup (close/free/dispose) `cleanup: 103`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 61):` __future__, airflow, airflow._shared.observability.metrics.stats, airflow._shared.observability.traces, airflow._shared.timezones, airflow.exceptions, airflow.listeners.listener, airflow.models.asset...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `airflow-core/src/airflow/models/dagrun.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.87)
- **Top Global Matches:** file_cluster_4: 7.87, file_cluster_12: 9.749, file_cluster_5: 9.838
- **Magnitude:** 1547.06 | **LOC:** 2213 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 19.2%
- **Blast Radius:** changing it is visible to **134** in-repo importer(s); it depends on **65**; blast radius 3.728; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.3%)
- **Documentation Coverage:** 76.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_state` **(Many-Argument Workhorses)** (Impact: 107.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 70.3)
  * `schedule_tis` **(Many-Argument Workhorses)** (Impact: 55.9)
  * `find` **(Many-Argument Workhorses)** (Impact: 49.1)
  * `_get_ready_tis` **(Many-Argument Workhorses)** (Impact: 43.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 175 instances
* *State Mutation (weighted view):* 591
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 241`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 80`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.728
  * `Betweenness (structural):` 0.001546 | `Closeness (structural):` 0.146426
  * `Imports (Out-Degree: 41):` __future__, airflow._shared.observability.metrics.dual_stats_manager, airflow._shared.observability.metrics.stats, airflow._shared.observability.traces, airflow._shared.timezones, airflow.api_fastapi.execution_api.datamodels.taskinstance, airflow.callbacks.callback_requests, airflow.configuration...
  * `Imported By (In-Degree: 134):` (Excluded from Brief to save tokens)

### `providers/google/src/airflow/providers/google/cloud/operators/dataproc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.925)
- **Top Global Matches:** file_cluster_12: 7.925, file_cluster_16: 8.122, file_cluster_4: 8.399
- **Magnitude:** 1530.52 | **LOC:** 2978 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **30**; blast radius 0.174; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.9%), Connectivity (formerly Api Exposure) (54.7%)
- **Documentation Coverage:** 77.8689% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 97.0)
  * `_build_cluster_data` **(Compute Cores)** (Impact: 48.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 43.7)
  * `execute` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *Api Near Db Sink:* 3 instances
* *State Mutation (weighted view):* 673
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 429`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 37`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.174
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.002904
  * `Imports (Out-Degree: 14):` __future__, airflow.exceptions, airflow.providers.common.compat.sdk, airflow.providers.google.cloud.hooks.dataproc, airflow.providers.google.cloud.links.dataproc, airflow.providers.google.cloud.openlineage.utils, airflow.providers.google.cloud.operators.cloud_base, airflow.providers.google.cloud.triggers.dataproc...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `providers/amazon/src/airflow/providers/amazon/aws/hooks/s3.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.947)
- **Top Global Matches:** file_cluster_12: 6.947, file_cluster_5: 8.167, file_cluster_7: 9.946
- **Magnitude:** 1436.02 | **LOC:** 1818 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **53** in-repo importer(s); it depends on **35**; blast radius 0.519; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.3%)
- **Documentation Coverage:** 66.3551% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `list_keys` **(Many-Argument Workhorses)** (Impact: 49.4)
  * `is_keys_unchanged_async` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `copy_object` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `download_file` **(Many-Argument Workhorses)** (Impact: 27.9)
  * `get_files_async` **(Many-Argument Workhorses)** (Impact: 25.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 169 instances
* *Async & Concurrency (weighted view):* 114
* *State Mutation (weighted view):* 551
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 213`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 45`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.519
  * `Betweenness (structural):` 0.000207 | `Closeness (structural):` 0.072733
  * `Imports (Out-Degree: 11):` __future__, aiobotocore.client, airflow.exceptions, airflow.providers.amazon.aws.exceptions, airflow.providers.amazon.aws.hooks.base_aws, airflow.providers.amazon.aws.utils.tags, airflow.providers.amazon.version_compat, airflow.providers.common.compat.connection...
  * `Imported By (In-Degree: 53):` (Excluded from Brief to save tokens)

### `airflow-core/tests/unit/models/test_dag.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.846)
- **Top Global Matches:** file_cluster_15: 7.846, file_cluster_12: 8.187, file_cluster_13: 8.849
- **Magnitude:** 1435.62 | **LOC:** 3668 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 26.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **64**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.0%), Guard Balance (formerly Safety Score) (44.4%), Complexity Load (formerly Cognitive Load) (19.5%), Concurrency Surface (formerly Concurrency) (16.7%)
- **Documentation Coverage:** 76.1905% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_bulk_write_to_db` **(Defensive Guards)** (Impact: 24.8)
  * `make_tasks` **(Compute Cores)** (Impact: 15.9)
    * *Intent:* """ Helper for building setup and teardown tasks for testing. Given an input such as 's1, w1, t1, tf...
  * `test_bulk_write_to_db_max_active_runs` **(Many-Argument Workhorses)** (Impact: 15.7)
    * *Intent:* """ Test that DagModel.next_dagrun_create_after is set to NULL when the dag cannot be created due to...
  * `test_bulk_write_to_db_assets` **(Many-Argument Workhorses)** (Impact: 14.1)
    * *Intent:* """ Ensure that assets referenced in a dag are correctly loaded into the database. """
  * `test_dag_with_multiple_deadlines` **(Many-Argument Workhorses)** (Impact: 11.8)
    * *Intent:* """Test that a Dag with multiple deadlines stores all deadlines and persists on re-serialization."""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 58 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 640
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 837`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 160`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 524`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 106`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 161`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 66`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 362`, Documentation Blocks `doc: 40`, Test Assertions `test: 167`, Resource Cleanup (close/free/dispose) `cleanup: 99`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 49):` __future__, airflow, airflow._shared.module_loading, airflow._shared.timezones, airflow._shared.timezones.timezone, airflow.configuration, airflow.dag_processing.dagbag, airflow.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `providers/cncf/kubernetes/tests/unit/cncf/kubernetes/operators/test_pod.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.756)
- **Top Global Matches:** file_cluster_13: 7.756, file_cluster_15: 8.089, file_cluster_16: 8.747
- **Magnitude:** 1435.24 | **LOC:** 3174 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.0%), Complexity Load (formerly Cognitive Load) (57.7%), Guard Balance (formerly Safety Score) (48.9%), Concurrency Surface (formerly Concurrency) (31.2%)
- **Documentation Coverage:** 83.0435% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_mark_checked_if_not_deleted` **(Many-Argument Workhorses)** (Impact: 25.2)
  * `create_context` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `test_pod_with_istio_delete_after_await_container_error` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `test_omitted_namespace_with_conn` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `test_pod_delete_not_called_when_creation_fails` **(Many-Argument Workhorses)** (Impact: 14.6)
    * *Intent:* """ When pod creation fails, we never get a read of the remote pod. In this case we don't attempt to...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 65 instances
* *Async & Concurrency (weighted view):* 40
* *State Mutation (weighted view):* 682
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 552`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 104`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 117`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 198`, Documentation Blocks `doc: 33`, Test Assertions `test: 346`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 27):` __future__, airflow.models, airflow.models.dag_version, airflow.models.xcom, airflow.providers.cncf.kubernetes, airflow.providers.cncf.kubernetes.callbacks, airflow.providers.cncf.kubernetes.operators.pod, airflow.providers.cncf.kubernetes.secret...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `providers/databricks/tests/unit/databricks/hooks/test_databricks.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.025)
- **Top Global Matches:** file_cluster_13: 8.025, file_cluster_15: 8.201, file_cluster_12: 8.722
- **Magnitude:** 1404.5 | **LOC:** 2362 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (82.7%), Guard Balance (formerly Safety Score) (46.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.3%)
- **Documentation Coverage:** 84.8684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup_mock_requests` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `test_get_run_state` **(Defensive Guards)** (Impact: 4.1)
  * `test_positive_get_latest_repair_id` **(Many-Argument Workhorses)** (Impact: 4.0)
  * `create_post_side_effect` **(Parameter Forwarders)** (Impact: 3.8)
  * `test_do_api_call_succeeds_after_retrying` **(Defensive Guards)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 51 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 331
* *State Mutation (weighted view):* 427
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 489`, Calls & Signatures With Arguments `args: 152`, Function Declarations `func_start: 152`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 377`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 249`, Async & Concurrency `concurrency: 76`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 151`, Documentation Blocks `doc: 38`, Test Assertions `test: 286`, Resource Cleanup (close/free/dispose) `cleanup: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` __future__, aiohttp, airflow.models, airflow.providers.common.compat.sdk, airflow.providers.databricks.hooks.databricks, airflow.providers.databricks.hooks.databricks_base, airflow.providers.databricks.utils, airflow.providers.openlineage.sqlparser...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `providers/google/tests/unit/google/cloud/operators/test_dataproc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.605)
- **Top Global Matches:** file_cluster_15: 7.605, file_cluster_13: 7.726, file_cluster_12: 8.036
- **Magnitude:** 1382.56 | **LOC:** 4503 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 20.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.042; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (47.8%), Complexity Load (formerly Cognitive Load) (20.4%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 99.1342% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_submit_job_operator_extra_links` **(Many-Argument Workhorses)** (Impact: 8.7)
  * `test_instantiate_workflow_operator_extra_links` **(Many-Argument Workhorses)** (Impact: 8.7)
  * `test_execute` **(Many-Argument Workhorses)** (Impact: 8.6)
  * `test_execute_in_gke` **(Many-Argument Workhorses)** (Impact: 8.6)
  * `test_instantiate_inline_workflow_operator_extra_links` **(Many-Argument Workhorses)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *Api Near Db Sink:* 23 instances
* *State Mutation (weighted view):* 523
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 481`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Public / Exported Surface `api: 337`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 1`, Test Assertions `test: 359`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.042
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` __future__, airflow, airflow.exceptions, airflow.models, airflow.providers.common.compat.sdk, airflow.providers.google.cloud.links.dataproc, airflow.providers.google.cloud.operators.dataproc, airflow.providers.google.cloud.triggers.dataproc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `airflow-core/tests/unit/api/common/test_mark_tasks.py` (PYTHON) | Magnitude: 57.76 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Branches & Conditionals (branch: 17), Defensive Checks (assert/try/guards) (safety: 17)
- `airflow-core/src/airflow/ui/src/pages/Security.tsx` (TYPESCRIPT) | Magnitude: 15.8 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 13), snake_case Names (design_snake_case: 9)
- `airflow-core/src/airflow/ui/src/context/hover/HoverProvider.tsx` (TYPESCRIPT) | Magnitude: 2.98 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 5), Space Indentation (indent_spaces: 4), Imports & Includes (import: 3)
- `providers/google/src/airflow/providers/google/cloud/operators/spanner.py` (PYTHON) | Magnitude: 200.72 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 370), Variable Declarations (core_var_decl: 90), snake_case Names (design_snake_case: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 61)
- `providers/google/src/airflow/providers/google/cloud/hooks/vertex_ai/batch_prediction_job.py` (PYTHON) | Magnitude: 146.46 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 283), Variable Declarations (core_var_decl: 157), snake_case Names (design_snake_case: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 60)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `providers/apache/tinkerpop/tests/unit/apache/tinkerpop/hooks/test_gremlin.py` (PYTHON) | Magnitude: 72.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 28)
- `airflow-core/src/airflow/ui/src/context/timezone/TimezoneProvider.tsx` (TYPESCRIPT) | Magnitude: 3.1 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 4), Space Indentation (indent_spaces: 4), Variable Declarations (core_var_decl: 4)
- `providers/fab/tests/unit/fab/auth_manager/api_fastapi/services/test_roles.py` (PYTHON) | Magnitude: 245.82 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 362), Structural Keywords (return/def/void/export) (structural_boundaries: 127), State Mutation (state_mutation: 118), Variable Declarations (core_var_decl: 95)
- `airflow-core/src/airflow/ui/src/components/TrendCountChart.tsx` (TYPESCRIPT) | Magnitude: 33.4 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 16), Branches & Conditionals (branch: 9)
- `task-sdk/tests/task_sdk/definitions/test_macros.py` (PYTHON) | Magnitude: 27.22 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 20), Closures & Lambdas (closures: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `airflow-core/src/airflow/api_fastapi/app.py` (PYTHON) | Magnitude: 164.8 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Variable Declarations (core_var_decl: 31), State Mutation (state_mutation: 29)
- `providers/alibaba/tests/unit/alibaba/cloud/test_exceptions.py` (PYTHON) | Magnitude: 3.46 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 4), Test Assertions (test: 3), Imports & Includes (import: 3)
- `airflow-core/tests/unit/models/test_callback.py` (PYTHON) | Magnitude: 102.76 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 105), Defensive Checks (assert/try/guards) (safety: 47), Variable Declarations (core_var_decl: 35)
- `providers/amazon/tests/unit/amazon/aws/auth_manager/avp/test_entities.py` (PYTHON) | Magnitude: 8.6 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4), Defensive Checks (assert/try/guards) (safety: 4)
- `airflow-core/src/airflow/serialization/json_schema.py` (PYTHON) | Magnitude: 26.04 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Space Indentation (indent_spaces: 17), Imports & Includes (import: 8), Documentation Blocks (doc: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `providers/common/ai/src/airflow/providers/common/ai/plugins/hitl_review.py` (PYTHON) | Magnitude: 203.24 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 362), Variable Declarations (core_var_decl: 185), snake_case Names (design_snake_case: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 73)
- `providers/apache/kafka/tests/system/apache/kafka/example_dag_kafka_message_queue_trigger.py` (PYTHON) | Magnitude: 7.06 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 11), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `providers/singularity/tests/unit/singularity/operators/test_singularity.py` (PYTHON) | Magnitude: 48.58 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 137), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 37), State Mutation (state_mutation: 21)
- `scripts/ci/extract_e2e_test_results.py` (PYTHON) | Magnitude: 133.68 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), State Mutation (state_mutation: 34), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 32)
- `providers/google/tests/system/google/cloud/dataflow/example_dataflow_sensors_deferrable.py` (PYTHON) | Magnitude: 61.36 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `providers/arangodb/tests/unit/arangodb/hooks/test_arangodb.py` (PYTHON) | Magnitude: 34.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Defensive Checks (assert/try/guards) (safety: 27), Variable Declarations (core_var_decl: 24)
- `providers/microsoft/azure/tests/unit/microsoft/azure/hooks/test_wasb.py` (PYTHON) | Magnitude: 329.36 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 608), Variable Declarations (core_var_decl: 222), snake_case Names (design_snake_case: 218), State Mutation (state_mutation: 114)
- `task-sdk/tests/task_sdk/definitions/test_deadline.py` (PYTHON) | Magnitude: 37.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Variable Declarations (core_var_decl: 67), snake_case Names (design_snake_case: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 24)
- `providers/ftp/tests/unit/ftp/hooks/test_ftp.py` (PYTHON) | Magnitude: 123.6 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Variable Declarations (core_var_decl: 36), snake_case Names (design_snake_case: 36)
- `providers/apache/kylin/tests/unit/apache/kylin/hooks/test_kylin.py` (PYTHON) | Magnitude: 28.58 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 8), Test Assertions (test: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `shared/plugins_manager/src/airflow_shared/plugins_manager/plugins_manager.py` (PYTHON) | Magnitude: 171.88 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 44), State Mutation (state_mutation: 31)
- `task-sdk/src/airflow/sdk/definitions/context.py` (PYTHON) | Magnitude: 53.6 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 16), Imports & Includes (import: 14)
- `airflow-core/src/airflow/api_fastapi/execution_api/versions/v2026_04_06.py` (PYTHON) | Magnitude: 89.16 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 39), State Mutation (state_mutation: 27), Variable Declarations (core_var_decl: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `airflow-core/tests/unit/models/test_revoked_token.py` (PYTHON) | Magnitude: 37.06 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 19), Variable Declarations (core_var_decl: 18)
- `providers/amazon/tests/unit/amazon/aws/hooks/test_sts.py` (PYTHON) | Magnitude: 4.72 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `providers/amazon/tests/unit/amazon/aws/links/test_base_aws.py` (PYTHON) | Magnitude: 86.36 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 147), Variable Declarations (core_var_decl: 59), snake_case Names (design_snake_case: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 50)
- `providers/cncf/kubernetes/src/airflow/providers/cncf/kubernetes/kubernetes_helper_functions.py` (PYTHON) | Magnitude: 131.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Variable Declarations (core_var_decl: 42), snake_case Names (design_snake_case: 33)
- `providers/amazon/tests/unit/amazon/aws/utils/test_eks_get_token.py` (PYTHON) | Magnitude: 39.18 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `scripts/ci/prek/generate_airflow_diagrams.py` (PYTHON) | Magnitude: 23.52 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 6), State Mutation (state_mutation: 6)
- `providers/google/src/airflow/providers/google/cloud/hooks/translate.py` (PYTHON) | Magnitude: 325.98 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 549), Variable Declarations (core_var_decl: 238), snake_case Names (design_snake_case: 163), Structural Keywords (return/def/void/export) (structural_boundaries: 89)
- `airflow-core/tests/unit/api_fastapi/core_api/routes/public/test_config.py` (PYTHON) | Magnitude: 121.92 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 372), State Mutation (state_mutation: 43), Variable Declarations (core_var_decl: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 38)
- `providers/google/tests/unit/google/cloud/transfers/test_mssql_to_gcs.py` (PYTHON) | Magnitude: 119.48 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 206), Structural Keywords (return/def/void/export) (structural_boundaries: 79), Variable Declarations (core_var_decl: 74), snake_case Names (design_snake_case: 60)
- `providers/google/src/airflow/providers/google/cloud/utils/field_sanitizer.py` (PYTHON) | Magnitude: 53.08 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 11), State Mutation (state_mutation: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `scripts/ci/dockerfiles/stress/build_and_push.sh` (SHELL) | Magnitude: 0.96 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), State Mutation (state_mutation: 5), Immutability (const/readonly/final) (immutability_locks: 5)
- `scripts/ci/dockerfiles/trino/build_and_push.sh` (SHELL) | Magnitude: 0.96 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), State Mutation (state_mutation: 5), Immutability (const/readonly/final) (immutability_locks: 5)
- `.github/workflows/codeql-analysis.yml` (YAML) | Magnitude: 17.84 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 4)
- `airflow-core/src/airflow/ui/src/components/FilterBar/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `docs/start_doc_server.sh` (SHELL) | Magnitude: 6.34 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Short-Circuit Boolean Operators (short_circuit: 2), State Mutation (state_mutation: 2), Immutability (const/readonly/final) (immutability_locks: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `airflow-core/src/airflow/ti_deps/dependencies_deps.py` (PYTHON) | Magnitude: 18.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 20), Imports & Includes (import: 11), State Mutation (state_mutation: 3)
- `scripts/ci/dockerfiles/krb5-kdc-server/build_and_push.sh` (SHELL) | Magnitude: 0.83 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 5), State Mutation (state_mutation: 4), Immutability (const/readonly/final) (immutability_locks: 4)
- `providers/fab/tests/unit/fab/auth_manager/test_models.py` (PYTHON) | Magnitude: 10.88 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 14), Defensive Checks (assert/try/guards) (safety: 6), State Mutation (state_mutation: 5)
- `providers/google/tests/system/google/cloud/gcs/example_gcs_to_bigquery_async.py` (PYTHON) | Magnitude: 44.9 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Variable Declarations (core_var_decl: 96), snake_case Names (design_snake_case: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 27)
- `task-sdk-integration-tests/tests/task_sdk_tests/test_asset_event_operations.py` (PYTHON) | Magnitude: 23.58 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Print / Console Output (debug_prints: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Defensive Checks (assert/try/guards) (safety: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `providers/fab/src/airflow/providers/fab/auth_manager/cli_commands/role_command.py` (PYTHON) | Magnitude: 158.42 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Branches & Conditionals (branch: 40), Variable Declarations (core_var_decl: 36)
- `providers/apache/pinot/src/airflow/providers/apache/pinot/hooks/pinot.py` (PYTHON) | Magnitude: 395.64 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 209), State Mutation (state_mutation: 74), Variable Declarations (core_var_decl: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 47)
- `airflow-core/src/airflow/api_fastapi/core_api/routes/ui/grid.py` (PYTHON) | Magnitude: 291.22 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 379), Variable Declarations (core_var_decl: 110), snake_case Names (design_snake_case: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 67)
- `dev/breeze/src/airflow_breeze/commands/ui_commands.py` (PYTHON) | Magnitude: 902.16 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 526), Variable Declarations (core_var_decl: 177), snake_case Names (design_snake_case: 170), State Mutation (state_mutation: 162)
- `airflow-core/src/airflow/models/xcom.py` (PYTHON) | Magnitude: 193.16 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 242), Variable Declarations (core_var_decl: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 66), snake_case Names (design_snake_case: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `providers/google/src/airflow/providers/google/cloud/transfers/s3_to_gcs.py` (PYTHON) | Magnitude: 183.62 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 200), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Variable Declarations (core_var_decl: 54), snake_case Names (design_snake_case: 53)
- `task-sdk-integration-tests/tests/task_sdk_tests/jwt_plugin.py` (PYTHON) | Magnitude: 41.5 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 9)
- `providers/apache/hive/src/airflow/providers/apache/hive/sensors/hive_partition.py` (PYTHON) | Magnitude: 35.76 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 7)
- `providers/dbt/cloud/src/airflow/providers/dbt/cloud/sensors/dbt.py` (PYTHON) | Magnitude: 71.72 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 16)
- `airflow-core/src/airflow/models/revoked_token.py` (PYTHON) | Magnitude: 27.66 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Space Indentation (indent_spaces: 24), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `airflow-core/src/airflow/ui/src/layouts/Details/Gantt/utils.ts` (TYPESCRIPT) | Magnitude: 177.16 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 294), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Branches & Conditionals (branch: 52), Variable Declarations (core_var_decl: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `providers/amazon/tests/system/amazon/aws/example_imap_attachment_to_s3.py` (PYTHON) | Magnitude: 30.12 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 22)
- `providers/google/tests/unit/google/cloud/hooks/test_natural_language.py` (PYTHON) | Magnitude: 52.18 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 20)
- `providers/cncf/kubernetes/tests/system/cncf/kubernetes/example_kubernetes_resource.py` (PYTHON) | Magnitude: 22.66 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Variable Declarations (core_var_decl: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), snake_case Names (design_snake_case: 14)
- `providers/common/sql/tests/system/common/sql/example_generic_transfer.py` (PYTHON) | Magnitude: 19.7 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `providers/amazon/tests/system/amazon/aws/example_google_api_youtube_to_s3.py` (PYTHON) | Magnitude: 48.3 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Variable Declarations (core_var_decl: 57), snake_case Names (design_snake_case: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `airflow-core/src/airflow/migrations/versions/0035_3_0_0_update_user_id_type.py` (PYTHON) | Magnitude: 1.2 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `scripts/ci/prek/check_airflowctl_command_coverage.py` (PYTHON) | Magnitude: 76.18 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), State Mutation (state_mutation: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 17)
- `airflow-core/tests/unit/models/test_backfill.py` (PYTHON) | Magnitude: 330.5 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 422), Variable Declarations (core_var_decl: 182), snake_case Names (design_snake_case: 181), Structural Keywords (return/def/void/export) (structural_boundaries: 106)
- `airflow-core/src/airflow/ui/src/queries/useAddConnection.ts` (TYPESCRIPT) | Magnitude: 37.6 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 13), Branches & Conditionals (branch: 8)
- `airflow-core/src/airflow/api_fastapi/core_api/datamodels/task_instances.py` (PYTHON) | Magnitude: 53.58 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Variable Declarations (core_var_decl: 67), PascalCase Names (design_pascal_case: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 34)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `dev/breeze/src/airflow_breeze/global_constants.py` -> Churn: **100.0%** | Cog Load: 53.3113% | Debt: 9.3704%
- `task-sdk/src/airflow/sdk/execution_time/task_runner.py` -> Churn: **88.07%** | Cog Load: 56.2016% | Debt: 9.9051%
- `dev/breeze/src/airflow_breeze/commands/pr_commands.py` -> Churn: **84.81%** | Cog Load: 81.8458% | Debt: 8.4052%
- `airflow-core/src/airflow/models/dag.py` -> Churn: **77.85%** | Cog Load: 52.1637% | Debt: 15.3275%
- `devel-common/src/tests_common/pytest_plugin.py` -> Churn: **75.45%** | Cog Load: 73.7424% | Debt: 9.7933%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `providers/google/src/airflow/providers/google/cloud/operators/dataplex.py` -> **Ankit Chaurasia** (100.0% isolated ownership) | Magnitude: 1324.9
- `providers/google/src/airflow/providers/google/cloud/hooks/gcs.py` -> **olegkachur-e** (100.0% isolated ownership) | Magnitude: 1064.92
- `dev/breeze/src/airflow_breeze/prepare_providers/provider_documentation.py` -> **Adam Dobrawy** (100.0% isolated ownership) | Magnitude: 1057.24
- `providers/google/tests/unit/google/cloud/hooks/test_gcs.py` -> **Tzu-ping Chung** (100.0% isolated ownership) | Magnitude: 991.74
- `providers/amazon/src/airflow/providers/amazon/aws/hooks/sagemaker.py` -> **Tzu-ping Chung** (100.0% isolated ownership) | Magnitude: 935.22

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `airflow-core/src/airflow/api_fastapi/app.py` -> **Severity: 0.635** (Bridge: 0.0063 * Flux: 100.0%)
- `airflow-core/src/airflow/utils/db.py` -> **Severity: 0.614** (Bridge: 0.0061 * Flux: 100.0%)
- `airflow-core/src/airflow/api_fastapi/core_api/app.py` -> **Severity: 0.61** (Bridge: 0.0061 * Flux: 99.7024%)
- `airflow-core/src/airflow/utils/db_manager.py` -> **Severity: 0.599** (Bridge: 0.006 * Flux: 100.0%)
- `task-sdk/src/airflow/sdk/definitions/dag.py` -> **Severity: 0.517** (Bridge: 0.0052 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `task-sdk/src/airflow/sdk/definitions/context.py` -> **Severity: 12.752** (Embedded: 0.1594 * Error Risk: 80.0%)
- `task-sdk/src/airflow/sdk/configuration.py` -> **Severity: 11.09** (Embedded: 0.156 * Error Risk: 71.1073%)
- `task-sdk/src/airflow/sdk/bases/operator.py` -> **Severity: 11.08** (Embedded: 0.1566 * Error Risk: 70.7371%)
- `task-sdk/src/airflow/sdk/log.py` -> **Severity: 11.011** (Embedded: 0.1496 * Error Risk: 73.6157%)
- `task-sdk/src/airflow/sdk/definitions/connection.py` -> **Severity: 10.969** (Embedded: 0.1328 * Error Risk: 82.6168%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `task-sdk/src/airflow/sdk/__init__.py` -> **Severity: 1390.3** (Blast Radius: 13.903 * Doc Risk: 100.0%)
- `shared/logging/src/airflow_shared/logging/structlog.py` -> **Severity: 1241.406** (Blast Radius: 13.178 * Doc Risk: 94.2029%)
- `shared/logging/src/airflow_shared/logging/_config.py` -> **Severity: 1211.2** (Blast Radius: 12.112 * Doc Risk: 100.0%)
- `task-sdk/src/airflow/sdk/exceptions.py` -> **Severity: 761.133** (Blast Radius: 8.155 * Doc Risk: 93.3333%)
- `airflow-core/src/airflow/models/__init__.py` -> **Severity: 735.3** (Blast Radius: 7.353 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 4753 literal sites + 1968 sites through wrappers = 6721
- **`panics_and_aborts`:** 6553 literal sites + 54 sites through wrappers = 6607

- `console_print` (function, debug_prints, primitive): 1784 call sites in 54 files -- `dev/breeze/src/airflow_breeze/utils/console.py`
- `callable` (function, debug_prints, primitive): 86 call sites in 62 files -- `providers/openlineage/tests/unit/openlineage/extractors/test_python.py`
- `print_in_color` (function, debug_prints, primitive): 13 call sites in 1 files -- `dev/breeze/tests/test_selective_checks.py`
- `get_mapped_ti_count` (function, panics_and_aborts, primitive): 9 call sites in 5 files -- `airflow-core/src/airflow/serialization/definitions/mappedoperator.py`
- `_forbidden_response` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `providers/edge3/src/airflow/providers/edge3/worker_api/auth.py`
- `print_stuff` (function, debug_prints, primitive): 5 call sites in 2 files -- `airflow-core/src/airflow/example_dags/libs/helper.py`
- `print_sorted` (function, debug_prints, primitive): 4 call sites in 1 files -- `airflow-core/tests/unit/always/test_project_structure.py`
- `_fetch_user` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `providers/fab/src/airflow/providers/fab/auth_manager/fab_auth_manager.py`
- `_save_dot_to_file` (function, debug_prints, primitive): 3 call sites in 1 files -- `airflow-core/src/airflow/cli/commands/dag_command.py`
- `get_task_map_length` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `airflow-core/src/airflow/serialization/definitions/xcom_arg.py`
- `get_task_map_length` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `task-sdk/src/airflow/sdk/definitions/xcom_arg.py`
- `stop_exec_on_error` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `dev/breeze/src/airflow_breeze/commands/developer_commands.py`
*(+57 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 204465 call pairs -- scoped 38.4%, unique 0.0%, ambiguous 19.2%, external 42.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 192858 | 39.7% | 0.0% | 20.1% | 40.2% |
| typescript | 9432 | 18.7% | 0.0% | 4.3% | 77.0% |
| go | 1007 | 17.3% | 0.0% | 5.1% | 77.7% |
| shell | 632 | 15.8% | 0.2% | 0.0% | 84.0% |
| javascript | 518 | 15.1% | 0.0% | 1.7% | 83.2% |
| java | 13 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 4876 source files by call graph, 0 headers by include count, 4356 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `shared/logging/src/airflow_shared/logging/types.py` | 865 (+1 possible) | 2842 | 3754 |
| `shared/timezones/src/airflow_shared/timezones/timezone.py` | 601 | 283 | 86 |
| `devel-common/src/tests_common/test_utils/system_tests.py` | 453 (+6 possible) | 2 | 0 |
| `devel-common/src/tests_common/test_utils/watcher.py` | 336 | 0 | 0 |
| `task-sdk/src/airflow/sdk/definitions/dag.py` | 260 (+78 possible) | 19 | 5 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 1434 | 1434 | 0 |
| @chakra-ui/react | 372 | 375 | 0 |
| packaging | 258 | 268 | 0 |
| react-i18next | 244 | 244 | 0 |
| pendulum | 207 | 222 | 0 |
| react-icons | 154 | 197 | 0 |
| fastapi | 149 | 196 | 0 |
| alembic | 131 | 147 | 0 |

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
