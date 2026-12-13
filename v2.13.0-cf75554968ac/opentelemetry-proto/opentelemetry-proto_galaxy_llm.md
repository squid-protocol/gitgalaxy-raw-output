# ARCHITECTURAL_BRIEF: opentelemetry-proto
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
- **Scope:** 30 analyzed artifact(s), 1446 LOC.
- **Load-bearing artifact:** `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1/common_pb2.pyi` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1/logs_pb2.pyi` -- pulls in 11 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` at magnitude 189.38 (structural weight, not risk).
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
| Total Artifacts | 47 |
| Analyzed Artifacts (Scanned) | 30 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 17 |
| Total LOC | 1446 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 63.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3472 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.7559 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3333 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 30 | 1446 | 100.0% |

## 4.1 SOURCE ENCODINGS
All 30 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 57%, Generic / Templated Code Files 30%, Parameter Forwarders Files 13%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 30 | 100.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 17*

**Composition by Extension & Reason:**
- `.py`: 5x Excluded (Saturation: Line 18 exceeds 500 chars), 4x Excluded (Saturation: Line 19 exceeds 500 chars), 1x Excluded (Saturation: Line 17 exceeds 500 chars)
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.pyi`: 1x Excluded (Machine-Generated Source Code Signature: 1178 LOC)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 10.6 | 2.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 54.7 | 25.9 | 24.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.6 | 20.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.4 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 76.0 | 12.4 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 99.4 | 25.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 30.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 0 | 0 | 0 | - |
| cleanup | 0 | 0 | 0 | - |
| guards | 22 | 6 | 3 | `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi` |
| danger | 5 | 5 | 1 | `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2_grpc.py` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 201 | 14 | 20 | `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 3 | 1 | 0 | `opentelemetry_proto-1.40.0/tests/test_proto.py` |
| docs | 239 | 13 | 19 | `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` |
| debt | 13 | 4 | 1 | `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` |
| mutation | 290 | 14 | 33 | `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` |
| dead_code | 12 | 8 | 2 | `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2_grpc.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/__init__.py` (Hits: 0)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/__init__.py` (Hits: 0)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2.pyi` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **common_pb2.pyi** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1/common_pb2.pyi`) — 4 inbound connections
2. **resource_pb2.pyi** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/resource/v1/resource_pb2.pyi`) — 3 inbound connections
3. **__init__.py** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/__init__.py`) — 1 inbound connections
4. **__init__.py** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/trace/v1/__init__.py`) — 1 inbound connections
5. **logs_pb2.pyi** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1/logs_pb2.pyi`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **logs_pb2.pyi** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1/logs_pb2.pyi`) — 11 outbound dependencies
2. **trace_pb2.pyi** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi`) — 11 outbound dependencies
3. **profiles_pb2.pyi** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi`) — 10 outbound dependencies
4. **logs_service_pb2.pyi** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2.pyi`) — 9 outbound dependencies
5. **metrics_service_pb2.pyi** (`opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/metrics_service_pb2.pyi`) — 9 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi`) -> Impact: **5.2** | LOC: 20
- `Export` **(Many-Argument Workhorses)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2_grpc.py`) -> Impact: **4.6** | LOC: 25
- `Export` **(Many-Argument Workhorses)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/metrics_service_pb2_grpc.py`) -> Impact: **4.6** | LOC: 25
- `Export` **(Many-Argument Workhorses)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/profiles/v1development/profiles_service_pb2_grpc.py`) -> Impact: **4.6** | LOC: 25
- `Export` **(Many-Argument Workhorses)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/trace/v1/trace_service_pb2_grpc.py`) -> Impact: **4.6** | LOC: 25
- `__init__` **(Many-Argument Workhorses)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1/logs_pb2.pyi`) -> Impact: **4.4** | LOC: 15
- `__init__` **(Many-Argument Workhorses)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi`) -> Impact: **4.4** | LOC: 15
- `__init__` **(Many-Argument Workhorses)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1/common_pb2.pyi`) -> Impact: **3.5** | LOC: 11
- `__init__` **(Generic / Templated Code)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi`) -> Impact: **3.5** | LOC: 11
- `__init__` **(Generic / Templated Code)** (@ `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi`) -> Impact: **3.3** | LOC: 10

