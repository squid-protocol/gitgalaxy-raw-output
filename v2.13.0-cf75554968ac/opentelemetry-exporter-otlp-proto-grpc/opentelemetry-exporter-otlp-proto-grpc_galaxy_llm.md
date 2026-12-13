# ARCHITECTURAL_BRIEF: opentelemetry-exporter-otlp-proto-grpc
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
- **Scope:** 12 analyzed artifact(s), 3245 LOC.
- **Load-bearing artifact:** `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/__init__.py` -- 8 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` -- pulls in 32 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` at magnitude 319.26 (structural weight, not risk).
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
| Total Artifacts | 19 |
| Analyzed Artifacts (Scanned) | 12 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7 |
| Total LOC | 3245 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 63.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0981 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2933 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2222 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 12 | 3245 | 100.0% |

## 4.1 SOURCE ENCODINGS
All 12 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 50%, Data / Markup / Trivial 33%, Large Core Modules 17%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 12 | 100.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cert`: 1x Excluded (Unsupported Extension: '.cert')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 59.9 | 14.7 | 4.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 69.7 | 46.5 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 14.6 | 4.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.1 | 1.1 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 37.7 | 11.5 | 7.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 56.2 | 7.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 37.1 | 8.4 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.0 | 83.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 57 | 8 | 13 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_metrics_exporter.py` |
| cleanup | 34 | 6 | 9 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_exporter_mixin.py` |
| guards | 83 | 8 | 15 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` |
| danger | 112 | 8 | 22 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_trace_exporter.py` |
| concurrency | 11 | 3 | 2 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_exporter_mixin.py` |
| connectivity | 104 | 8 | 19 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_exporter_mixin.py` |
| io | 2 | 1 | 0 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 16 | 3 | 5 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_exporter_mixin.py` |
| serialization | 2 | 2 | 1 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` |
| regex | 0 | 0 | 0 | - |
| events | 8 | 1 | 0 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` |
| tests | 351 | 4 | 104 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_trace_exporter.py` |
| docs | 19 | 8 | 4 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` |
| debt | 8 | 4 | 2 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` |
| mutation | 850 | 10 | 169 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_trace_exporter.py` |
| dead_code | 66 | 4 | 18 | `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_exporter_mixin.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3095**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.15**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` (Hits: 2)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/__init__.py` (Hits: 0)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/_log_exporter/__init__.py` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/__init__.py`) — 8 inbound connections
2. **exporter.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py`) — 6 inbound connections
3. **__init__.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/version/__init__.py`) — 4 inbound connections
4. **__init__.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/_log_exporter/__init__.py`) — 1 inbound connections
5. **__init__.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **exporter.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py`) — 32 outbound dependencies
2. **test_otlp_exporter_mixin.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_exporter_mixin.py`) — 20 outbound dependencies
3. **test_otlp_logs_exporter.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/logs/test_otlp_logs_exporter.py`) — 18 outbound dependencies
4. **test_otlp_trace_exporter.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_trace_exporter.py`) — 18 outbound dependencies
5. **test_otlp_metrics_exporter.py** (`opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_metrics_exporter.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py`) -> Impact: **70.7** | LOC: 87
- `__init__` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py`) -> Impact: **37.7** | LOC: 61
- `__init__` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/trace_exporter/__init__.py`) -> Impact: **32.6** | LOC: 52
- `__init__` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/_log_exporter/__init__.py`) -> Impact: **32.5** | LOC: 51
- `_export` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py`) -> Impact: **26.6** | LOC: 82
- `_split_metrics_data` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py`) -> Impact: **21.5** | LOC: 83
- `_get_credentials` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py`) -> Impact: **19.3** | LOC: 43
- `test_aggregation_temporality` **(I/O & Config Routines)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_metrics_exporter.py`) -> Impact: **10.7** | LOC: 101
  * *Intent:* # pylint: disable=protected-access otlp_metric_exporter = OTLPMetricExporter() for ( temporality ) in otlp_metric_exporter._preferred_temporality.valu...
- `export` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py`) -> Impact: **9.8** | LOC: 18
- `_load_credentials` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py`) -> Impact: **9.0** | LOC: 20

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests` | 4 | 411.16 | 2.93% | 0.0% |
| `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc` | 2 | 333.86 | 29.93% | 7.31% |
| `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter` | 1 | 144.84 | 36.21% | 11.41% |
| `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/logs` | 2 | 98.98 | 2.55% | 0.0% |
| `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/trace_exporter` | 1 | 70.1 | 27.27% | 11.25% |
| `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/_log_exporter` | 1 | 68.98 | 36.42% | 11.72% |
| `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/version` | 1 | 11.52 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` -> **14.6202%** Exposure
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/_log_exporter/__init__.py` -> **11.7199%** Exposure
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py` -> **11.4098%** Exposure
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/trace_exporter/__init__.py` -> **11.2524%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` -> **99.9991%** Exposure
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py` -> **99.9618%** Exposure
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/_log_exporter/__init__.py` -> **98.9261%** Exposure
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/trace_exporter/__init__.py` -> **98.5352%** Exposure
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/__init__.py` -> **31.0026%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_exporter_mixin.py` -> **22** Orphaned Functions | **0** Duplicates
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_metrics_exporter.py` -> **18** Orphaned Functions | **0** Duplicates
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_trace_exporter.py` -> **16** Orphaned Functions | **0** Duplicates
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/logs/test_otlp_logs_exporter.py` -> **10** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `144` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.871)
- **Top Global Matches:** file_cluster_4: 9.871, file_cluster_5: 10.588, file_cluster_12: 11.395
- **Magnitude:** 319.26 | **LOC:** 513 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **32**; blast radius 125.132; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (59.9%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 70.7)
  * `_export` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `_get_credentials` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `_load_credentials` **(Stateful Encapsulated Methods)** (Impact: 9.0)
  * `shutdown` **(Stateful Encapsulated Methods)** (Impact: 6.7)
    * *Intent:* """ Shut down the exporter. Args: timeout_millis: Timeout in milliseconds for shutting down the expo...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 58`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 125.132
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.556818
  * `Imports (Out-Degree: 1):` abc, collections.abc, google.rpc.error_details_pb2, grpc, logging, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.exporter.otlp.proto.grpc, opentelemetry.proto.collector.logs.v1.logs_service_pb2...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_exporter_mixin.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.305)
