# ARCHITECTURAL_BRIEF: opentelemetry-instrumentation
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
- **Scope:** 26 analyzed artifact(s), 3200 LOC.
- **Load-bearing artifact:** `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py` -- 5 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` -- pulls in 21 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` at magnitude 371.08 (structural weight, not risk).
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
| Total Artifacts | 32 |
| Analyzed Artifacts (Scanned) | 26 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 3200 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 81.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5069 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.1911 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0225 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 26 | 3200 | 100.0% |

## 4.1 SOURCE ENCODINGS
All 26 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Encapsulated Accessors Files 27%, Data / Markup / Trivial 15%, Declarative / Non-Code 15%, Parameter Forwarders Files 15%, Large Core Modules (3) 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 26 | 100.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 76.1 | 18.6 | 4.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 53.1 | 58.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 25.5 | 2.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 2.5 | 1.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 50.4 | 13.7 | 9.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 23.7 | 0.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.1 | 5.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 69.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 46 | 12 | 5 | `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_load.py` |
| cleanup | 26 | 9 | 3 | `opentelemetry_instrumentation-0.61b0/tests/test_utils.py` |
| guards | 141 | 15 | 13 | `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` |
| danger | 121 | 20 | 10 | `opentelemetry_instrumentation-0.61b0/tests/test_semconv.py` |
| concurrency | 12 | 3 | 0 | `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py` |
| connectivity | 259 | 21 | 28 | `opentelemetry_instrumentation-0.61b0/tests/test_dependencies.py` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/bootstrap.py` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 2 | 2 | 0 | `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py` |
| events | 19 | 4 | 1 | `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/_load.py` |
| tests | 506 | 11 | 48 | `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_load.py` |
| docs | 35 | 9 | 5 | `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/instrumentor.py` |
| debt | 29 | 7 | 1 | `opentelemetry_instrumentation-0.61b0/tests/test_dependencies.py` |
| mutation | 905 | 23 | 75 | `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_load.py` |
| dead_code | 126 | 12 | 13 | `opentelemetry_instrumentation-0.61b0/tests/test_semconv.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5139**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` (Hits: 0)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py` (Hits: 0)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/_load.py` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **dependencies.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py`) — 5 inbound connections
2. **utils.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py`) — 4 inbound connections
3. **version.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/version.py`) — 4 inbound connections
4. **__init__.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py`) — 3 inbound connections
5. **distro.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/distro.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_semconv.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py`) — 21 outbound dependencies
2. **__init__.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py`) — 13 outbound dependencies
3. **utils.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py`) — 12 outbound dependencies
4. **bootstrap.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/bootstrap.py`) — 9 outbound dependencies
5. **_load.py** (`opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/_load.py`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_set_status` **(Many-Argument Workhorses)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py`) -> Impact: **36.3** | LOC: 39
  * *Intent:* # No new attribute - db.user was removed with no replacement # General
- `http_status_to_status_code` **(Defensive Guards)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py`) -> Impact: **17.1** | LOC: 23
- `_filter_semconv_active_request_count_attr` **(Stateful Encapsulated Methods)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py`) -> Impact: **16.5** | LOC: 16
- `_load_instrumentors` **(Defensive Guards)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/_load.py`) -> Impact: **16.3** | LOC: 71
- `run` **(I/O & Config Routines)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py`) -> Impact: **15.2** | LOC: 85
- `_set_http_target` **(Stateful Encapsulated Methods)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py`) -> Impact: **12.9** | LOC: 14
- `get_dist_dependency_conflicts` **(Compute Cores)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py`) -> Impact: **12.6** | LOC: 25
- `initialize` **(Defensive Guards)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py`) -> Impact: **12.1** | LOC: 45
  * *Intent:* """ Setup auto-instrumentation, called by the sitecustomize module :param swallow_exceptions: Whether or not to propagate instrumentation exceptions t...
- `_set_http_method` **(Stateful Encapsulated Methods)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py`) -> Impact: **12.0** | LOC: 17
- `get_dependency_conflicts` **(Defensive Guards)** (@ `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py`) -> Impact: **12.0** | LOC: 33

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation` | 11 | 949.54 | 29.1% | 4.09% |
| `opentelemetry_instrumentation-0.61b0/tests` | 8 | 612.98 | 4.75% | 0.0% |
| `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation` | 4 | 284.18 | 0.0% | 0.0% |
| `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation` | 3 | 184.02 | 41.81% | 8.5% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py` -> **25.5132%** Exposure
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py` -> **19.9585%** Exposure
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/bootstrap.py` -> **15.0489%** Exposure
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` -> **9.9537%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py` -> **100.0%** Exposure
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py` -> **100.0%** Exposure
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/instrumentor.py` -> **100.0%** Exposure
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/propagators.py` -> **99.9999%** Exposure
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/sqlcommenter_utils.py` -> **99.9999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `opentelemetry_instrumentation-0.61b0/tests/test_dependencies.py` -> **13** Orphaned Functions | **19** Duplicates
- `opentelemetry_instrumentation-0.61b0/tests/test_semconv.py` -> **32** Orphaned Functions | **0** Duplicates
- `opentelemetry_instrumentation-0.61b0/tests/test_utils.py` -> **23** Orphaned Functions | **0** Duplicates
- `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_load.py` -> **15** Orphaned Functions | **0** Duplicates
- `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_run.py` -> **8** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `148` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.836)
- **Top Global Matches:** file_cluster_16: 6.836, file_cluster_0: 7.259, file_cluster_12: 8.244
- **Magnitude:** 371.08 | **LOC:** 642 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **21**; blast radius 66.891; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Guard Balance (formerly Safety Score) (58.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_set_status` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* # No new attribute - db.user was removed with no replacement # General
  * `_filter_semconv_active_request_count_attr` **(Stateful Encapsulated Methods)** (Impact: 16.5)
  * `_set_http_target` **(Stateful Encapsulated Methods)** (Impact: 12.9)
  * `_set_http_method` **(Stateful Encapsulated Methods)** (Impact: 12.0)
  * `_filter_semconv_duration_attrs` **(Stateful Encapsulated Methods)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 41`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 66.891
  * `Betweenness (structural):` 0.011667 | `Closeness (structural):` 0.164571
  * `Imports (Out-Degree: 1):` __future__, enum, opentelemetry.instrumentation.utils, opentelemetry.semconv._incubating.attributes.db_attributes, opentelemetry.semconv._incubating.attributes.http_attributes, opentelemetry.semconv._incubating.attributes.net_attributes, opentelemetry.semconv.attributes.client_attributes, opentelemetry.semconv.attributes.db_attributes...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_load.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.798)
- **Top Global Matches:** file_cluster_13: 7.798, file_cluster_12: 7.898, file_cluster_2: 9.159
- **Magnitude:** 222.46 | **LOC:** 546 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_load_instrumentors_dep_conflict` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `test_load_instrumentors` **(Many-Argument Workhorses)** (Impact: 4.5)
    * *Intent:* # Mock opentelemetry_pre_instrument entry points # pylint: disable=too-many-locals pre_ep_mock1 = Mo...
  * `test_load_instrumentors_module_not_found_error` **(Many-Argument Workhorses)** (Impact: 4.1)
  * `test_no_instrumentor_called_with_wildcard` **(Annotated & Test Methods)** (Impact: 4.0)
    * *Intent:* # Mock opentelemetry_pre_instrument entry points # pylint: disable=too-many-locals pre_ep_mock1 = Mo...
  * `test_load_instrumentors_import_error_does_not_stop_everything` **(Many-Argument Workhorses)** (Impact: 3.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 148`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 140`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` opentelemetry.instrumentation.auto_instrumentation, opentelemetry.instrumentation.dependencies, opentelemetry.instrumentation.environment_variables, opentelemetry.instrumentation.version, opentelemetry.util._importlib_metadata, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/tests/test_dependencies.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.391)
- **Top Global Matches:** file_cluster_15: 7.391, file_cluster_13: 7.682, file_cluster_12: 8.354
- **Magnitude:** 198.26 | **LOC:** 280 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.4%), Complexity Load (formerly Cognitive Load) (17.1%), Connectivity (formerly Api Exposure) (13.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_dist_dependency_conflicts_any_and_failed` **(Defensive Guards)** (Impact: 8.7)
    * *Intent:* # Tests when both "and" and "either" dependencies are specified but the "and" dependencies fail to r...
  * `test_get_dist_dependency_conflicts_and_any_failed` **(Defensive Guards)** (Impact: 8.7)
    * *Intent:* # Tests when both "and" and "either" dependencies are specified but the "either" dependencies fail t...
  * `test_get_dist_dependency_conflicts_any_and` **(Compute Cores)** (Impact: 8.5)
    * *Intent:* # Tests when both "and" and "either" dependencies are specified and both pass.
  * `test_get_dist_dependency_conflicts_any` **(Annotated & Test Methods)** (Impact: 6.5)
  * `version_side_effect` **(Compute Cores)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 19`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` opentelemetry.instrumentation.dependencies, opentelemetry.test.test_base, opentelemetry.util._importlib_metadata, packaging.requirements, pytest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/tests/test_semconv.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.704)
- **Top Global Matches:** file_cluster_7: 6.704, file_cluster_12: 8.001, file_cluster_5: 9.223
- **Magnitude:** 146.46 | **LOC:** 446 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.8%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_default_mode` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_multiple_stability_database_http_modes` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_set_status_for_non_http_code_with_recording_span` **(I/O & Config Routines)** (Impact: 2.4)
  * `test_non_recording_span` **(I/O & Config Routines)** (Impact: 2.3)
  * `test_status_code_http_default` **(I/O & Config Routines)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 116`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` opentelemetry.instrumentation._semconv, opentelemetry.semconv._incubating.attributes.db_attributes, opentelemetry.semconv.attributes.db_attributes, opentelemetry.trace.status, os, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/tests/test_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.417)
- **Top Global Matches:** file_cluster_15: 7.417, file_cluster_12: 7.426, file_cluster_13: 8.181
- **Magnitude:** 130.22 | **LOC:** 326 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.2%), Complexity Load (formerly Cognitive Load) (12.7%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_http_status_to_status_code_server` **(I/O & Config Routines)** (Impact: 4.6)
  * `test_http_status_to_status_code` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* # See https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/trace/se...
  * `test_http_status_to_status_code_redirect` **(Type Conversions)** (Impact: 3.4)
  * `test_http_status_to_status_code_none` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_suppress_instrumentation_key` **(Annotated & Test Methods)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 74`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` http, opentelemetry.context, opentelemetry.instrumentation.sqlcommenter_utils, opentelemetry.instrumentation.utils, opentelemetry.trace, unittest, wrapt
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.548)
- **Top Global Matches:** file_cluster_5: 6.548, file_cluster_12: 9.056, file_cluster_7: 9.113
- **Magnitude:** 130.0 | **LOC:** 228 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 119.996; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (39.1%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `http_status_to_status_code` **(Defensive Guards)** (Impact: 17.1)
  * `unwrap` **(Defensive Guards)** (Impact: 10.0)
    * *Intent:* """Given a function that was wrapped by wrapt.wrap_function_wrapper, unwrap it The object containing...
  * `_start_internal_or_server_span` **(Many-Argument Workhorses)** (Impact: 9.9)
  * `extract_attributes_from_object` **(Generic / Templated Code)** (Impact: 8.6)
  * `_suppress_instrumentation` **(Stateful Encapsulated Methods)** (Impact: 4.8)
    * *Intent:* """Suppress instrumentation within the context."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 20`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 119.996
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.257143
  * `Imports (Out-Degree: 0):` __future__, contextlib, importlib, opentelemetry, opentelemetry.context, opentelemetry.propagate, opentelemetry.trace, opentelemetry.trace.propagation.tracecontext...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.171)
- **Top Global Matches:** file_cluster_5: 8.171, file_cluster_12: 9.531, file_cluster_7: 9.991
- **Magnitude:** 114.32 | **LOC:** 188 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 86.598; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (60.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_dist_dependency_conflicts` **(Compute Cores)** (Impact: 12.6)
  * `get_dependency_conflicts` **(Defensive Guards)** (Impact: 12.0)
  * `_get_dependency_conflicts_any` **(Defensive Guards)** (Impact: 12.0)
    * *Intent:* # This is a helper functions designed to ease reading and meet linting requirements.
  * `__str__` **(Compute Cores)** (Impact: 5.9)
  * `__init__` **(Generic / Templated Code)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 86.598
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.24
  * `Imports (Out-Degree: 0):` __future__, logging, opentelemetry.util._importlib_metadata, packaging.requirements, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 11.072)
- **Top Global Matches:** file_cluster_9: 11.072, file_cluster_12: 12.357, file_cluster_7: 12.726
- **Magnitude:** 90.4 | **LOC:** 171 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 80.227; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (76.1%), Guard Balance (formerly Safety Score) (75.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(I/O & Config Routines)** (Impact: 15.2)
  * `initialize` **(Defensive Guards)** (Impact: 12.1)
    * *Intent:* """ Setup auto-instrumentation, called by the sitecustomize module :param swallow_exceptions: Whethe...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 21`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 80.227
  * `Betweenness (structural):` 0.053333 | `Closeness (structural):` 0.128
  * `Imports (Out-Degree: 5):` __future__, argparse, gevent, logging, opentelemetry.instrumentation.auto_instrumentation._load, opentelemetry.instrumentation.environment_variables, opentelemetry.instrumentation.utils, opentelemetry.instrumentation.version...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/bootstrap.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.604)
- **Top Global Matches:** file_cluster_16: 5.604, file_cluster_15: 7.51, file_cluster_13: 7.893
- **Magnitude:** 89.3 | **LOC:** 187 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 26.758; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.1%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `_find_installed_libraries` **(Stateful Encapsulated Methods)** (Impact: 7.3)
  * `_pip_check` **(Stateful Encapsulated Methods)** (Impact: 6.5)
    * *Intent:* """Ensures none of the instrumentations have dependency conflicts. Clean check reported as: 'No brok...
  * `_syscall` **(Stateful Encapsulated Methods)** (Impact: 6.4)
  * `wrapper` **(Defensive Guards)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.758
  * `Betweenness (structural):` 0.001667 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 2):` argparse, logging, opentelemetry.instrumentation.bootstrap_gen, opentelemetry.instrumentation.version, opentelemetry.util._importlib_metadata, packaging.requirements, subprocess, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/_load.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.574)
