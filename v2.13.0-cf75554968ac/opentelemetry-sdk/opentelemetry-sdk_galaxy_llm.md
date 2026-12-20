# ARCHITECTURAL_BRIEF: opentelemetry-sdk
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
- **Scope:** 130 analyzed artifact(s), 23976 LOC.
- **Load-bearing artifact:** `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/__init__.py` -- 25 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py` -- pulls in 32 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py` at magnitude 901.38 (structural weight, not risk).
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
| Total Artifacts | 138 |
| Analyzed Artifacts (Scanned) | 130 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 8 |
| Total LOC | 23976 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 94.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5276 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0691 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.8208 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 129 | 23976 | 99.2% |
| MARKDOWN | 1 | 0 | 0.8% |

## 4.1 SOURCE ENCODINGS
All 130 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 23%, Parameter Forwarders Files 21%, Data / Markup / Trivial 15%, Large Core Modules 13%, Declarative / Non-Code 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 129 | 99.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 8*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.py`: 1x Excluded (Saturation: Line 52 exceeds 500 chars), 1x Excluded (Saturation: Line 44 exceeds 500 chars)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.1 | 18.2 | 6.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.0 | 48.2 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 79.9 | 17.2 | 10.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 7.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 31.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.9 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.2 | 94.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 235 | 48 | 4 | `opentelemetry_sdk-1.40.0/tests/metrics/exponential_histogram/test_exponent_mapping.py` |
| cleanup | 498 | 59 | 10 | `opentelemetry_sdk-1.40.0/tests/trace/test_trace.py` |
| guards | 871 | 65 | 17 | `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/aggregation.py` |
| danger | 538 | 76 | 13 | `opentelemetry_sdk-1.40.0/tests/trace/test_trace.py` |
| concurrency | 148 | 37 | 4 | `opentelemetry_sdk-1.40.0/tests/metrics/integration_test/test_time_align.py` |
| connectivity | 1485 | 113 | 23 | `opentelemetry_sdk-1.40.0/tests/trace/test_trace.py` |
| io | 9 | 5 | 0 | `opentelemetry_sdk-1.40.0/tests/metrics/integration_test/test_console_exporter.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 8 | 3 | 0 | `opentelemetry_sdk-1.40.0/tests/shared_internal/test_batch_processor.py` |
| time | 137 | 20 | 2 | `opentelemetry_sdk-1.40.0/tests/metrics/test_metric_reader_storage.py` |
| serialization | 4 | 2 | 0 | `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_logs/_internal/__init__.py` |
| regex | 0 | 0 | 0 | - |
| events | 134 | 24 | 4 | `opentelemetry_sdk-1.40.0/tests/logs/test_export.py` |
| tests | 3662 | 58 | 79 | `opentelemetry_sdk-1.40.0/tests/trace/test_trace.py` |
| docs | 358 | 62 | 8 | `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/environment_variables/__init__.py` |
| debt | 99 | 23 | 3 | `opentelemetry_sdk-1.40.0/tests/test_configurator.py` |
| mutation | 8322 | 109 | 187 | `opentelemetry_sdk-1.40.0/tests/trace/test_trace.py` |
| dead_code | 610 | 58 | 12 | `opentelemetry_sdk-1.40.0/tests/trace/test_trace.py` |
| credential | 1 | 1 | 0 | `opentelemetry_sdk-1.40.0/tests/logs/test_log_limits.py` |
| threat | 2 | 2 | 0 | `opentelemetry_sdk-1.40.0/tests/resources/test_resources.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0714**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `opentelemetry_sdk-1.40.0/tests/metrics/integration_test/test_console_exporter.py` (Hits: 3)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_logs/_internal/export/__init__.py` (Hits: 2)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/export/__init__.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/__init__.py`) — 25 inbound connections
2. **__init__.py** (`opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/export/__init__.py`) — 24 inbound connections
3. **__init__.py** (`opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/export/__init__.py`) — 22 inbound connections
4. **__init__.py** (`opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/__init__.py`) — 21 inbound connections
5. **__init__.py** (`opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/environment_variables/__init__.py`) — 19 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py`) — 32 outbound dependencies
2. **test_configurator.py** (`opentelemetry_sdk-1.40.0/tests/test_configurator.py`) — 28 outbound dependencies
3. **__init__.py** (`opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_logs/_internal/__init__.py`) — 27 outbound dependencies
4. **__init__.py** (`opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_configuration/__init__.py`) — 26 outbound dependencies
5. **test_trace.py** (`opentelemetry_sdk-1.40.0/tests/trace/test_trace.py`) — 21 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `collect` **(Stateful Encapsulated Methods)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/aggregation.py`) -> Impact: **58.0** | LOC: 241
- `__init__` **(Many-Argument Workhorses)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/export/__init__.py`) -> Impact: **53.2** | LOC: 105
- `_initialize_components` **(Many-Argument Workhorses)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_configuration/__init__.py`) -> Impact: **42.8** | LOC: 82
- `aggregate` **(Stateful Encapsulated Methods)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/aggregation.py`) -> Impact: **41.6** | LOC: 112
- `start_span` **(Many-Argument Workhorses)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py`) -> Impact: **35.8** | LOC: 83
- `_merge` **(Many-Argument Workhorses)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/aggregation.py`) -> Impact: **34.8** | LOC: 61
- `__init__` **(Stateful Encapsulated Methods)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py`) -> Impact: **33.6** | LOC: 40
- `__init__` **(Stateful Encapsulated Methods)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/view.py`) -> Impact: **31.7** | LOC: 58
- `should_sample` **(Many-Argument Workhorses)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/_sampling_experimental/_sampler.py`) -> Impact: **29.0** | LOC: 40
- `should_sample` **(Many-Argument Workhorses)** (@ `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/sampling.py`) -> Impact: **28.8** | LOC: 36

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal` | 11 | 1794.08 | 33.8% | 17.58% |
| `opentelemetry_sdk-1.40.0/tests/metrics` | 15 | 1430.4 | 4.65% | 0.0% |
| `opentelemetry_sdk-1.40.0/tests/trace` | 7 | 1414.46 | 12.26% | 0.0% |
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace` | 4 | 1170.16 | 36.78% | 22.69% |
| `opentelemetry_sdk-1.40.0/tests/metrics/integration_test` | 11 | 895.52 | 7.43% | 0.0% |
| `opentelemetry_sdk-1.40.0/tests/logs` | 7 | 715.54 | 20.77% | 0.0% |
| `opentelemetry_sdk-1.40.0/tests/metrics/exponential_histogram` | 3 | 685.26 | 11.68% | 0.0% |
| `opentelemetry_sdk-1.40.0/tests` | 4 | 660.86 | 7.5% | 0.0% |
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_configuration` | 2 | 565.68 | 32.07% | 0.0% |
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_logs/_internal` | 1 | 454.46 | 39.91% | 32.31% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/util/__init__.pyi` -> **100.0%** Exposure
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/util/instrumentation.py` -> **99.9959%** Exposure
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/point.py` -> **98.603%** Exposure
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/export/__init__.py` -> **91.5138%** Exposure
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py` -> **81.3738%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/environment_variables/__init__.py` -> **100.0%** Exposure
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/aggregation.py` -> **100.0%** Exposure
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/exponential_histogram/buckets.py` -> **100.0%** Exposure
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/resources/__init__.py` -> **100.0%** Exposure
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/_sampling_experimental/_sampler.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `opentelemetry_sdk-1.40.0/tests/trace/test_trace.py` -> **98** Orphaned Functions | **0** Duplicates
- `opentelemetry_sdk-1.40.0/tests/test_configurator.py` -> **54** Orphaned Functions | **14** Duplicates
- `opentelemetry_sdk-1.40.0/tests/resources/test_resources.py` -> **35** Orphaned Functions | **4** Duplicates
- `opentelemetry_sdk-1.40.0/tests/metrics/test_metrics.py` -> **36** Orphaned Functions | **0** Duplicates
- `opentelemetry_sdk-1.40.0/tests/logs/test_handler.py` -> **27** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `884` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.331)
- **Top Global Matches:** file_cluster_5: 6.331, file_cluster_12: 7.817, file_cluster_0: 9.773
- **Magnitude:** 901.38 | **LOC:** 1471 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **32**; blast radius 21.301; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.4%)
- **Documentation Coverage:** 83.8509% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start_span` **(Many-Argument Workhorses)** (Impact: 35.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 33.6)
  * `set_status` **(Stateful Encapsulated Methods)** (Impact: 21.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 20.3)
    * *Intent:* # pylint: disable=too-many-locals
  * `__init__` **(Many-Argument Workhorses)** (Impact: 19.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 84 instances
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 149`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 73`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.301
  * `Betweenness (structural):` 0.023402 | `Closeness (structural):` 0.116279
  * `Imports (Out-Degree: 7):` ._tracer_metrics, abc, atexit, concurrent.futures, dataclasses, fnmatch, functools, json...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/aggregation.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.842)
- **Top Global Matches:** file_cluster_4: 6.842, file_cluster_16: 8.345, file_cluster_12: 9.116
- **Magnitude:** 815.08 | **LOC:** 1475 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **17**; blast radius 27.053; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (78.1%), Guard Balance (formerly Safety Score) (70.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 97.8723% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collect` **(Stateful Encapsulated Methods)** (Impact: 58.0)
  * `aggregate` **(Stateful Encapsulated Methods)** (Impact: 41.6)
  * `_merge` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `_create_aggregation` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `collect` **(Many-Argument Workhorses)** (Impact: 23.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 434
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 206`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 15`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.053
  * `Betweenness (structural):` 0.025653 | `Closeness (structural):` 0.154274
  * `Imports (Out-Degree: 7):` abc, bisect, enum, functools, logging, math, opentelemetry.metrics, opentelemetry.sdk.metrics._internal.exemplar...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/tests/trace/test_trace.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.554)
