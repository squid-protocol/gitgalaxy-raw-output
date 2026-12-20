# ARCHITECTURAL_BRIEF: opentelemetry-exporter-otlp-proto-http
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
- **Scope:** 12 analyzed artifact(s), 2193 LOC.
- **Load-bearing artifact:** `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/__init__.py` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` -- pulls in 27 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` at magnitude 205.56 (structural weight, not risk).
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
| Total Artifacts | 18 |
| Analyzed Artifacts (Scanned) | 12 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 2193 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 66.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1016 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1667 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2727 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 12 | 2193 | 100.0% |

## 4.1 SOURCE ENCODINGS
All 12 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Encapsulated Accessors Files 33%, Data / Markup / Trivial 25%, Declarative / Non-Code 17%, Large Core Modules (3) 17%, Large Core Modules 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 12 | 100.0% |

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
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 83.9 | 22.8 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.5 | 47.8 | 50.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 20.8 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 16.5 | 6.9 | 8.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 58.7 | 21.5 | 13.2 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 39.8 | 8.4 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.8 | 81.8 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 33 | 6 | 7 | `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` |
| cleanup | 35 | 6 | 8 | `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` |
| guards | 77 | 8 | 22 | `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` |
| danger | 37 | 6 | 9 | `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/encoder/__init__.py` |
| concurrency | 15 | 6 | 3 | `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` |
| connectivity | 74 | 8 | 17 | `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` |
| io | 7 | 4 | 2 | `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 21 | 6 | 4 | `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` |
| serialization | 4 | 4 | 1 | `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` |
| regex | 0 | 0 | 0 | - |
| events | 18 | 3 | 6 | `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` |
| tests | 319 | 3 | 97 | `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` |
| docs | 7 | 7 | 1 | `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/__init__.py` |
| debt | 0 | 0 | 0 | - |
| mutation | 643 | 9 | 132 | `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/test_proto_log_exporter.py` |
| dead_code | 47 | 3 | 14 | `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5834**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.3333**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` (Hits: 2)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` (Hits: 2)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/__init__.py`) — 6 inbound connections
2. **__init__.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/version/__init__.py`) — 4 inbound connections
3. **__init__.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py`) — 3 inbound connections
4. **__init__.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py`) — 1 inbound connections
5. **__init__.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py`) — 27 outbound dependencies
2. **test_proto_log_exporter.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/tests/test_proto_log_exporter.py`) — 22 outbound dependencies
3. **test_otlp_metrics_exporter.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py`) — 21 outbound dependencies
4. **__init__.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py`) — 19 outbound dependencies
5. **__init__.py** (`opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py`) — 18 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py`) -> Impact: **48.6** | LOC: 72
- `__init__` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py`) -> Impact: **44.4** | LOC: 66
- `__init__` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py`) -> Impact: **44.4** | LOC: 65
- `export` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py`) -> Impact: **25.1** | LOC: 54
- `export` **(Many-Argument Workhorses)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py`) -> Impact: **20.0** | LOC: 53
- `export` **(Defensive Guards)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py`) -> Impact: **19.9** | LOC: 51
- `test_aggregation_temporality` **(I/O & Config Routines)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py`) -> Impact: **10.6** | LOC: 99
- `_export` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py`) -> Impact: **9.8** | LOC: 36
- `_export` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py`) -> Impact: **9.8** | LOC: 36
- `_export` **(Stateful Encapsulated Methods)** (@ `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py`) -> Impact: **9.8** | LOC: 36

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `opentelemetry_exporter_otlp_proto_http-1.40.0/tests` | 3 | 263.28 | 3.77% | 0.0% |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter` | 1 | 205.56 | 83.92% | 0.0% |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter` | 1 | 188.16 | 73.8% | 0.0% |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter` | 1 | 187.96 | 74.16% | 0.0% |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics` | 2 | 177.22 | 5.07% | 0.0% |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_common` | 1 | 23.68 | 20.4% | 0.0% |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http` | 1 | 20.2 | 0.0% | 0.0% |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/encoder` | 1 | 16.02 | 0.0% | 0.0% |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/version` | 1 | 11.52 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` -> **99.9999%** Exposure
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py` -> **99.9999%** Exposure
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` -> **99.9965%** Exposure
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py` -> **91.6827%** Exposure
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/__init__.py` -> **68.9974%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` -> **20** Orphaned Functions | **0** Duplicates
- `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/test_proto_log_exporter.py` -> **14** Orphaned Functions | **0** Duplicates
- `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/test_proto_span_exporter.py` -> **13** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `140` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.028)
- **Top Global Matches:** file_cluster_12: 7.028, file_cluster_5: 7.129, file_cluster_7: 9.264
- **Magnitude:** 205.56 | **LOC:** 321 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 61.741; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.9%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 48.6)
  * `export` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `_export` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `shutdown` **(Encapsulated Accessors)** (Impact: 4.3)
  * `_append_metrics_path` **(Encapsulated Accessors)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 42`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 61.741
  * `Betweenness (structural):` 0.009091 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` __future__, gzip, io, logging, opentelemetry.exporter.otlp.proto.common._internal, opentelemetry.exporter.otlp.proto.common._internal.metrics_encoder, opentelemetry.exporter.otlp.proto.common.metrics_encoder, opentelemetry.exporter.otlp.proto.http...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.742)
- **Top Global Matches:** file_cluster_16: 6.742, file_cluster_15: 8.242, file_cluster_0: 8.502
- **Magnitude:** 188.16 | **LOC:** 262 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 61.741; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.8%), Guard Balance (formerly Safety Score) (65.8%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 44.4)
  * `export` **(Many-Argument Workhorses)** (Impact: 20.0)
  * `_export` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `shutdown` **(Encapsulated Accessors)** (Impact: 3.2)
  * `_append_logs_path` **(Encapsulated Accessors)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 42`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 61.741
  * `Betweenness (structural):` 0.009091 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` gzip, io, logging, opentelemetry.exporter.otlp.proto.common._log_encoder, opentelemetry.exporter.otlp.proto.http, opentelemetry.exporter.otlp.proto.http._common, opentelemetry.sdk._logs, opentelemetry.sdk._logs.export...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.94)
- **Top Global Matches:** file_cluster_16: 6.94, file_cluster_15: 8.247, file_cluster_0: 8.389
- **Magnitude:** 187.96 | **LOC:** 255 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 61.741; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.2%), Guard Balance (formerly Safety Score) (66.1%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 44.4)
  * `export` **(Defensive Guards)** (Impact: 19.9)
  * `_export` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `shutdown` **(Encapsulated Accessors)** (Impact: 3.2)
  * `_append_trace_path` **(Encapsulated Accessors)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 42`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 61.741
  * `Betweenness (structural):` 0.009091 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` gzip, io, logging, opentelemetry.exporter.otlp.proto.common.trace_encoder, opentelemetry.exporter.otlp.proto.http, opentelemetry.exporter.otlp.proto.http._common, opentelemetry.sdk.environment_variables, opentelemetry.sdk.trace...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.93)
- **Top Global Matches:** file_cluster_13: 6.93, file_cluster_15: 7.502, file_cluster_11: 7.584
- **Magnitude:** 166.7 | **LOC:** 638 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 48.11; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.5%), Concurrency Surface (formerly Concurrency) (26.4%), Complexity Load (formerly Cognitive Load) (10.1%)
- **Documentation Coverage:** 95.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_aggregation_temporality` **(I/O & Config Routines)** (Impact: 10.6)
  * `test_exponential_explicit_bucket_histogram` **(Type Conversions)** (Impact: 3.7)
  * `test_exporter_metrics_env_take_priority` **(Annotated & Test Methods)** (Impact: 3.6)
  * `test_shutdown_interrupts_retry_backoff` **(Annotated & Test Methods)** (Impact: 3.2)
  * `test_retry_timeout` **(Annotated & Test Methods)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 59`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 129`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 48.11
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` logging, opentelemetry.exporter.otlp.proto.common.metrics_encoder, opentelemetry.exporter.otlp.proto.http, opentelemetry.exporter.otlp.proto.http.metric_exporter, opentelemetry.exporter.otlp.proto.http.version, opentelemetry.sdk.environment_variables, opentelemetry.sdk.metrics, opentelemetry.sdk.metrics.export...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/test_proto_log_exporter.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.539)
- **Top Global Matches:** file_cluster_13: 6.539, file_cluster_11: 6.962, file_cluster_15: 7.453
- **Magnitude:** 150.2 | **LOC:** 565 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 48.11; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.6%), Concurrency Surface (formerly Concurrency) (28.2%), Complexity Load (formerly Cognitive Load) (11.3%)
- **Documentation Coverage:** 94.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exported_log_without_span_id` **(I/O & Config Routines)** (Impact: 6.0)
  * `test_exported_log_without_trace_id` **(I/O & Config Routines)** (Impact: 5.9)
  * `test_exporter_logs_env_take_priority` **(Annotated & Test Methods)** (Impact: 3.6)
  * `test_shutdown_interrupts_retry_backoff` **(Annotated & Test Methods)** (Impact: 3.2)
  * `test_retry_timeout` **(Annotated & Test Methods)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 57`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 94`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 48.11
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` google.protobuf.json_format, logging, opentelemetry._logs, opentelemetry.exporter.otlp.proto.http, opentelemetry.exporter.otlp.proto.http._log_exporter, opentelemetry.exporter.otlp.proto.http.version, opentelemetry.proto.collector.logs.v1.logs_service_pb2, opentelemetry.sdk._logs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/test_proto_span_exporter.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.088)
- **Top Global Matches:** file_cluster_13: 6.088, file_cluster_11: 7.049, file_cluster_15: 7.542
- **Magnitude:** 102.56 | **LOC:** 383 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 48.11; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.9%), Concurrency Surface (formerly Concurrency) (40.4%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exporter_traces_env_take_priority` **(Annotated & Test Methods)** (Impact: 3.6)
  * `test_shutdown_interrupts_retry_backoff` **(Annotated & Test Methods)** (Impact: 3.1)
  * `test_retry_timeout` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_exporter_constructor_take_priority` **(Annotated & Test Methods)** (Impact: 2.7)
  * `test_constructor_default` **(I/O & Config Routines)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 39`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 89`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 48.11
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` logging, opentelemetry.exporter.otlp.proto.http, opentelemetry.exporter.otlp.proto.http.trace_exporter, opentelemetry.exporter.otlp.proto.http.version, opentelemetry.sdk.environment_variables, opentelemetry.sdk.trace, opentelemetry.sdk.trace.export, opentelemetry.test.mock_test_classes...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.574)
- **Top Global Matches:** file_cluster_16: 6.574, file_cluster_0: 7.719, file_cluster_2: 8.301
- **Magnitude:** 23.68 | **LOC:** 70 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 126.829; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_load_session_from_envvar` **(Stateful Encapsulated Methods)** (Impact: 8.7)
  * `_is_retryable` **(Encapsulated Accessors)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 126.829
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.363636
  * `Imports (Out-Degree: 0):` opentelemetry.sdk.environment_variables, opentelemetry.util._importlib_metadata, os, requests, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.153)
- **Top Global Matches:** file_cluster_2: 4.153, file_cluster_17: 5.158, file_cluster_13: 5.57
- **Magnitude:** 20.2 | **LOC:** 87 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 167.723; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 167.723
  * `Betweenness (structural):` 0.027273 | `Closeness (structural):` 0.545455
  * `Imports (Out-Degree: 1):` .version, enum
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/encoder/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 3.963)
- **Top Global Matches:** file_cluster_14: 3.963, file_cluster_7: 9.346, file_cluster_5: 13.322
- **Magnitude:** 16.02 | **LOC:** 67 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 48.11; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (86.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`
* *Architecture:* Imports & Includes `import: 19`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 48.11
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` collections, logging, opentelemetry.proto.collector.trace.v1.trace_service_pb2, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.resource.v1.resource_pb2, opentelemetry.proto.trace.v1.trace_pb2, opentelemetry.sdk.trace, opentelemetry.sdk.util.instrumentation...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/version/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.095)
- **Top Global Matches:** file_cluster_2: 3.095, file_cluster_17: 5.609, file_cluster_13: 6.647
- **Magnitude:** 11.52 | **LOC:** 16 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 231.566; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 231.566
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.445455
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 48.11
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 48.11
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` (PYTHON) | Magnitude: 205.56 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 224), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 49), State Mutation (state_mutation: 42)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/__init__.py` -> **Severity: 1.882** (Bridge: 0.0273 * Flux: 68.9974%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` -> **Severity: 0.909** (Bridge: 0.0091 * Flux: 99.9999%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` -> **Severity: 0.909** (Bridge: 0.0091 * Flux: 99.9965%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py` -> **Severity: 0.909** (Bridge: 0.0091 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/__init__.py` -> **Severity: 28.752** (Embedded: 0.5455 * Error Risk: 52.7116%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/version/__init__.py` -> **Severity: 22.591** (Embedded: 0.4455 * Error Risk: 50.7142%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py` -> **Severity: 18.182** (Embedded: 0.3636 * Error Risk: 50.0%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` -> **Severity: 6.081** (Embedded: 0.0909 * Error Risk: 66.8931%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py` -> **Severity: 6.009** (Embedded: 0.0909 * Error Risk: 66.1013%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py` -> **Severity: 12682.9** (Blast Radius: 126.829 * Doc Risk: 100.0%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` -> **Severity: 5350.889** (Blast Radius: 61.741 * Doc Risk: 86.6667%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` -> **Severity: 5051.537** (Blast Radius: 61.741 * Doc Risk: 81.8182%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py` -> **Severity: 5051.537** (Blast Radius: 61.741 * Doc Risk: 81.8182%)
- `opentelemetry_exporter_otlp_proto_http-1.40.0/tests/metrics/test_otlp_metrics_exporter.py` -> **Severity: 4587.231** (Blast Radius: 48.11 * Doc Risk: 95.3488%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 417 call pairs -- scoped 22.1%, unique 0.0%, ambiguous 0.0%, external 77.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 417 | 22.1% | 0.0% | 0.0% | 77.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 7 source files by call graph, 0 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_common/__init__.py` | 3 | 6 | 45 |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/_log_exporter/__init__.py` | 1 | 13 | 15 |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/metric_exporter/__init__.py` | 1 | 19 | 19 |
| `opentelemetry_exporter_otlp_proto_http-1.40.0/src/opentelemetry/exporter/otlp/proto/http/trace_exporter/__init__.py` | 1 | 13 | 13 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| requests | 7 | 16 | 0 |
| google | 1 | 1 | 0 |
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