*Function archetypes referenced above:*
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development` | 1 | 189.38 | 3.66% | 90.16% |
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1` | 2 | 112.62 | 1.9% | 46.21% |
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1` | 2 | 85.78 | 1.85% | 48.8% |
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1` | 3 | 72.98 | 5.05% | 29.8% |
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/trace/v1` | 3 | 72.98 | 5.05% | 29.8% |
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1` | 1 | 68.36 | 4.1% | 9.74% |
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/profiles/v1development` | 2 | 68.16 | 7.47% | 27.53% |
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1` | 2 | 62.46 | 7.57% | 44.7% |
| `opentelemetry_proto-1.40.0/src/opentelemetry/proto/resource/v1` | 2 | 24.56 | 1.76% | 0.0% |
| `opentelemetry_proto-1.40.0/tests` | 2 | 15.64 | 1.28% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1/common_pb2.pyi` -> **97.5944%** Exposure
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi` -> **92.4142%** Exposure
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` -> **90.1639%** Exposure
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2_grpc.py` -> **55.0503%** Exposure
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/metrics_service_pb2_grpc.py` -> **55.0503%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2_grpc.py` -> **99.4334%** Exposure
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/metrics_service_pb2_grpc.py` -> **99.4334%** Exposure
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/profiles/v1development/profiles_service_pb2_grpc.py` -> **99.4334%** Exposure
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/trace/v1/trace_service_pb2_grpc.py` -> **99.4334%** Exposure
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2.pyi` -> **45.5672%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` -> **0** Orphaned Functions | **4** Duplicates
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi` -> **0** Orphaned Functions | **3** Duplicates
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2_grpc.py` -> **2** Orphaned Functions | **0** Duplicates
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/metrics_service_pb2_grpc.py` -> **2** Orphaned Functions | **0** Duplicates
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/profiles/v1development/profiles_service_pb2_grpc.py` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `103` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.7)
- **Top Global Matches:** file_cluster_0: 5.7, file_cluster_13: 7.828, file_cluster_15: 9.495
- **Magnitude:** 189.38 | **LOC:** 780 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 44.235; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (90.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.7%), Guard Balance (formerly Safety Score) (50.0%)
- **Documentation Coverage:** 50.9804% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.4)
  * `__init__` **(Generic / Templated Code)** (Impact: 3.5)
  * `__init__` **(Generic / Templated Code)** (Impact: 3.1)
  * `__init__` **(Generic / Templated Code)** (Impact: 3.1)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 70`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.235
  * `Betweenness (structural):` 0.002463 | `Closeness (structural):` 0.034483
  * `Imports (Out-Degree: 2):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.message, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.resource.v1.resource_pb2, sys...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.54)
- **Top Global Matches:** file_cluster_0: 5.54, file_cluster_13: 7.213, file_cluster_15: 8.933
- **Magnitude:** 102.1 | **LOC:** 587 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 44.235; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (92.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 55.102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `__init__` **(Generic / Templated Code)** (Impact: 3.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.8)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.6)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 70`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.235
  * `Betweenness (structural):` 0.002463 | `Closeness (structural):` 0.034483
  * `Imports (Out-Degree: 2):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.internal.enum_type_wrapper, google.protobuf.message, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.resource.v1.resource_pb2...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1/common_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.626)
- **Top Global Matches:** file_cluster_0: 5.626, file_cluster_13: 7.891, file_cluster_15: 9.564
- **Magnitude:** 75.26 | **LOC:** 250 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 148.573; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.6%), Connectivity (formerly Api Exposure) (76.0%), Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.8)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 148.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.168966
  * `Imports (Out-Degree: 0):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.message, sys, typing, typing_extensions
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1/logs_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.573)
- **Top Global Matches:** file_cluster_0: 5.573, file_cluster_13: 6.897, file_cluster_2: 8.55
- **Magnitude:** 68.36 | **LOC:** 368 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 44.235; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (48.9%), Mutation Surface (formerly State Flux) (44.7%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.4)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.6)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.6)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.0)
  * `ClearField` **(Generic / Templated Code)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 30`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.235
  * `Betweenness (structural):` 0.002463 | `Closeness (structural):` 0.034483
  * `Imports (Out-Degree: 2):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.internal.enum_type_wrapper, google.protobuf.message, opentelemetry.proto.common.v1.common_pb2, opentelemetry.proto.resource.v1.resource_pb2...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/profiles/v1development/profiles_service_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.673)