- **Top Global Matches:** file_cluster_12: 7.574, file_cluster_7: 8.52, file_cluster_5: 9.357
- **Magnitude:** 82.58 | **LOC:** 190 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 36.405; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_load_instrumentors` **(Defensive Guards)** (Impact: 16.3)
  * `_load_configurators` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `_load_distro` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `_mapping` **(Encapsulated Accessors)** (Impact: 4.5)
  * `dist_for` **(Parameter Forwarders)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.405
  * `Betweenness (structural):` 0.015 | `Closeness (structural):` 0.130909
  * `Imports (Out-Degree: 4):` functools, logging, opentelemetry.instrumentation.dependencies, opentelemetry.instrumentation.distro, opentelemetry.instrumentation.environment_variables, opentelemetry.instrumentation.version, opentelemetry.util._importlib_metadata, os
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/instrumentor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.702)
- **Top Global Matches:** file_cluster_5: 7.702, file_cluster_7: 8.137, file_cluster_12: 9.945
- **Magnitude:** 68.4 | **LOC:** 149 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 75.651; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.5%)
- **Documentation Coverage:** 46.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `instrument` **(Stateful Encapsulated Methods)** (Impact: 10.6)
    * *Intent:* """Instrument the library This method will be called without any optional arguments by the ``opentel...
  * `__new__` **(Parameter Forwarders)** (Impact: 4.2)
  * `uninstrument` **(Stateful Encapsulated Methods)** (Impact: 4.2)
    * *Intent:* """Uninstrument the library See ``BaseInstrumentor.instrument`` for more information regarding the u...
  * `_instrument` **(Encapsulated Accessors)** (Impact: 1.8)
    * *Intent:* """Instrument the library"""
  * `_uninstrument` **(Encapsulated Accessors)** (Impact: 1.8)
    * *Intent:* """Uninstrument the library"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 75.651
  * `Betweenness (structural):` 0.028333 | `Closeness (structural):` 0.173913
  * `Imports (Out-Degree: 2):` __future__, abc, logging, opentelemetry.instrumentation._semconv, opentelemetry.instrumentation.dependencies, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/propagators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.186)
- **Top Global Matches:** file_cluster_5: 7.186, file_cluster_12: 7.495, file_cluster_7: 9.032
- **Magnitude:** 60.06 | **LOC:** 126 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 34.738; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.7%), Connectivity (formerly Api Exposure) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inject` **(Many-Argument Workhorses)** (Impact: 5.6)
  * `set` **(Type Conversions)** (Impact: 4.7)
  * `inject` **(Generic / Templated Code)** (Impact: 2.5)
  * `set` **(Type Conversions)** (Impact: 2.3)
    * *Intent:* """Inject the provided key value pair in carrier."""
  * `set` **(Type Conversions)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 34.738
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 0):` abc, opentelemetry, opentelemetry.context.context, opentelemetry.propagators, opentelemetry.trace, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/tests/test_bootstrap.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.408)
- **Top Global Matches:** file_cluster_7: 7.408, file_cluster_12: 8.15, file_cluster_5: 9.252
- **Magnitude:** 47.24 | **LOC:** 120 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.0%), Complexity Load (formerly Cognitive Load) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUpClass` **(Annotated & Test Methods)** (Impact: 3.9)
  * `test_can_override_available_default_instrumentations` **(Annotated & Test Methods)** (Impact: 3.4)
  * `test_run_cmd_install` **(Annotated & Test Methods)** (Impact: 3.3)
  * `test_can_override_available_libraries` **(Annotated & Test Methods)** (Impact: 3.2)
  * `sample_packages` **(Type Conversions)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` io, opentelemetry.instrumentation, opentelemetry.instrumentation.bootstrap_gen, random, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/sqlcommenter_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 4.988)
- **Top Global Matches:** file_cluster_16: 4.988, file_cluster_2: 7.267, file_cluster_15: 7.404
- **Magnitude:** 37.62 | **LOC:** 67 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 26.758; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_sql_comment` **(Stateful Encapsulated Methods)** (Impact: 6.7)
    * *Intent:* """ Return a SQL comment with comma delimited key=value pairs created from **meta kwargs. """
  * `_add_sql_comment` **(Stateful Encapsulated Methods)** (Impact: 5.8)
    * *Intent:* """ Appends comments to the sql statement and returns it """
  * `_add_framework_tags` **(Encapsulated Accessors)** (Impact: 2.5)
    * *Intent:* """ Returns orm related tags if any set by the context """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.758
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 1):` opentelemetry, opentelemetry.instrumentation.utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_run.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.959)
- **Top Global Matches:** file_cluster_7: 7.959, file_cluster_12: 8.17, file_cluster_13: 9.532
- **Magnitude:** 30.58 | **LOC:** 117 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.0%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_execl` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_exporter` **(Annotated & Test Methods)** (Impact: 2.3)
  * `setUpClass` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_empty` **(Annotated & Test Methods)** (Impact: 1.7)
  * `test_non_empty` **(Annotated & Test Methods)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 33`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` opentelemetry.environment_variables, opentelemetry.instrumentation, os, os.path, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/distro.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.067)