- **Top Global Matches:** file_cluster_12: 7.305, file_cluster_5: 7.999, file_cluster_7: 8.877
- **Magnitude:** 169.16 | **LOC:** 574 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 36.963; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (56.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 92.9825% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Export` **(Many-Argument Workhorses)** (Impact: 9.0)
    * *Intent:* # pylint: disable=invalid-name,unused-argument
  * `test_otlp_exporter_endpoint` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `run` **(Encapsulated Accessors)** (Impact: 3.2)
  * `test_shutdown_interrupts_export_retry_backoff` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_timeout_set_correctly` **(Annotated & Test Methods)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Test Assertions `test: 84`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 36.963
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` concurrent.futures, google.protobuf.duration_pb2, google.rpc.error_details_pb2, grpc, logging, opentelemetry.exporter.otlp.proto.common.trace_encoder, opentelemetry.exporter.otlp.proto.grpc.exporter, opentelemetry.exporter.otlp.proto.grpc.version...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.474)
- **Top Global Matches:** file_cluster_5: 7.474, file_cluster_12: 7.807, file_cluster_7: 8.597
- **Magnitude:** 144.84 | **LOC:** 278 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 47.436; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 37.7)
  * `_split_metrics_data` **(Many-Argument Workhorses)** (Impact: 21.5)
  * `export` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `shutdown` **(Parameter Forwarders)** (Impact: 2.1)
  * `_translate_data` **(Encapsulated Accessors)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.436
  * `Betweenness (structural):` 0.009091 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` __future__, dataclasses, grpc, logging, opentelemetry.exporter.otlp.proto.common._internal.metrics_encoder, opentelemetry.exporter.otlp.proto.common.metrics_encoder, opentelemetry.exporter.otlp.proto.grpc.exporter, opentelemetry.proto.collector.metrics.v1.metrics_service_pb2...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_metrics_exporter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.241)