- **Top Global Matches:** file_cluster_0: 5.673, file_cluster_13: 7.789, file_cluster_15: 9.194
- **Magnitude:** 35.28 | **LOC:** 124 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 23.911; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (40.9%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 68.4211% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Generic / Templated Code)** (Impact: 2.3)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.0)
  * `HasField` **(Generic / Templated Code)** (Impact: 1.8)
  * `ClearField` **(Generic / Templated Code)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.message, opentelemetry.proto.profiles.v1development.profiles_pb2, sys, typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2_grpc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.383)
- **Top Global Matches:** file_cluster_15: 5.383, file_cluster_2: 6.708, file_cluster_11: 7.053
- **Magnitude:** 32.88 | **LOC:** 111 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 23.911; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Debt Markers (formerly Tech Debt) (55.1%), Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Export` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* """Constructor. Args: channel: A grpc.Channel. """
  * `add_LogsServiceServicer_to_server` **(Parameter Forwarders)** (Impact: 2.3)
  * `Export` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* """Missing associated documentation comment in .proto file."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` grpc, grpc._utilities, opentelemetry.proto.collector.logs.v1, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/metrics_service_pb2_grpc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.286)
- **Top Global Matches:** file_cluster_15: 5.286, file_cluster_2: 6.71, file_cluster_13: 6.99
- **Magnitude:** 32.88 | **LOC:** 111 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 23.911; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Debt Markers (formerly Tech Debt) (55.1%), Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Export` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* """Constructor. Args: channel: A grpc.Channel. """
  * `add_MetricsServiceServicer_to_server` **(Parameter Forwarders)** (Impact: 2.3)
  * `Export` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* """Missing associated documentation comment in .proto file."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` grpc, grpc._utilities, opentelemetry.proto.collector.metrics.v1, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/profiles/v1development/profiles_service_pb2_grpc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.383)
- **Top Global Matches:** file_cluster_15: 5.383, file_cluster_2: 6.708, file_cluster_11: 7.053
- **Magnitude:** 32.88 | **LOC:** 108 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 23.911; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Debt Markers (formerly Tech Debt) (55.1%), Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Export` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* """Constructor. Args: channel: A grpc.Channel. """
  * `add_ProfilesServiceServicer_to_server` **(Parameter Forwarders)** (Impact: 2.3)
  * `Export` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* """Missing associated documentation comment in .proto file."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` grpc, grpc._utilities, opentelemetry.proto.collector.profiles.v1development, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/trace/v1/trace_service_pb2_grpc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.286)
- **Top Global Matches:** file_cluster_15: 5.286, file_cluster_2: 6.71, file_cluster_13: 6.99
- **Magnitude:** 32.88 | **LOC:** 111 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 23.911; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Debt Markers (formerly Tech Debt) (55.1%), Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Export` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* """Constructor. Args: channel: A grpc.Channel. """
  * `add_TraceServiceServicer_to_server` **(Parameter Forwarders)** (Impact: 2.3)
  * `Export` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* """Missing associated documentation comment in .proto file."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` grpc, grpc._utilities, opentelemetry.proto.collector.trace.v1, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/logs/v1/logs_service_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.627)
- **Top Global Matches:** file_cluster_0: 5.627, file_cluster_13: 7.676, file_cluster_15: 8.949
- **Magnitude:** 29.58 | **LOC:** 118 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 23.911; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (45.6%), Debt Markers (formerly Tech Debt) (34.3%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.0)
  * `ClearField` **(Generic / Templated Code)** (Impact: 1.8)
  * `HasField` **(Generic / Templated Code)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.message, opentelemetry.proto.logs.v1.logs_pb2, sys, typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/metrics_service_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.705)
- **Top Global Matches:** file_cluster_0: 5.705, file_cluster_13: 7.748, file_cluster_15: 9.016
- **Magnitude:** 29.58 | **LOC:** 118 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 23.911; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (45.6%), Debt Markers (formerly Tech Debt) (34.3%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.0)
  * `ClearField` **(Generic / Templated Code)** (Impact: 1.8)
  * `HasField` **(Generic / Templated Code)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.message, opentelemetry.proto.metrics.v1.metrics_pb2, sys, typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/trace/v1/trace_service_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.627)