- **Top Global Matches:** file_cluster_7: 7.067, file_cluster_12: 8.756, file_cluster_5: 9.291
- **Magnitude:** 28.98 | **LOC:** 71 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 48.132; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (37.0%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Parameter Forwarders)** (Impact: 4.2)
  * `load_instrumentor` **(Parameter Forwarders)** (Impact: 2.8)
  * `configure` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Configure the distribution"""
  * `_configure` **(Encapsulated Accessors)** (Impact: 1.8)
    * *Intent:* """Configure the distribution"""
  * `_configure` **(Encapsulated Accessors)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.132
  * `Betweenness (structural):` 0.026667 | `Closeness (structural):` 0.182857
  * `Imports (Out-Degree: 1):` abc, logging, opentelemetry.instrumentation.instrumentor, opentelemetry.util._importlib_metadata
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/tests/test_instrumentor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.817)
- **Top Global Matches:** file_cluster_12: 7.817, file_cluster_13: 8.207, file_cluster_15: 9.634
- **Magnitude:** 28.28 | **LOC:** 91 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.8%), Connectivity (formerly Api Exposure) (7.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_instrument_missing_dependency_raise` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_instrument_missing_dependency_log_error` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_protect` **(Annotated & Test Methods)** (Impact: 2.2)
  * `_instrument` **(Encapsulated Accessors)** (Impact: 1.8)
  * `_uninstrument` **(Encapsulated Accessors)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` logging, opentelemetry.instrumentation.dependencies, opentelemetry.instrumentation.instrumentor, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/tests/test_propagators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.176)
- **Top Global Matches:** file_cluster_7: 7.176, file_cluster_12: 7.941, file_cluster_5: 9.72
- **Magnitude:** 27.98 | **LOC:** 83 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_inject` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_get_set` **(Parameter Forwarders)** (Impact: 2.0)
  * `test_simple` **(Type Conversions)** (Impact: 1.7)
  * `test_append` **(Type Conversions)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` opentelemetry, opentelemetry.instrumentation, opentelemetry.instrumentation.propagators, opentelemetry.test.test_base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_initialize.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.534)
- **Top Global Matches:** file_cluster_7: 7.534, file_cluster_12: 9.5, file_cluster_5: 9.79
- **Magnitude:** 26.98 | **LOC:** 102 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.9%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_reraises_exceptions` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* # pylint:disable=no-self-use load_distro_mock.side_effect = ValueError("inner exception") with self....
  * `test_handles_exceptions` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* # pylint:disable=no-self-use load_distro_mock.side_effect = ValueError auto_instrumentation.initiali...
  * `test_handles_invalid_gevent_monkeypatch` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* # pylint:disable=no-self-use auto_instrumentation.initialize() logger_mock.error.assert_called_once_...
  * `test_handles_pythonpath_not_set` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_handles_pythonpath_set` **(Annotated & Test Methods)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` opentelemetry.instrumentation, os, os.path, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/tests/test_distro.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.097)
- **Top Global Matches:** file_cluster_7: 8.097, file_cluster_14: 9.779, file_cluster_5: 10.444
- **Magnitude:** 24.02 | **LOC:** 62 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 18.777; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
  * `load` **(Parameter Forwarders)** (Impact: 2.1)
  * `test_load_instrumentor` **(I/O & Config Routines)** (Impact: 2.1)
    * *Intent:* # pylint: disable=protected-access distro = MockDistro() instrumentor = MockInstrumetor() entry_poin...
  * `_instrument` **(Encapsulated Accessors)** (Impact: 1.8)
  * `_uninstrument` **(Encapsulated Accessors)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` opentelemetry.instrumentation.distro, opentelemetry.instrumentation.instrumentor, opentelemetry.util._importlib_metadata, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/bootstrap_gen.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.082)
- **Top Global Matches:** file_cluster_2: 2.082, file_cluster_17: 4.941, file_cluster_13: 6.272
- **Magnitude:** 21.14 | **LOC:** 225 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 38.13; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (11.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.08
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/environment_variables.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.663)
- **Top Global Matches:** file_cluster_2: 2.663, file_cluster_17: 5.363, file_cluster_13: 6.464
- **Magnitude:** 17.12 | **LOC:** 36 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 44.142; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.163333
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.095)
- **Top Global Matches:** file_cluster_2: 3.095, file_cluster_17: 5.609, file_cluster_13: 6.647
- **Magnitude:** 11.52 | **LOC:** 16 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 55.514; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 55.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.216
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/sitecustomize.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.887)
- **Top Global Matches:** file_cluster_2: 3.887, file_cluster_17: 4.978, file_cluster_13: 5.578
- **Magnitude:** 11.04 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 34.738; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.738
  * `Betweenness (structural):` 0.015 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 1):` opentelemetry.instrumentation.auto_instrumentation
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_instrumentation-0.61b0/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.777
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `opentelemetry_instrumentation-0.61b0/tests/auto_instrumentation/test_load.py` (PYTHON) | Magnitude: 222.46 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 418), State Mutation (state_mutation: 148), Test Assertions (test: 140), Variable Declarations (core_var_decl: 82)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `opentelemetry_instrumentation-0.61b0/tests/test_utils.py` (PYTHON) | Magnitude: 130.22 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 249), Test Assertions (test: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Variable Declarations (core_var_decl: 42)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py` -> **Severity: 5.333** (Bridge: 0.0533 * Flux: 100.0%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/instrumentor.py` -> **Severity: 2.833** (Bridge: 0.0283 * Flux: 100.0%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/distro.py` -> **Severity: 2.657** (Bridge: 0.0267 * Flux: 99.6316%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/_load.py` -> **Severity: 1.499** (Bridge: 0.015 * Flux: 99.9651%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` -> **Severity: 1.146** (Bridge: 0.0117 * Flux: 98.2512%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py` -> **Severity: 17.643** (Embedded: 0.2571 * Error Risk: 68.6097%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py` -> **Severity: 17.07** (Embedded: 0.24 * Error Risk: 71.1231%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/instrumentor.py` -> **Severity: 13.913** (Embedded: 0.1739 * Error Risk: 80.0%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/distro.py` -> **Severity: 11.073** (Embedded: 0.1829 * Error Risk: 60.5532%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/version.py` -> **Severity: 10.954** (Embedded: 0.216 * Error Risk: 50.7142%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py` -> **Severity: 8659.8** (Blast Radius: 86.598 * Doc Risk: 100.0%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` -> **Severity: 6689.1** (Blast Radius: 66.891 * Doc Risk: 100.0%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py` -> **Severity: 6666.45** (Blast Radius: 119.996 * Doc Risk: 55.5556%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py` -> **Severity: 4584.403** (Blast Radius: 80.227 * Doc Risk: 57.1429%)
- `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/_load.py` -> **Severity: 3640.5** (Blast Radius: 36.405 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 739 call pairs -- scoped 34.6%, unique 0.0%, ambiguous 0.8%, external 64.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 739 | 34.6% | 0.0% | 0.8% | 64.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 21 source files by call graph, 0 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/dependencies.py` | 5 | 19 | 29 |
| `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/utils.py` | 4 | 23 | 19 |
| `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/distro.py` | 3 | 4 | 17 |
| `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/_semconv.py` | 2 | 34 | 27 |
| `opentelemetry_instrumentation-0.61b0/src/opentelemetry/instrumentation/auto_instrumentation/__init__.py` | 2 (+1 possible) | 7 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| packaging | 3 | 3 | 0 |
| wrapt | 2 | 2 | 0 |
| gevent | 1 | 1 | 0 |
| pytest | 1 | 1 | 0 |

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
