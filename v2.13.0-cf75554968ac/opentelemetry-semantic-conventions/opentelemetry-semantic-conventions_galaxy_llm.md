# ARCHITECTURAL_BRIEF: opentelemetry-semantic-conventions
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
- **Scope:** 123 analyzed artifact(s), 6374 LOC.
- **Load-bearing artifact:** none identifiable. No file in this repository is imported by another that GitGalaxy could resolve, so there is no dependency hierarchy to report. That is itself a finding: either this is a collection of independent scripts/documents rather than a coupled system, or the import style is one the engine does not resolve for these languages.
- **Top orchestrator:** `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/container_attributes.py` -- pulls in 3 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/trace/__init__.py` at magnitude 536.52 (structural weight, not risk).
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
| Total Artifacts | 132 |
| Analyzed Artifacts (Scanned) | 123 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 6374 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 93.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | n/a (not computed) | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 123 | 6374 | 100.0% |

## 4.1 SOURCE ENCODINGS
All 123 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 46%, Data / Markup / Trivial 37%, Parameter Forwarders Files 15%, Generic / Templated Code Files 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 123 | 100.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.py`: 1x Excluded (Saturation: Line 56 exceeds 500 chars), 1x Excluded (Saturation: Line 53 exceeds 500 chars), 1x Excluded (Saturation: Line 57 exceeds 500 chars)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 2.6 | 0.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 78.5 | 27.8 | 45.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 17.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 12.4 | 3.5 | 3.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 5.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 0 | 0 | 0 | - |
| cleanup | 0 | 0 | 0 | - |
| guards | 1346 | 114 | 24 | `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/k8s_metrics.py` |
| danger | 10 | 10 | 0 | `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/container_metrics.py` |
| concurrency | 14 | 7 | 0 | `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/container_metrics.py` |
| connectivity | 570 | 75 | 11 | `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/k8s_metrics.py` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 3 | 1 | 0 | `opentelemetry_semantic_conventions-0.61b0/tests/test_semconv.py` |
| docs | 3105 | 118 | 58 | `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/trace/__init__.py` |
| debt | 6 | 4 | 0 | `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/vcs_attributes.py` |
| mutation | 5456 | 119 | 96 | `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/trace/__init__.py` |
| dead_code | 395 | 22 | 10 | `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/k8s_metrics.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **5.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/__init__.py` (Hits: 0)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/app_attributes.py` (Hits: 0)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/artifact_attributes.py` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
No file in this repository is imported by another file that GitGalaxy could resolve, so there is no blast-radius ranking to report. That is itself a finding: either the codebase genuinely has no internal dependency structure (a collection of scripts, documents or configuration rather than a coupled system), or its import style is one the engine does not resolve for this language. Do not infer that any file is load-bearing from this section.


### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **container_attributes.py** (`opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/container_attributes.py`) — 3 outbound dependencies
2. **db_attributes.py** (`opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/db_attributes.py`) — 3 outbound dependencies
3. **error_attributes.py** (`opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/error_attributes.py`) — 3 outbound dependencies
4. **feature_flag_attributes.py** (`opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/feature_flag_attributes.py`) — 3 outbound dependencies
5. **http_attributes.py** (`opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/http_attributes.py`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `test_semantic_conventions` **(Parameter Forwarders)** (@ `opentelemetry_semantic_conventions-0.61b0/tests/test_semconv.py`) -> Impact: **3.0** | LOC: 3
- `create_container_cpu_usage` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/container_metrics.py`) -> Impact: **2.2** | LOC: 10
- `create_container_uptime` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/container_metrics.py`) -> Impact: **2.2** | LOC: 10
- `create_cpu_frequency` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/cpu_metrics.py`) -> Impact: **2.2** | LOC: 10
- `create_cpu_utilization` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/cpu_metrics.py`) -> Impact: **2.2** | LOC: 10
- `create_hw_battery_charge` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/hw_metrics.py`) -> Impact: **2.2** | LOC: 10
- `create_hw_battery_charge_limit` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/hw_metrics.py`) -> Impact: **2.2** | LOC: 10
- `create_hw_battery_time_left` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/hw_metrics.py`) -> Impact: **2.2** | LOC: 10
- `create_hw_cpu_speed` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/hw_metrics.py`) -> Impact: **2.2** | LOC: 10
- `create_hw_cpu_speed_limit` **(Generic / Templated Code)** (@ `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/hw_metrics.py`) -> Impact: **2.2** | LOC: 10