- **Top Global Matches:** file_cluster_12: 7.554, file_cluster_15: 9.428, file_cluster_13: 10.342
- **Magnitude:** 794.24 | **LOC:** 2352 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.1%), Complexity Load (formerly Cognitive Load) (13.3%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 94.7598% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_span_limits` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `_test_span_no_limits` **(Stateful Encapsulated Methods)** (Impact: 10.7)
  * `test_shutdown` **(I/O & Config Routines)** (Impact: 7.7)
  * `test_invalid_env_vars_raise` **(Type Conversions)** (Impact: 7.2)
  * `run_general_code` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 304
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 270`, Unreferenced Definitions `unreferenced_by_name: 98`
* *Architecture:* Public / Exported Surface `api: 125`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 6`, Test Assertions `test: 559`, Resource Cleanup (close/free/dispose) `cleanup: 105`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` importlib, logging, opentelemetry, opentelemetry.attributes, opentelemetry.context, opentelemetry.sdk, opentelemetry.sdk.environment_variables, opentelemetry.sdk.trace...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/tests/test_configurator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.199)
- **Top Global Matches:** file_cluster_12: 7.199, file_cluster_15: 7.44, file_cluster_13: 7.553
- **Magnitude:** 551.04 | **LOC:** 1441 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.7%), Connectivity (formerly Api Exposure) (12.4%), Complexity Load (formerly Cognitive Load) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `test_initialize_components_kwargs` **(Many-Argument Workhorses)** (Impact: 7.2)
  * `test_dictConfig_preserves_otel_handler` **(I/O & Config Routines)** (Impact: 6.3)
  * `test_basicConfig_preserves_otel_handler` **(I/O & Config Routines)** (Impact: 5.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 176
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 154`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* Public / Exported Surface `api: 105`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 250`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` __future__, logging, logging.config, opentelemetry, opentelemetry.context, opentelemetry.environment_variables, opentelemetry.sdk._configuration, opentelemetry.sdk._logs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/tests/metrics/exponential_histogram/test_exponential_bucket_histogram_aggregation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.729)
- **Top Global Matches:** file_cluster_15: 6.729, file_cluster_12: 7.153, file_cluster_2: 8.447
- **Magnitude:** 522.66 | **LOC:** 1343 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.3%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 76.4706% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ascending_sequence_test` **(Many-Argument Workhorses)** (Impact: 25.4)
    * *Intent:* # pylint: disable=too-many-locals
  * `test_cumulative_aggregation_with_random_data` **(Defensive Guards)** (Impact: 17.2)
  * `collect_and_validate` **(Defensive Guards)** (Impact: 13.6)
  * `require_equal` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `test_boundary_statistics` **(Compute Cores)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 142`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 8`, Test Assertions `test: 259`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` inspect, itertools, logging, math, opentelemetry.context, opentelemetry.sdk.metrics._internal.aggregation, opentelemetry.sdk.metrics._internal.exponential_histogram.buckets, opentelemetry.sdk.metrics._internal.exponential_histogram.mapping.exponent_mapping...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_logs/_internal/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.732)
- **Top Global Matches:** file_cluster_12: 5.732, file_cluster_5: 8.546, file_cluster_16: 8.582
- **Magnitude:** 454.46 | **LOC:** 876 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **27**; blast radius 26.378; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (71.1%), Guard Balance (formerly Safety Score) (64.4%)
- **Documentation Coverage:** 69.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_translate` **(Stateful Encapsulated Methods)** (Impact: 19.5)
  * `emit` **(Many-Argument Workhorses)** (Impact: 18.9)
    * *Intent:* # pylint: disable=arguments-differ
  * `to_json` **(Compute Cores)** (Impact: 14.1)
  * `_get_attributes` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `_from_env_if_absent` **(Stateful Encapsulated Methods)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 66`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 22`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.378
  * `Betweenness (structural):` 0.002009 | `Closeness (structural):` 0.096899
  * `Imports (Out-Degree: 4):` __future__, abc, atexit, base64, concurrent.futures, dataclasses, json, logging...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_configuration/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.958)