- **Top Global Matches:** file_cluster_0: 5.627, file_cluster_13: 7.676, file_cluster_15: 8.949
- **Magnitude:** 29.58 | **LOC:** 118 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 23.911; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (45.6%), Debt Markers (formerly Tech Debt) (34.3%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.0)
  * `ClearField` **(Generic / Templated Code)** (Impact: 1.8)
  * `HasField` **(Generic / Templated Code)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.message, opentelemetry.proto.trace.v1.trace_pb2, sys, typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/resource/v1/resource_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.723)
- **Top Global Matches:** file_cluster_0: 5.723, file_cluster_13: 7.445, file_cluster_2: 9.378
- **Magnitude:** 14.04 | **LOC:** 71 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 80.311; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (53.5%), Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Generic / Templated Code)** (Impact: 2.6)
  * `ClearField` **(Generic / Templated Code)** (Impact: 1.8)
  * `attributes` **(Annotated & Test Methods)** (Impact: 1.5)
    * *Intent:* """Set of attributes that describe the resource. Attribute keys MUST be unique (it is not allowed to...
  * `entity_refs` **(Annotated & Test Methods)** (Impact: 1.5)
    * *Intent:* """Set of entities that participate in this Resource. Note: keys in the references MUST exist in att...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 80.311
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.137931
  * `Imports (Out-Degree: 1):` builtins, collections.abc, google.protobuf.descriptor, google.protobuf.internal.containers, google.protobuf.message, opentelemetry.proto.common.v1.common_pb2, sys, typing...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/version/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.095)
- **Top Global Matches:** file_cluster_2: 3.095, file_cluster_17: 5.609, file_cluster_13: 6.647
- **Magnitude:** 11.52 | **LOC:** 16 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/metrics/v1/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 44.235; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.235
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.034483
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/trace/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/collector/trace/v1/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 44.235; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.235
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.034483
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/metrics/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/metrics/v1/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_proto-1.40.0/src/opentelemetry/proto/resource/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.911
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

- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1/logs_pb2.pyi` -> **Severity: 0.11** (Bridge: 0.0025 * Flux: 44.6652%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi` -> **Severity: 0.089** (Bridge: 0.0025 * Flux: 36.2006%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` -> **Severity: 0.08** (Bridge: 0.0025 * Flux: 32.6655%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1/common_pb2.pyi` -> **Severity: 8.57** (Embedded: 0.169 * Error Risk: 50.7189%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/resource/v1/resource_pb2.pyi` -> **Severity: 6.897** (Embedded: 0.1379 * Error Risk: 50.0%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1/logs_pb2.pyi` -> **Severity: 1.758** (Embedded: 0.0345 * Error Risk: 50.9851%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/profiles/v1development/profiles_pb2.pyi` -> **Severity: 1.724** (Embedded: 0.0345 * Error Risk: 50.0%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi` -> **Severity: 1.704** (Embedded: 0.0345 * Error Risk: 49.4231%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/common/v1/common_pb2.pyi` -> **Severity: 10400.11** (Blast Radius: 148.573 * Doc Risk: 70.0%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/resource/v1/resource_pb2.pyi` -> **Severity: 4015.55** (Blast Radius: 80.311 * Doc Risk: 50.0%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/logs/v1/logs_pb2.pyi` -> **Severity: 2488.219** (Blast Radius: 44.235 * Doc Risk: 56.25%)
- `opentelemetry_proto-1.40.0/src/opentelemetry/proto/trace/v1/trace_pb2.pyi` -> **Severity: 2437.437** (Blast Radius: 44.235 * Doc Risk: 55.102%)
- `opentelemetry_proto-1.40.0/tests/test_proto.py` -> **Severity: 2391.1** (Blast Radius: 23.911 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 44 call pairs -- scoped 0.0%, unique 0.0%, ambiguous 0.0%, external 100.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 44 | 0.0% | 0.0% | 0.0% | 100.0% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| google | 9 | 29 | 0 |
| typing_extensions | 9 | 9 | 0 |
| grpc | 4 | 8 | 0 |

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