*Function archetypes referenced above:*
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Parameter Forwarders**: thin, many-argument glue that forwards to other code

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes` | 79 | 2004.04 | 0.0% | 0.8% |
| `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics` | 21 | 1205.98 | 0.0% | 95.84% |
| `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/trace` | 1 | 536.52 | 0.0% | 8.9% |
| `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/attributes` | 13 | 215.26 | 0.0% | 0.0% |
| `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/resource` | 1 | 200.08 | 0.0% | 0.0% |
| `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/metrics` | 3 | 65.5 | 0.0% | 0.0% |
| `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv` | 2 | 43.9 | 0.0% | 0.0% |
| `opentelemetry_semantic_conventions-0.61b0/tests` | 2 | 15.64 | 1.28% | 0.0% |
| `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/version` | 1 | 11.52 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/http_metrics.py` -> **99.9989%** Exposure
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/rpc_metrics.py` -> **99.9989%** Exposure
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/faas_metrics.py` -> **99.9988%** Exposure
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/nfs_metrics.py` -> **99.9984%** Exposure
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/messaging_metrics.py` -> **99.9967%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/cloud_attributes.py` -> **100.0%** Exposure
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/db_attributes.py` -> **100.0%** Exposure
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/mcp_attributes.py` -> **100.0%** Exposure
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/network_attributes.py` -> **100.0%** Exposure
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/system_attributes.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/k8s_metrics.py` -> **133** Orphaned Functions | **0** Duplicates
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/hw_metrics.py` -> **42** Orphaned Functions | **0** Duplicates
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/system_metrics.py` -> **38** Orphaned Functions | **0** Duplicates
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/otel_metrics.py` -> **23** Orphaned Functions | **0** Duplicates
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/db_metrics.py` -> **22** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `208` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/trace/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.18)
- **Top Global Matches:** file_cluster_2: 3.18, file_cluster_13: 5.03, file_cluster_17: 5.128
- **Magnitude:** 536.52 | **LOC:** 2208 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 1`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 478`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 472`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/k8s_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.164)
- **Top Global Matches:** file_cluster_15: 6.164, file_cluster_11: 7.553, file_cluster_0: 7.605
- **Magnitude:** 403.26 | **LOC:** 2690 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.8%)
- **Documentation Coverage:** 27.8195% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_k8s_container_cpu_limit_utilization` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_k8s_container_cpu_request_utilization` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_k8s_hpa_metric_target_cpu_average_utilization` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_k8s_hpa_metric_target_cpu_average_value` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_k8s_hpa_metric_target_cpu_value` **(Generic / Templated Code)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 270`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 133`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 133`
* *Architecture:* Public / Exported Surface `api: 133`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 266`, Immutability (const/readonly/final) `immutability_locks: 134`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/resource/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.649)
- **Top Global Matches:** file_cluster_2: 3.649, file_cluster_13: 5.088, file_cluster_17: 5.514
- **Magnitude:** 200.08 | **LOC:** 887 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (6.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 174`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 174`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/db_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.462)
- **Top Global Matches:** file_cluster_2: 5.462, file_cluster_17: 5.691, file_cluster_13: 6.137
- **Magnitude:** 159.32 | **LOC:** 595 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (6.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 132`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 180`, Immutability (const/readonly/final) `immutability_locks: 49`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/hw_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.21)
- **Top Global Matches:** file_cluster_0: 6.21, file_cluster_15: 8.031, file_cluster_11: 9.006
- **Magnitude:** 135.98 | **LOC:** 831 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.4%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_hw_battery_charge` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_hw_battery_charge_limit` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_hw_battery_time_left` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_hw_cpu_speed` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_hw_cpu_speed_limit` **(Generic / Templated Code)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 84`, Immutability (const/readonly/final) `immutability_locks: 43`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/system_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.816)
- **Top Global Matches:** file_cluster_15: 6.816, file_cluster_0: 7.057, file_cluster_11: 8.063
- **Magnitude:** 115.9 | **LOC:** 727 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%)
- **Documentation Coverage:** 15.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_system_cpu_frequency` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_system_cpu_utilization` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_system_filesystem_utilization` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_system_memory_utilization` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_system_paging_utilization` **(Generic / Templated Code)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 76`, Immutability (const/readonly/final) `immutability_locks: 39`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/system_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.637)
- **Top Global Matches:** file_cluster_13: 5.637, file_cluster_2: 5.642, file_cluster_17: 5.712
- **Magnitude:** 79.94 | **LOC:** 252 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 67`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/k8s_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.097)
- **Top Global Matches:** file_cluster_17: 6.097, file_cluster_2: 6.343, file_cluster_15: 7.385
- **Magnitude:** 76.88 | **LOC:** 753 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.0%), Mutation Surface (formerly State Flux) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 125`, Immutability (const/readonly/final) `immutability_locks: 78`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/otel_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.312)
- **Top Global Matches:** file_cluster_15: 5.312, file_cluster_11: 6.834, file_cluster_2: 6.912
- **Magnitude:** 69.18 | **LOC:** 460 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.4%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 34.7826% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_otel_sdk_exporter_metric_data_point_exported` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_otel_sdk_exporter_metric_data_point_inflight` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_otel_sdk_exporter_span_exported_count` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_otel_sdk_exporter_span_inflight_count` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_otel_sdk_metric_reader_collection_duration` **(Parameter Forwarders)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 46`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/network_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.572)
- **Top Global Matches:** file_cluster_2: 5.572, file_cluster_17: 5.596, file_cluster_13: 6.054
- **Magnitude:** 68.56 | **LOC:** 221 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 46`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 63`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/rpc_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.778)
- **Top Global Matches:** file_cluster_2: 5.778, file_cluster_17: 5.84, file_cluster_13: 6.03
- **Magnitude:** 67.84 | **LOC:** 288 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (12.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 68`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/db_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.411)
- **Top Global Matches:** file_cluster_15: 5.411, file_cluster_11: 6.904, file_cluster_2: 7.054
- **Magnitude:** 65.44 | **LOC:** 384 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.5%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 18.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_db_client_connection_pending_requests` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_db_client_connections_pending_requests` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_db_client_cosmosdb_active_instance_count` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_db_client_cosmosdb_operation_request_charge` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_db_client_connection_count` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """The number of connections that are currently in state described by the `state` attribute"""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 44`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/hw_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.767)
- **Top Global Matches:** file_cluster_17: 5.767, file_cluster_2: 5.968, file_cluster_15: 7.055
- **Magnitude:** 63.52 | **LOC:** 255 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 66`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/cloud_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.492)
- **Top Global Matches:** file_cluster_2: 4.492, file_cluster_17: 4.894, file_cluster_15: 6.223
- **Magnitude:** 63.1 | **LOC:** 163 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (4.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 51`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/openshift_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.122)
- **Top Global Matches:** file_cluster_15: 5.122, file_cluster_2: 6.604, file_cluster_11: 6.699
- **Magnitude:** 62.44 | **LOC:** 530 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.7%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_openshift_clusterquota_cpu_limit_hard` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_openshift_clusterquota_cpu_limit_used` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_openshift_clusterquota_cpu_request_hard` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_openshift_clusterquota_cpu_request_used` **(Parameter Forwarders)** (Impact: 1.9)
  * `create_openshift_clusterquota_ephemeral_storage_limit_hard` **(Parameter Forwarders)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 40`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/gcp_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.406)
- **Top Global Matches:** file_cluster_17: 5.406, file_cluster_2: 5.46, file_cluster_15: 6.764
- **Magnitude:** 56.96 | **LOC:** 270 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Guard Balance (formerly Safety Score) (58.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 58`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/messaging_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.672)
- **Top Global Matches:** file_cluster_17: 5.672, file_cluster_2: 5.729, file_cluster_15: 7.029
- **Magnitude:** 51.44 | **LOC:** 373 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.5%), Connectivity (formerly Api Exposure) (6.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 75`, Immutability (const/readonly/final) `immutability_locks: 47`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/nfs_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.514)
- **Top Global Matches:** file_cluster_15: 5.514, file_cluster_11: 6.97, file_cluster_2: 7.171
- **Magnitude:** 47.16 | **LOC:** 306 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.9%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_nfs_client_net_count` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Reports the count of kernel NFS client TCP segments and UDP datagrams handled"""
  * `create_nfs_client_net_tcp_connection_accepted` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Reports the count of kernel NFS client TCP connections accepted"""
  * `create_nfs_client_operation_count` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Reports the count of kernel NFSv4+ client operations"""
  * `create_nfs_client_procedure_count` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Reports the count of kernel NFS client procedures"""
  * `create_nfs_client_rpc_authrefresh_count` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Reports the count of kernel NFS client RPC authentication refreshes"""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/cicd_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.761)
- **Top Global Matches:** file_cluster_17: 5.761, file_cluster_2: 6.007, file_cluster_15: 7.041
- **Magnitude:** 45.96 | **LOC:** 163 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 40`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/vcs_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.199)
- **Top Global Matches:** file_cluster_17: 6.199, file_cluster_2: 6.49, file_cluster_13: 6.84
- **Magnitude:** 45.12 | **LOC:** 232 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Guard Balance (formerly Safety Score) (58.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (32.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 42`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/otel_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.676)
- **Top Global Matches:** file_cluster_17: 5.676, file_cluster_2: 5.777, file_cluster_13: 6.229
- **Magnitude:** 43.96 | **LOC:** 160 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (6.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/metrics/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.522)
- **Top Global Matches:** file_cluster_2: 2.522, file_cluster_13: 4.65, file_cluster_17: 4.815
- **Magnitude:** 42.9 | **LOC:** 217 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (2.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 26`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/mcp_attributes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.697)
- **Top Global Matches:** file_cluster_2: 4.697, file_cluster_17: 4.982, file_cluster_15: 6.29
- **Magnitude:** 41.68 | **LOC:** 93 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` enum, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/process_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.273)
- **Top Global Matches:** file_cluster_0: 7.273, file_cluster_15: 7.538, file_cluster_12: 8.136
- **Magnitude:** 40.64 | **LOC:** 270 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.6%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 15.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_process_cpu_utilization` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_process_uptime` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_process_context_switches` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Number of times the process has been context switched"""
  * `create_process_cpu_time` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Total CPU seconds broken down by different states"""
  * `create_process_disk_io` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Disk bytes transferred"""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/container_metrics.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.306)