- **Top Global Matches:** file_cluster_5: 6.958, file_cluster_12: 7.591, file_cluster_7: 9.376
- **Magnitude:** 395.0 | **LOC:** 618 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 3.585; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.9%), Complexity Load (formerly Cognitive Load) (64.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_initialize_components` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `_import_exporters` **(Many-Argument Workhorses)** (Impact: 22.4)
  * `_init_logging` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `_init_tracing` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `_get_exporter_entry_point` **(Stateful Encapsulated Methods)** (Impact: 17.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 76`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.585
  * `Betweenness (structural):` 0.000197 | `Closeness (structural):` 0.007752
  * `Imports (Out-Degree: 14):` __future__, abc, logging, logging.config, opentelemetry._events, opentelemetry._logs, opentelemetry.environment_variables, opentelemetry.metrics...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/tests/trace/test_span_processor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.279)
- **Top Global Matches:** file_cluster_12: 7.279, file_cluster_7: 8.3, file_cluster_5: 8.554
- **Magnitude:** 345.18 | **LOC:** 560 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.0%), Concurrency Surface (formerly Concurrency) (39.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_force_flush_late_by_timeout` **(Annotated & Test Methods)** (Impact: 6.8)
  * `test_on_start` **(Compute Cores)** (Impact: 6.5)
  * `test_force_flush` **(Compute Cores)** (Impact: 6.5)
  * `test_force_flush_late_by_span_processor` **(Compute Cores)** (Impact: 6.5)
  * `test_on_ending` **(Compute Cores)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 146`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` abc, gc, multiprocessing, opentelemetry, opentelemetry.context, opentelemetry.sdk, opentelemetry.sdk.trace.export, opentelemetry.sdk.trace.export.in_memory_span_exporter...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_12: 6.669, file_cluster_5: 8.06, file_cluster_16: 8.85
- **Magnitude:** 332.28 | **LOC:** 579 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **19**; blast radius 26.2; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.0%), Complexity Load (formerly Cognitive Load) (61.4%), Debt Markers (formerly Tech Debt) (54.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_histogram` **(Many-Argument Workhorses)** (Impact: 22.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.5)
  * `shutdown` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `get_meter` **(Many-Argument Workhorses)** (Impact: 13.7)
  * `create_observable_counter` **(Many-Argument Workhorses)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 61`, FIXME / HACK Markers `fragile_debt: 8`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.2
  * `Betweenness (structural):` 0.040573 | `Closeness (structural):` 0.213178
  * `Imports (Out-Degree: 10):` atexit, logging, opentelemetry.metrics, opentelemetry.sdk.environment_variables, opentelemetry.sdk.metrics, opentelemetry.sdk.metrics._internal.exceptions, opentelemetry.sdk.metrics._internal.exemplar, opentelemetry.sdk.metrics._internal.instrument...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/resources/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.968)
- **Top Global Matches:** file_cluster_12: 6.968, file_cluster_5: 7.156, file_cluster_7: 8.559
- **Magnitude:** 292.28 | **LOC:** 549 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **17**; blast radius 27.151; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.7%), Connectivity (formerly Api Exposure) (55.6%), Complexity Load (formerly Cognitive Load) (50.8%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `get_aggregated_resources` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `merge` **(Compute Cores)** (Impact: 10.4)
    * *Intent:* """Merges this resource and an updating resource into a new `Resource`. If a key exists on both the ...
  * `detect` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* # pylint: disable=no-self-use
  * `detect` **(I/O & Config Routines)** (Impact: 7.2)
    * *Intent:* """Returns a resource with with ``os.type`` and ``os.version``. Python's platform library ~~~~~~~~~~...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 173
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 109`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 9`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.151
  * `Betweenness (structural):` 0.000478 | `Closeness (structural):` 0.271553
  * `Imports (Out-Degree: 1):` abc, concurrent.futures, json, logging, opentelemetry.attributes, opentelemetry.sdk.environment_variables, opentelemetry.semconv.resource, opentelemetry.util._importlib_metadata...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/tests/metrics/integration_test/test_sum_aggregation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.337)
- **Top Global Matches:** file_cluster_12: 8.337, file_cluster_9: 9.51, file_cluster_7: 9.527
- **Magnitude:** 272.32 | **LOC:** 499 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.0%), Connectivity (formerly Api Exposure) (7.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asynchronous_delta_temporality` **(I/O & Config Routines)** (Impact: 19.8)
  * `test_asynchronous_cumulative_temporality` **(I/O & Config Routines)** (Impact: 18.4)
  * `test_synchronous_delta_temporality` **(I/O & Config Routines)** (Impact: 14.4)
  * `test_synchronous_cumulative_temporality` **(I/O & Config Routines)** (Impact: 13.7)
  * `observable_counter_callback` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 75`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 12`
* *Defense:* Test Assertions `test: 48`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` itertools, logging, opentelemetry.context, opentelemetry.metrics, opentelemetry.sdk.metrics, opentelemetry.sdk.metrics._internal.exemplar, opentelemetry.sdk.metrics.export, opentelemetry.sdk.metrics.view...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/export/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.283)
- **Top Global Matches:** file_cluster_12: 8.283, file_cluster_4: 8.324, file_cluster_16: 8.548
- **Magnitude:** 266.68 | **LOC:** 575 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **20**; blast radius 17.931; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.1%), Debt Markers (formerly Tech Debt) (51.0%)
- **Documentation Coverage:** 79.4872% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 53.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.9)
  * `shutdown` **(Stateful Encapsulated Methods)** (Impact: 6.8)
  * `collect` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* """Collects the metrics from the internal SDK state and invokes the `_receive_metrics` with the coll...
  * `_ticker` **(Stateful Encapsulated Methods)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 48`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 14`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.931
  * `Betweenness (structural):` 0.006411 | `Closeness (structural):` 0.136335
  * `Imports (Out-Degree: 6):` __future__, abc, enum, logging, math, opentelemetry.context, opentelemetry.sdk.environment_variables, opentelemetry.sdk.metrics._internal...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/tests/metrics/test_metrics.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.162)
- **Top Global Matches:** file_cluster_12: 7.162, file_cluster_13: 8.335, file_cluster_15: 8.424
- **Magnitude:** 260.32 | **LOC:** 733 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.2%), Complexity Load (formerly Cognitive Load) (12.8%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 80.6818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_create_instrument_concurrency` **(Callbacks & Closures)** (Impact: 8.3)
    * *Intent:* """ Tests that concurrent creation of the same instrument does not result in a KeyError or inconsist...
  * `test_repeated_instrument_names` **(Annotated & Test Methods)** (Impact: 6.9)
    * *Intent:* # TODO: convert to assertNoLogs instead of mocking logger when 3.10 is baseline
  * `mocked_register` **(Parameter Forwarders)** (Impact: 4.5)
  * `test_measurement_collect_callback` **(Annotated & Test Methods)** (Impact: 4.4)
  * `test_shutdown` **(I/O & Config Routines)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 86`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 8`, Test Assertions `test: 141`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` collections.abc, logging, opentelemetry.attributes, opentelemetry.metrics, opentelemetry.sdk.environment_variables, opentelemetry.sdk.metrics, opentelemetry.sdk.metrics._internal, opentelemetry.sdk.metrics.export...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/tests/resources/test_resources.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.542)
- **Top Global Matches:** file_cluster_13: 7.542, file_cluster_15: 7.655, file_cluster_10: 8.454
- **Magnitude:** 257.0 | **LOC:** 841 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.0%), Connectivity (formerly Api Exposure) (11.3%), Complexity Load (formerly Cognitive Load) (11.1%)
- **Documentation Coverage:** 95.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_process_detector` **(I/O & Config Routines)** (Impact: 6.7)
  * `test_aggregated_resources_different_schema_urls` **(I/O & Config Routines)** (Impact: 4.4)
  * `test_resource_detector_entry_points_otel` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* """ Test that OTELResourceDetector-resource-generated attributes are always being added. """
  * `test_resource_merge` **(I/O & Config Routines)** (Impact: 3.1)
  * `test_immutability` **(I/O & Config Routines)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 108`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Test Assertions `test: 211`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` concurrent.futures, logging, opentelemetry.sdk.environment_variables, opentelemetry.sdk.resources, os, psutil, sys, unittest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/tests/logs/test_export.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.106)
- **Top Global Matches:** file_cluster_12: 7.106, file_cluster_15: 7.706, file_cluster_13: 8.247
- **Magnitude:** 208.22 | **LOC:** 684 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (25.7%), Complexity Load (formerly Cognitive Load) (14.3%)
- **Documentation Coverage:** 86.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_simple_log_record_processor_different_msg_types` **(I/O & Config Routines)** (Impact: 6.1)
  * `test_with_multiple_threads` **(Defensive Guards)** (Impact: 5.5)
  * `test_simple_log_record_processor_custom_single_obj` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* """ Tests that special-case handling for logging a single non-string object is correctly applied. ""...
  * `test_simple_log_record_processor_different_msg_types_with_formatter` **(I/O & Config Routines)** (Impact: 4.8)
  * `test_simple_log_record_processor_trace_correlation` **(I/O & Config Routines)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 88`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Test Assertions `test: 106`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` concurrent.futures, logging, opentelemetry._logs, opentelemetry.sdk, opentelemetry.sdk._logs, opentelemetry.sdk._logs._internal.export, opentelemetry.sdk._logs.export, opentelemetry.sdk.environment_variables...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/sampling.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.513)
