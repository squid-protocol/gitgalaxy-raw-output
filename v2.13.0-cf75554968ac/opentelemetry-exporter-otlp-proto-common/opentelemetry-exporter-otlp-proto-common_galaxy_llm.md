# ARCHITECTURAL_BRIEF: opentelemetry-exporter-otlp-proto-common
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
- **Scope:** 14 analyzed artifact(s), 2971 LOC.
- **Load-bearing artifact:** `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_log_encoder.py` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` at magnitude 225.46 (structural weight, not risk).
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
| Total Artifacts | 20 |
| Analyzed Artifacts (Scanned) | 14 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 2971 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 70.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4822 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1742 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.25 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 14 | 2971 | 100.0% |

## 4.1 SOURCE ENCODINGS
All 14 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 43%, Large Core Modules 29%, Encapsulated Accessors Files 14%, Generic / Templated Code Files 7%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 14 | 100.0% |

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
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 67.4 | 15.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 73.8 | 51.8 | 50.7 | 50.7 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 20.1 | 8.8 | 6.2 | 20.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 35.5 | 19.3 | 19.3 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.5 | 95.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 13 | 4 | 2 | `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_log_encoder.py` |
| cleanup | 3 | 2 | 1 | `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_attribute_encoder.py` |
| guards | 55 | 6 | 16 | `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` |
| danger | 40 | 7 | 7 | `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 40 | 12 | 5 | `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_metrics_encoder.py` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 4 | 2 | 1 | `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` |
| tests | 55 | 4 | 18 | `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_metrics_encoder.py` |
| docs | 2 | 1 | 0 | `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` |
| debt | 0 | 0 | 0 | - |
| mutation | 1434 | 13 | 293 | `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_metrics_encoder.py` |
| dead_code | 17 | 4 | 3 | `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_metrics_encoder.py` |
| credential | 0 | 0 | 0 | - |
| threat | 5 | 1 | 0 | `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_metrics_encoder.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/__init__.py` (Hits: 0)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` (Hits: 0)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py`) — 6 inbound connections
2. **__init__.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py`) — 2 inbound connections
3. **__init__.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder/__init__.py`) — 2 inbound connections
4. **__init__.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py`) — 1 inbound connections
5. **_log_encoder.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_log_encoder.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_log_encoder.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_log_encoder.py`) — 13 outbound dependencies
2. **test_trace_encoder.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_trace_encoder.py`) — 13 outbound dependencies
3. **__init__.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py`) — 12 outbound dependencies
4. **test_metrics_encoder.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_metrics_encoder.py`) — 12 outbound dependencies
5. **__init__.py** (`opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py`) — 9 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_encode_metric` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py`) -> Impact: **36.0** | LOC: 97
- `_encode_value` **(Defensive Guards)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py`) -> Impact: **20.6** | LOC: 31
- `_encode_exemplars` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py`) -> Impact: **13.4** | LOC: 42
  * *Intent:* """ Converts a list of SDK Exemplars into a list of protobuf Exemplars. Args: sdk_exemplars (list): The list of exemplars from the OpenTelemetry SDK. ...
- `_get_temporality` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py`) -> Impact: **13.1** | LOC: 55
- `_encode_resource_spans` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder/__init__.py`) -> Impact: **10.8** | LOC: 46
- `_get_aggregation` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py`) -> Impact: **10.5** | LOC: 36
- `_encode_resource_logs` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py`) -> Impact: **10.2** | LOC: 35
- `_encode_array` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py`) -> Impact: **9.4** | LOC: 15
- `_encode_attributes` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py`) -> Impact: **7.8** | LOC: 17
- `test_encode_no_body` **(Compute Cores)** (@ `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_log_encoder.py`) -> Impact: **7.6** | LOC: 11

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `opentelemetry_exporter_otlp_proto_common-1.40.0/tests` | 5 | 225.56 | 0.82% | 0.0% |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder` | 1 | 225.46 | 60.66% | 0.0% |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder` | 1 | 111.9 | 63.58% | 0.0% |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal` | 1 | 79.78 | 22.51% | 0.0% |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder` | 1 | 56.14 | 67.44% | 0.0% |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common` | 4 | 55.28 | 0.0% | 0.0% |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/version` | 1 | 11.52 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` -> **100.0%** Exposure
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py` -> **100.0%** Exposure
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` -> **100.0%** Exposure
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder/__init__.py` -> **100.0%** Exposure
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/__init__.py` -> **19.3179%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_metrics_encoder.py` -> **9** Orphaned Functions | **0** Duplicates
- `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_attribute_encoder.py` -> **3** Orphaned Functions | **0** Duplicates
- `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_log_encoder.py` -> **3** Orphaned Functions | **0** Duplicates
- `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_trace_encoder.py` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `82` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.8)
- **Top Global Matches:** file_cluster_4: 6.8, file_cluster_6: 8.605, file_cluster_12: 12.899
- **Magnitude:** 225.46 | **LOC:** 389 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 94.483; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.5%), Complexity Load (formerly Cognitive Load) (60.7%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_encode_metric` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `_encode_exemplars` **(Stateful Encapsulated Methods)** (Impact: 13.4)
    * *Intent:* """ Converts a list of SDK Exemplars into a list of protobuf Exemplars. Args: sdk_exemplars (list): ...
  * `_get_temporality` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `_get_aggregation` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `_encode_resource_metrics` **(Stateful Encapsulated Methods)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 49`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 94.483
  * `Betweenness (structural):` 0.012821 | `Closeness (structural):` 0.153846
  * `Imports (Out-Degree: 1):` __future__, logging, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.proto.collector.metrics.v1.metrics_service_pb2, opentelemetry.proto.metrics.v1, opentelemetry.proto.resource.v1.resource_pb2, opentelemetry.sdk.environment_variables, opentelemetry.sdk.metrics...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.122)
- **Top Global Matches:** file_cluster_5: 6.122, file_cluster_12: 8.062, file_cluster_7: 9.467
- **Magnitude:** 111.9 | **LOC:** 193 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 85.09; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.8%), Complexity Load (formerly Cognitive Load) (63.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_encode_resource_spans` **(Stateful Encapsulated Methods)** (Impact: 10.8)
  * `_encode_events` **(Stateful Encapsulated Methods)** (Impact: 5.0)
  * `_encode_links` **(Stateful Encapsulated Methods)** (Impact: 4.9)
  * `_encode_trace_state` **(Encapsulated Accessors)** (Impact: 4.6)
  * `_span_flags` **(Encapsulated Accessors)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 13`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 85.09
  * `Betweenness (structural):` 0.00641 | `Closeness (structural):` 0.153846
  * `Imports (Out-Degree: 1):` collections, logging, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.proto.collector.trace.v1.trace_service_pb2, opentelemetry.proto.trace.v1.trace_pb2, opentelemetry.sdk.trace, opentelemetry.trace, opentelemetry.trace.span...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_metrics_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.481)
- **Top Global Matches:** file_cluster_2: 5.481, file_cluster_15: 6.978, file_cluster_17: 7.268
- **Magnitude:** 87.56 | **LOC:** 1102 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 35.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (6.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_encoding_exception_reraise` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* # this number is too big to fit in a signed 64-bit proto field and causes a ValueError big_number = ...
  * `test_encode_sum_int` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_encode_sum_double` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_encode_gauge_int` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_encode_gauge_double` **(I/O & Config Routines)** (Impact: 2.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 35.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` opentelemetry.exporter.otlp.proto.common._internal.metrics_encoder, opentelemetry.exporter.otlp.proto.common.metrics_encoder, opentelemetry.proto.collector.metrics.v1.metrics_service_pb2, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.metrics.v1, opentelemetry.proto.resource.v1.resource_pb2, opentelemetry.sdk.metrics, opentelemetry.sdk.metrics.export...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.003)
- **Top Global Matches:** file_cluster_5: 7.003, file_cluster_12: 8.233, file_cluster_7: 8.674
- **Magnitude:** 79.78 | **LOC:** 178 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **9**; blast radius 311.691; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_encode_value` **(Defensive Guards)** (Impact: 20.6)
  * `_encode_array` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `_encode_attributes` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `_get_resource_data` **(Stateful Encapsulated Methods)** (Impact: 5.2)
  * `_encode_instrumentation_scope` **(Encapsulated Accessors)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 311.691
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.549451
  * `Imports (Out-Degree: 0):` __future__, collections.abc, logging, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.resource.v1.resource_pb2, opentelemetry.sdk.trace, opentelemetry.sdk.util.instrumentation, opentelemetry.util.types...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_log_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.373)
- **Top Global Matches:** file_cluster_12: 6.373, file_cluster_15: 6.601, file_cluster_2: 7.67
- **Magnitude:** 69.7 | **LOC:** 694 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 35.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.1%), Connectivity (formerly Api Exposure) (3.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_encode_no_body` **(Compute Cores)** (Impact: 7.6)
  * `get_test_logs` **(I/O & Config Routines)** (Impact: 3.4)
  * `_get_sdk_log_data` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* # pylint:disable=too-many-locals ctx_log1 = set_span_in_context( NonRecordingSpan( SpanContext( 8956...
  * `_get_test_logs_dropped_attributes` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_dropped_attributes_count` **(Defensive Guards)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 35.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` opentelemetry._logs, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.exporter.otlp.proto.common._log_encoder, opentelemetry.proto.collector.logs.v1.logs_service_pb2, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.logs.v1.logs_pb2, opentelemetry.proto.resource.v1.resource_pb2, opentelemetry.sdk._logs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.421)
- **Top Global Matches:** file_cluster_5: 7.421, file_cluster_12: 7.436, file_cluster_0: 9.483
- **Magnitude:** 56.14 | **LOC:** 108 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 79.251; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.5%), Complexity Load (formerly Cognitive Load) (67.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_encode_resource_logs` **(Stateful Encapsulated Methods)** (Impact: 10.2)
  * `_encode_log` **(Stateful Encapsulated Methods)** (Impact: 5.7)
  * `encode_logs` **(Generic / Templated Code)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 79.251
  * `Betweenness (structural):` 0.00641 | `Closeness (structural):` 0.102564
  * `Imports (Out-Degree: 1):` collections, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.proto.collector.logs.v1.logs_service_pb2, opentelemetry.proto.logs.v1.logs_pb2, opentelemetry.sdk._logs, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_trace_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.468)
- **Top Global Matches:** file_cluster_12: 6.468, file_cluster_2: 7.022, file_cluster_15: 7.147
- **Magnitude:** 41.34 | **LOC:** 504 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 35.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_exhaustive_test_spans` **(I/O & Config Routines)** (Impact: 3.4)
  * `get_exhaustive_otel_span_list` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_encode_status_code_translations` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_encode_spans` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 24`
* *Defense:* Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 35.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.exporter.otlp.proto.common._internal.trace_encoder, opentelemetry.exporter.otlp.proto.common.trace_encoder, opentelemetry.proto.collector.trace.v1.trace_service_pb2, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.resource.v1.resource_pb2, opentelemetry.proto.trace.v1.trace_pb2, opentelemetry.sdk.trace...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_attribute_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.393)
- **Top Global Matches:** file_cluster_13: 6.393, file_cluster_2: 6.433, file_cluster_11: 7.515
- **Magnitude:** 16.44 | **LOC:** 124 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 35.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.9%), Connectivity (formerly Api Exposure) (6.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_encode_attributes_all_kinds` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_encode_attributes_error_list_none` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_encode_attributes_error_logs_key` **(Annotated & Test Methods)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 35.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` logging, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.proto.common.v1.common_pb2, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_log_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.515)
- **Top Global Matches:** file_cluster_2: 3.515, file_cluster_17: 4.839, file_cluster_13: 5.413
- **Magnitude:** 14.08 | **LOC:** 21 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 51.072; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%), Mutation Surface (formerly State Flux) (19.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 51.072
  * `Betweenness (structural):` 0.00641 | `Closeness (structural):` 0.076923
  * `Imports (Out-Degree: 1):` opentelemetry.exporter.otlp.proto.common._internal._log_encoder
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/metrics_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.515)
- **Top Global Matches:** file_cluster_2: 3.515, file_cluster_17: 4.839, file_cluster_13: 5.413
- **Magnitude:** 14.08 | **LOC:** 21 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 51.072; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%), Mutation Surface (formerly State Flux) (19.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 51.072
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.076923
  * `Imports (Out-Degree: 1):` opentelemetry.exporter.otlp.proto.common._internal.metrics_encoder
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/trace_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.515)
- **Top Global Matches:** file_cluster_2: 3.515, file_cluster_17: 4.839, file_cluster_13: 5.413
- **Magnitude:** 14.08 | **LOC:** 21 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 45.995; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%), Mutation Surface (formerly State Flux) (19.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.995
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.076923
  * `Imports (Out-Degree: 1):` opentelemetry.exporter.otlp.proto.common._internal.trace_encoder
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.354)
- **Top Global Matches:** file_cluster_2: 4.354, file_cluster_17: 5.358, file_cluster_13: 5.736
- **Magnitude:** 13.04 | **LOC:** 19 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 35.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (19.3%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 35.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` opentelemetry.exporter.otlp.proto.common.version
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/version/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.095)
- **Top Global Matches:** file_cluster_2: 3.095, file_cluster_17: 5.609, file_cluster_13: 6.647
- **Magnitude:** 11.52 | **LOC:** 16 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 66.304; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (19.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 66.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.076923
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 35.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_attribute_encoder.py` (PYTHON) | Magnitude: 16.44 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Test Assertions (test: 18), Variable Declarations (core_var_decl: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py` (PYTHON) | Magnitude: 56.14 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 21)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` -> **Severity: 1.282** (Bridge: 0.0128 * Flux: 100.0%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py` -> **Severity: 0.641** (Bridge: 0.0064 * Flux: 100.0%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder/__init__.py` -> **Severity: 0.641** (Bridge: 0.0064 * Flux: 100.0%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_log_encoder.py` -> **Severity: 0.124** (Bridge: 0.0064 * Flux: 19.3179%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` -> **Severity: 32.885** (Embedded: 0.5495 * Error Risk: 59.8507%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder/__init__.py` -> **Severity: 11.359** (Embedded: 0.1538 * Error Risk: 73.8367%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` -> **Severity: 10.379** (Embedded: 0.1538 * Error Risk: 67.4645%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py` -> **Severity: 7.128** (Embedded: 0.1026 * Error Risk: 69.4985%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_log_encoder.py` -> **Severity: 3.901** (Embedded: 0.0769 * Error Risk: 50.7142%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` -> **Severity: 31169.1** (Blast Radius: 311.691 * Doc Risk: 100.0%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` -> **Severity: 8660.945** (Blast Radius: 94.483 * Doc Risk: 91.6667%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder/__init__.py` -> **Severity: 8509.0** (Blast Radius: 85.09 * Doc Risk: 100.0%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py` -> **Severity: 7925.1** (Blast Radius: 79.251 * Doc Risk: 100.0%)
- `opentelemetry_exporter_otlp_proto_common-1.40.0/tests/test_attribute_encoder.py` -> **Severity: 3584.0** (Blast Radius: 35.84 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 372 call pairs -- scoped 19.9%, unique 0.0%, ambiguous 0.8%, external 79.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 372 | 19.9% | 0.0% | 0.8% | 79.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 8 source files by call graph, 0 headers by include count, 6 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/__init__.py` | 6 | 16 | 35 |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/_log_encoder/__init__.py` | 1 | 3 | 4 |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/metrics_encoder/__init__.py` | 1 | 9 | 11 |
| `opentelemetry_exporter_otlp_proto_common-1.40.0/src/opentelemetry/exporter/otlp/proto/common/_internal/trace_encoder/__init__.py` | 1 | 2 | 4 |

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