- **Top Global Matches:** file_cluster_0: 7.306, file_cluster_15: 7.623, file_cluster_12: 8.153
- **Magnitude:** 40.56 | **LOC:** 296 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 8.13; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.6%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 15.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_container_cpu_usage` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_container_uptime` **(Generic / Templated Code)** (Impact: 2.2)
  * `create_container_cpu_time` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Total CPU time consumed"""
  * `create_container_disk_io` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Disk bytes for the container"""
  * `create_container_filesystem_available` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """Container filesystem available bytes"""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` opentelemetry.metrics, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/system_attributes.py` (PYTHON) | Magnitude: 79.94 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 67), Variable Declarations (core_var_decl: 67), Space Indentation (indent_spaces: 56), State Mutation (state_mutation: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/net_attributes.py` (PYTHON) | Magnitude: 25.68 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 23), Variable Declarations (core_var_decl: 23), Immutability (const/readonly/final) (immutability_locks: 16), PascalCase Names (design_pascal_case: 15)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/gcp_attributes.py` (PYTHON) | Magnitude: 56.96 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 58), Variable Declarations (core_var_decl: 58), Space Indentation (indent_spaces: 47), State Mutation (state_mutation: 32)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/messaging_attributes.py` (PYTHON) | Magnitude: 51.44 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 75), Variable Declarations (core_var_decl: 75), Space Indentation (indent_spaces: 49), Immutability (const/readonly/final) (immutability_locks: 47)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/telemetry_attributes.py` (PYTHON) | Magnitude: 28.48 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 17), Variable Declarations (core_var_decl: 17), Space Indentation (indent_spaces: 13), State Mutation (state_mutation: 12)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/attributes/telemetry_attributes.py` (PYTHON) | Magnitude: 28.36 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 15), Variable Declarations (core_var_decl: 15), State Mutation (state_mutation: 12), Space Indentation (indent_spaces: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/network_attributes.py` (PYTHON) | Magnitude: 68.56 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Documentation Blocks (doc: 63), Variable Declarations (core_var_decl: 63), Space Indentation (indent_spaces: 48), State Mutation (state_mutation: 46)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/attributes/rpc_attributes.py` (PYTHON) | Magnitude: 67.84 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Documentation Blocks (doc: 68), Variable Declarations (core_var_decl: 68), Space Indentation (indent_spaces: 52), State Mutation (state_mutation: 46)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/azure_metrics.py` -> **Severity: 813.0** (Blast Radius: 8.13 * Doc Risk: 100.0%)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/openshift_metrics.py` -> **Severity: 813.0** (Blast Radius: 8.13 * Doc Risk: 100.0%)
- `opentelemetry_semantic_conventions-0.61b0/tests/test_semconv.py` -> **Severity: 813.0** (Blast Radius: 8.13 * Doc Risk: 100.0%)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/vcs_metrics.py` -> **Severity: 569.1** (Blast Radius: 8.13 * Doc Risk: 70.0%)
- `opentelemetry_semantic_conventions-0.61b0/src/opentelemetry/semconv/_incubating/metrics/cpu_metrics.py` -> **Severity: 542.0** (Blast Radius: 8.13 * Doc Risk: 66.6667%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 415 call pairs -- scoped 0.0%, unique 0.0%, ambiguous 0.0%, external 100.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 415 | 0.0% | 0.0% | 0.0% | 100.0% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| typing_extensions | 19 | 19 | 0 |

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