- **Top Global Matches:** file_cluster_0: 7.513, file_cluster_12: 8.4, file_cluster_5: 8.442
- **Magnitude:** 207.6 | **LOC:** 454 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **11**; blast radius 16.026; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `should_sample` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `should_sample` **(Many-Argument Workhorses)** (Impact: 10.0)
  * `__init__` **(Generic / Templated Code)** (Impact: 7.3)
  * `should_sample` **(Generic / Templated Code)** (Impact: 6.8)
  * `__init__` **(Encapsulated Accessors)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.026
  * `Betweenness (structural):` 0.00053 | `Closeness (structural):` 0.130945
  * `Imports (Out-Degree: 1):` abc, enum, logging, opentelemetry.context, opentelemetry.sdk.environment_variables, opentelemetry.trace, opentelemetry.trace.span, opentelemetry.util.types...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/tests/logs/test_handler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.081)
- **Top Global Matches:** file_cluster_15: 7.081, file_cluster_12: 7.626, file_cluster_13: 8.539
- **Magnitude:** 203.94 | **LOC:** 593 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.2%), Complexity Load (formerly Cognitive Load) (14.3%), Connectivity (formerly Api Exposure) (10.9%)
- **Documentation Coverage:** 75.8621% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_up_test_logging` **(Compute Cores)** (Impact: 6.5)
  * `test_otel_attribute_count_limit_respected_in_logging_handler` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* """Test that OTEL_ATTRIBUTE_COUNT_LIMIT is properly respected by LoggingHandler."""
  * `test_otel_attribute_count_limit_includes_code_attributes` **(I/O & Config Routines)** (Impact: 4.7)
    * *Intent:* """Test that OTEL_ATTRIBUTE_COUNT_LIMIT applies to all attributes including code attributes."""
  * `test_logging_handler_without_env_var_uses_default_limit` **(I/O & Config Routines)** (Impact: 4.3)
    * *Intent:* """Test that without OTEL_ATTRIBUTE_COUNT_LIMIT, default limit (128) should apply."""
  * `test_log_record_trace_correlation` **(I/O & Config Routines)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 70`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 7`, Test Assertions `test: 121`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` logging, opentelemetry._logs, opentelemetry.attributes, opentelemetry.sdk, opentelemetry.sdk._logs, opentelemetry.sdk.environment_variables, opentelemetry.semconv._incubating.attributes, opentelemetry.semconv.attributes...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/tests/metrics/test_metric_reader_storage.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.818)