- **Top Global Matches:** file_cluster_12: 7.241, file_cluster_7: 8.521, file_cluster_5: 8.683
- **Magnitude:** 120.82 | **LOC:** 805 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 36.963; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.9%), Connectivity (formerly Api Exposure) (7.4%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_aggregation_temporality` **(I/O & Config Routines)** (Impact: 10.7)
    * *Intent:* # pylint: disable=protected-access otlp_metric_exporter = OTLPMetricExporter() for ( temporality ) i...
  * `test_exponential_explicit_bucket_histogram` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_otlp_headers_from_env` **(Annotated & Test Methods)** (Impact: 3.0)
    * *Intent:* # pylint: disable=unused-argument
  * `test_preferred_temporality` **(Annotated & Test Methods)** (Impact: 2.9)
    * *Intent:* # pylint: disable=protected-access exporter = OTLPMetricExporter( preferred_temporality={Counter: Ag...
  * `test_split_metrics_data_many_data_points` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # GIVEN metrics_data = MetricsData( resource_metrics=[ _resource_metrics( index=1, scope_metrics=[ _...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 17`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 104`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 36.963
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` grpc, logging, opentelemetry.exporter.otlp.proto.grpc.metric_exporter, opentelemetry.exporter.otlp.proto.grpc.version, opentelemetry.proto.common.v1.common_pb2, opentelemetry.sdk.environment_variables, opentelemetry.sdk.metrics, opentelemetry.sdk.metrics.export...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/test_otlp_trace_exporter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.084)
- **Top Global Matches:** file_cluster_12: 7.084, file_cluster_7: 7.815, file_cluster_5: 9.346
- **Magnitude:** 110.66 | **LOC:** 800 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 36.963; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUp` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* # pylint: disable=too-many-public-methods
  * `test_otlp_headers_from_env` **(Annotated & Test Methods)** (Impact: 3.6)
    * *Intent:* # pylint: disable=unused-argument
  * `test_translate_spans` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_translate_spans_multi` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_translate_key_values` **(Defensive Guards)** (Impact: 2.9)
    * *Intent:* # pylint:disable=no-member
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 2`, Test Assertions `test: 106`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 36.963
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` grpc, opentelemetry.attributes, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.exporter.otlp.proto.grpc.trace_exporter, opentelemetry.exporter.otlp.proto.grpc.version, opentelemetry.proto.collector.trace.v1.trace_service_pb2, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.resource.v1.resource_pb2...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/logs/test_otlp_logs_exporter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.657)
- **Top Global Matches:** file_cluster_12: 6.657, file_cluster_15: 8.682, file_cluster_13: 8.787
- **Magnitude:** 88.46 | **LOC:** 542 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 36.963; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.1%), Complexity Load (formerly Cognitive Load) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exported_log_without_trace_id` **(Compute Cores)** (Impact: 4.8)
  * `test_exported_log_without_span_id` **(Compute Cores)** (Impact: 4.8)
  * `test_kwargs_have_precedence_over_env_variables` **(Annotated & Test Methods)** (Impact: 3.2)
  * `setUp` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_translate_log_data` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 20`
* *Defense:* Test Assertions `test: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 36.963
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` google.protobuf.json_format, grpc, opentelemetry._logs, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.exporter.otlp.proto.grpc._log_exporter, opentelemetry.proto.collector.logs.v1.logs_service_pb2, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.logs.v1.logs_pb2...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/trace_exporter/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.172)
- **Top Global Matches:** file_cluster_5: 6.172, file_cluster_12: 8.476, file_cluster_7: 9.325
- **Magnitude:** 70.1 | **LOC:** 158 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 44.818; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Guard Balance (formerly Safety Score) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (36.3%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `shutdown` **(Parameter Forwarders)** (Impact: 2.1)
  * `_translate_data` **(Encapsulated Accessors)** (Impact: 1.9)
  * `force_flush` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Nothing is buffered in this exporter, so this method does nothing."""
  * `export` **(Generic / Templated Code)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.818
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` grpc, logging, opentelemetry.exporter.otlp.proto.common.trace_encoder, opentelemetry.exporter.otlp.proto.grpc.exporter, opentelemetry.proto.collector.trace.v1.trace_service_pb2, opentelemetry.proto.collector.trace.v1.trace_service_pb2_grpc, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.trace.v1.trace_pb2...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/_log_exporter/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.238)
- **Top Global Matches:** file_cluster_0: 7.238, file_cluster_12: 8.539, file_cluster_5: 8.547
- **Magnitude:** 68.98 | **LOC:** 131 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 47.436; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Guard Balance (formerly Safety Score) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (37.7%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `shutdown` **(Parameter Forwarders)** (Impact: 2.1)
  * `export` **(Generic / Templated Code)** (Impact: 2.0)
  * `_translate_data` **(Encapsulated Accessors)** (Impact: 1.9)
  * `force_flush` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Nothing is buffered in this exporter, so this method does nothing."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.436
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` grpc, opentelemetry.exporter.otlp.proto.common._log_encoder, opentelemetry.exporter.otlp.proto.grpc.exporter, opentelemetry.proto.collector.logs.v1.logs_service_pb2, opentelemetry.proto.collector.logs.v1.logs_service_pb2_grpc, opentelemetry.sdk._logs, opentelemetry.sdk._logs.export, opentelemetry.sdk.environment_variables...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.848)
- **Top Global Matches:** file_cluster_2: 4.848, file_cluster_17: 5.912, file_cluster_13: 6.233
- **Magnitude:** 14.6 | **LOC:** 80 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **1**; blast radius 241.967; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 241.967
  * `Betweenness (structural):` 0.045455 | `Closeness (structural):` 0.727273
  * `Imports (Out-Degree: 1):` .version
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/version/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.095)
- **Top Global Matches:** file_cluster_2: 3.095, file_cluster_17: 5.609, file_cluster_13: 6.647
- **Magnitude:** 11.52 | **LOC:** 16 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 271.433; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 271.433
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.525974
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 36.963
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/logs/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 36.963
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/__init__.py` -> **Severity: 1.409** (Bridge: 0.0455 * Flux: 31.0026%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py` -> **Severity: 0.909** (Bridge: 0.0091 * Flux: 99.9618%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` -> **Severity: 38.795** (Embedded: 0.5568 * Error Risk: 69.673%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/__init__.py` -> **Severity: 37.298** (Embedded: 0.7273 * Error Risk: 51.2854%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/version/__init__.py` -> **Severity: 26.674** (Embedded: 0.526 * Error Risk: 50.7142%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py` -> **Severity: 6.172** (Embedded: 0.0909 * Error Risk: 67.8909%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/trace_exporter/__init__.py` -> **Severity: 5.742** (Embedded: 0.0909 * Error Risk: 63.164%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` -> **Severity: 9384.9** (Blast Radius: 125.132 * Doc Risk: 75.0%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/metric_exporter/__init__.py` -> **Severity: 4013.816** (Blast Radius: 47.436 * Doc Risk: 84.6154%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/_log_exporter/__init__.py` -> **Severity: 3952.998** (Blast Radius: 47.436 * Doc Risk: 83.3333%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/trace_exporter/__init__.py` -> **Severity: 3734.832** (Blast Radius: 44.818 * Doc Risk: 83.3333%)
- `opentelemetry_exporter_otlp_proto_grpc-1.40.0/tests/logs/test_otlp_logs_exporter.py` -> **Severity: 3696.3** (Blast Radius: 36.963 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 481 call pairs -- scoped 20.2%, unique 0.0%, ambiguous 0.2%, external 79.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 481 | 20.2% | 0.0% | 0.2% | 79.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 8 source files by call graph, 0 headers by include count, 4 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `opentelemetry_exporter_otlp_proto_grpc-1.40.0/src/opentelemetry/exporter/otlp/proto/grpc/exporter.py` | 4 (+2 possible) | 4 | 6 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| google | 3 | 4 | 0 |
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