- **Top Global Matches:** file_cluster_15: 7.818, file_cluster_11: 7.923, file_cluster_13: 8.045
- **Magnitude:** 199.7 | **LOC:** 968 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.3%), Connectivity (formerly Api Exposure) (9.1%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_view_instrument_match_conflict_1` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* # There is a conflict between views and instruments. observable_counter_foo = _ObservableCounter( "f...
  * `test_forwards_calls_to_view_instrument_match` **(Many-Argument Workhorses)** (Impact: 6.5)
  * `test_view_instrument_match_conflict_6` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* # There is no conflict because the instrument data points are # different. observable_counter = _Obs...
  * `test_view_instrument_match_conflict_8` **(I/O & Config Routines)** (Impact: 4.3)
    * *Intent:* # There is a conflict because the histogram-matching view changes the # default aggregation of the h...
  * `test_creates_view_instrument_matches` **(Annotated & Test Methods)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 79`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 191`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` logging, opentelemetry.context, opentelemetry.sdk.metrics._internal.aggregation, opentelemetry.sdk.metrics._internal.instrument, opentelemetry.sdk.metrics._internal.measurement, opentelemetry.sdk.metrics._internal.metric_reader_storage, opentelemetry.sdk.metrics._internal.sdk_configuration, opentelemetry.sdk.metrics.export...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_shared_internal/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.314)
- **Top Global Matches:** file_cluster_5: 7.314, file_cluster_12: 7.386, file_cluster_7: 9.428
- **Magnitude:** 182.14 | **LOC:** 246 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 8.329; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (93.7%), Guard Balance (formerly Safety Score) (69.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_should_export_batch` **(Stateful Encapsulated Methods)** (Impact: 12.7)
  * `emit` **(Type Conversions)** (Impact: 9.3)
  * `shutdown` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `_export` **(Stateful Encapsulated Methods)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 37
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.329
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.058438
  * `Imports (Out-Degree: 0):` __future__, abc, collections, enum, inspect, logging, opentelemetry.context, opentelemetry.util._once...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/tests/metrics/test_aggregation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.519)
- **Top Global Matches:** file_cluster_13: 7.519, file_cluster_2: 7.786, file_cluster_10: 7.978
- **Magnitude:** 174.56 | **LOC:** 765 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.6%), Connectivity (formerly Api Exposure) (10.5%), Complexity Load (formerly Cognitive Load) (6.5%)
- **Documentation Coverage:** 65.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_collection_aligned_histogram_bucket_reservoir` **(I/O & Config Routines)** (Impact: 8.0)
  * `test_aggregate_delta` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ `SynchronousSumAggregation` aggregates data for sum metric points """
  * `test_aggregate_cumulative` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ `SynchronousSumAggregation` aggregates data for sum metric points """
  * `test_collect_delta` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ `SynchronousSumAggregation` collects sum metric points """
  * `test_collect_cumulative` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ `SynchronousSumAggregation` collects number data points """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 62`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 9`, Test Assertions `test: 177`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` math, opentelemetry.context, opentelemetry.sdk.metrics._internal.aggregation, opentelemetry.sdk.metrics._internal.exemplar, opentelemetry.sdk.metrics._internal.instrument, opentelemetry.sdk.metrics._internal.measurement, opentelemetry.sdk.metrics._internal.view, opentelemetry.sdk.metrics.export...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_configuration/models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.483)
- **Top Global Matches:** file_cluster_5: 7.483, file_cluster_0: 10.551, file_cluster_7: 10.585
- **Magnitude:** 170.68 | **LOC:** 764 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 6.252; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.7%), Guard Balance (formerly Safety Score) (61.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (13.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Class / Struct Declarations `class_start: 84`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 84`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.252
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007752
  * `Imports (Out-Degree: 0):` __future__, dataclasses, enum, typing, typing_extensions
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/instrument.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.749)
- **Top Global Matches:** file_cluster_5: 6.749, file_cluster_12: 7.556, file_cluster_7: 9.241
- **Magnitude:** 162.4 | **LOC:** 335 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **10**; blast radius 20.694; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.6%), Complexity Load (formerly Cognitive Load) (50.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 22.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `callback` **(Defensive Guards)** (Impact: 7.8)
  * `add` **(Generic / Templated Code)** (Impact: 7.8)
  * `record` **(Many-Argument Workhorses)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.694
  * `Betweenness (structural):` 0.015844 | `Closeness (structural):` 0.1832
  * `Imports (Out-Degree: 4):` __future__, logging, opentelemetry.context, opentelemetry.metrics, opentelemetry.metrics._internal.instrument, opentelemetry.sdk.metrics, opentelemetry.sdk.metrics._internal.measurement, opentelemetry.sdk.util.instrumentation...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/tests/trace/test_sampling.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.381)
- **Top Global Matches:** file_cluster_15: 7.381, file_cluster_12: 7.609, file_cluster_13: 7.942
- **Magnitude:** 156.9 | **LOC:** 539 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.8%), Complexity Load (formerly Cognitive Load) (12.6%), Connectivity (formerly Api Exposure) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exec_parent_based` **(Many-Argument Workhorses)** (Impact: 11.8)
    * *Intent:* # pylint:disable=too-many-statements
  * `test_always_on` **(Compute Cores)** (Impact: 6.8)
  * `test_always_off` **(Compute Cores)** (Impact: 6.6)
  * `_create_parent` **(Stateful Encapsulated Methods)** (Impact: 4.9)
  * `test_default_on` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 57`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 98`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` contextlib, opentelemetry, opentelemetry.sdk.trace, sys, typing, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/exponential_histogram/buckets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.298)
- **Top Global Matches:** file_cluster_12: 7.298, file_cluster_7: 8.202, file_cluster_5: 8.955
- **Magnitude:** 156.28 | **LOC:** 191 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 6.984; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.9%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `downscale` **(Stateful Encapsulated Methods)** (Impact: 14.5)
    * *Intent:* """ Rotates, then collapses 2 ** amount to 1 buckets. """
  * `__len__` **(Compute Cores)** (Impact: 6.1)
  * `__getitem__` **(Parameter Forwarders)** (Impact: 3.9)
  * `copy_empty` **(Compute Cores)** (Impact: 3.5)
  * `grow` **(Stateful Encapsulated Methods)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.984
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.11744
  * `Imports (Out-Degree: 0):` math
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `opentelemetry_sdk-1.40.0/tests/logs/test_multi_log_processor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.088)
- **Top Global Matches:** file_cluster_12: 7.088, file_cluster_15: 9.089, file_cluster_16: 9.503
- **Magnitude:** 140.82 | **LOC:** 203 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (78.2%), Guard Balance (formerly Safety Score) (60.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_force_flush_delayed` **(Type Conversions)** (Impact: 6.7)
  * `test_on_emit` **(Compute Cores)** (Impact: 6.2)
  * `test_on_force_flush` **(Compute Cores)** (Impact: 6.2)
  * `test_on_shutdown` **(Compute Cores)** (Impact: 6.1)
  * `on_emit` **(Parameter Forwarders)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` abc, logging, opentelemetry._logs, opentelemetry.sdk._logs._internal, threading, time, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/export/__init__.py` (PYTHON) | Magnitude: 266.68 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 362), Structural Keywords (return/def/void/export) (structural_boundaries: 89), Variable Declarations (core_var_decl: 56), State Mutation (state_mutation: 48)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/export/__init__.py` (PYTHON) | Magnitude: 126.6 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 181), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Calls & Signatures With Arguments (args: 24), Function Declarations (func_start: 24)
- `opentelemetry_sdk-1.40.0/tests/metrics/integration_test/test_exemplars.py` (PYTHON) | Magnitude: 78.72 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 283), Variable Declarations (core_var_decl: 166), snake_case Names (design_snake_case: 164), State Mutation (state_mutation: 47)
- `opentelemetry_sdk-1.40.0/tests/metrics/test_exemplarfilter.py` (PYTHON) | Magnitude: 30.76 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 20)
- `opentelemetry_sdk-1.40.0/tests/logs/test_logger_provider_cache.py` (PYTHON) | Magnitude: 56.96 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `opentelemetry_sdk-1.40.0/tests/metrics/test_point.py` (PYTHON) | Magnitude: 77.36 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 232), Variable Declarations (core_var_decl: 76), snake_case Names (design_snake_case: 76), State Mutation (state_mutation: 38)
- `opentelemetry_sdk-1.40.0/tests/resources/test_resources.py` (PYTHON) | Magnitude: 257.0 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 712), Test Assertions (test: 211), State Mutation (state_mutation: 108), Variable Declarations (core_var_decl: 87)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `opentelemetry_sdk-1.40.0/tests/metrics/integration_test/test_exporter_concurrency.py` (PYTHON) | Magnitude: 38.9 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 25), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 11)
- `opentelemetry_sdk-1.40.0/tests/metrics/test_metric_reader_storage.py` (PYTHON) | Magnitude: 199.7 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 810), Test Assertions (test: 191), Variable Declarations (core_var_decl: 187), snake_case Names (design_snake_case: 187)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/_shared_internal/__init__.py` (PYTHON) | Magnitude: 182.14 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 46), State Mutation (state_mutation: 38), Private Scope (private/static/_name) (encapsulation: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `opentelemetry_sdk-1.40.0/tests/trace/export/test_export.py` (PYTHON) | Magnitude: 130.3 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 249), Variable Declarations (core_var_decl: 62), snake_case Names (design_snake_case: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 58)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/__init__.py` -> **Severity: 4.057** (Bridge: 0.0406 * Flux: 99.9993%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/aggregation.py` -> **Severity: 2.565** (Bridge: 0.0257 * Flux: 100.0%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py` -> **Severity: 2.34** (Bridge: 0.0234 * Flux: 99.9956%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/_tracer_metrics.py` -> **Severity: 1.917** (Bridge: 0.0205 * Flux: 93.6488%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/instrument.py` -> **Severity: 1.564** (Bridge: 0.0158 * Flux: 98.7196%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/environment_variables/__init__.py` -> **Severity: 21.498** (Embedded: 0.2985 * Error Risk: 72.02%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/resources/__init__.py` -> **Severity: 20.554** (Embedded: 0.2716 * Error Risk: 75.6911%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/util/instrumentation.py` -> **Severity: 15.373** (Embedded: 0.2616 * Error Risk: 58.7577%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/__init__.py` -> **Severity: 14.713** (Embedded: 0.2132 * Error Risk: 69.0157%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/instrument.py` -> **Severity: 11.286** (Embedded: 0.1832 * Error Risk: 61.6029%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/aggregation.py` -> **Severity: 2647.739** (Blast Radius: 27.053 * Doc Risk: 97.8723%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/__init__.py` -> **Severity: 2620.0** (Blast Radius: 26.2 * Doc Risk: 100.0%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/util/instrumentation.py` -> **Severity: 2474.0** (Blast Radius: 24.74 * Doc Risk: 100.0%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/_sampling_experimental/_util.py` -> **Severity: 2309.5** (Blast Radius: 23.095 * Doc Risk: 100.0%)
- `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/resources/__init__.py` -> **Severity: 2172.08** (Blast Radius: 27.151 * Doc Risk: 80.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5508 call pairs -- scoped 40.8%, unique 0.0%, ambiguous 5.9%, external 53.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 5508 | 40.8% | 0.0% | 5.9% | 53.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 100 source files by call graph, 0 headers by include count, 30 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/instrument.py` | 22 (+3 possible) | 71 | 0 |
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/trace/__init__.py` | 20 (+3 possible) | 122 | 117 |
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/export/__init__.py` | 18 (+2 possible) | 58 | 9 |
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/metrics/_internal/__init__.py` | 14 (+4 possible) | 63 | 49 |
| `opentelemetry_sdk-1.40.0/src/opentelemetry/sdk/resources/__init__.py` | 11 (+2 possible) | 65 | 69 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 13 | 13 | 0 |
| typing_extensions | 10 | 10 | 0 |
| psutil | 2 | 2 | 0 |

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
