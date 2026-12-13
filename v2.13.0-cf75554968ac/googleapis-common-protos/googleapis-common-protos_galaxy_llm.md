# ARCHITECTURAL_BRIEF: googleapis-common-protos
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
- **Scope:** 136 analyzed artifact(s), 5378 LOC.
- **Load-bearing artifact:** `googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi` -- 3 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi` -- pulls in 5 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi` at magnitude 116.0 (structural weight, not risk).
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
| Total Artifacts | 208 |
| Analyzed Artifacts (Scanned) | 136 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 72 |
| Total LOC | 5378 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 65.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.08 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1667 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.1667 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 70 | 3774 | 51.5% |
| PROTO | 62 | 1604 | 45.6% |
| PLAINTEXT | 4 | 0 | 2.9% |

## 4.1 SOURCE ENCODINGS
All 136 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 54%, Parameter Forwarders Files 35%, Data / Markup / Trivial 7%, Many-Argument Workhorses Files 3%, Type Conversions Files 1%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 132 | 97.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 2.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 72*

**Composition by Extension & Reason:**
- `.py`: 21x Excluded (Saturation: Line 33 exceeds 500 chars), 13x Excluded (Machine-Generated Source Code Signature: 49 LOC), 12x Excluded (Saturation: Line 35 exceeds 500 chars)
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.in`: 1x Excluded (Machine-Generated Source Code Signature: 26 LOC)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.proto`: 1x Excluded (Machine-Generated Source Code Signature: 364 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 71.0 | 26.3 | 50.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.3 | 9.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.9 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 57.8 | 2.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 68.3 | 13.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 40.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6 | 1 | 0 | `googleapis_common_protos-1.74.0/tests/unit/test_packaging.py` |
| cleanup | 0 | 0 | 0 | - |
| guards | 2 | 1 | 0 | `googleapis_common_protos-1.74.0/google/longrunning/operations_pb2.py` |
| danger | 12 | 6 | 0 | `googleapis_common_protos-1.74.0/tests/unit/test_packaging.py` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 187 | 63 | 4 | `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi` |
| io | 6 | 1 | 0 | `googleapis_common_protos-1.74.0/tests/unit/test_packaging.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 4 | 1 | 0 | `googleapis_common_protos-1.74.0/tests/unit/test_packaging.py` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 4 | 3 | 0 | `googleapis_common_protos-1.74.0/google/api/http_pb2.pyi` |
| docs | 4 | 2 | 0 | `googleapis_common_protos-1.74.0/tests/unit/test_packaging.py` |
| debt | 21 | 6 | 0 | `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi` |
| mutation | 1479 | 124 | 23 | `googleapis_common_protos-1.74.0/google/api/client.proto` |
| dead_code | 24 | 24 | 1 | `googleapis_common_protos-1.74.0/google/api/control_pb2.pyi` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `googleapis_common_protos-1.74.0/tests/unit/test_packaging.py` (Hits: 6)
- `googleapis_common_protos-1.74.0/google/api/annotations.proto` (Hits: 0)
- `googleapis_common_protos-1.74.0/google/api/auth.proto` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **operations_proto_pb2.pyi** (`googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi`) — 3 inbound connections
2. **operations_grpc_pb2.py** (`googleapis_common_protos-1.74.0/google/longrunning/operations_grpc_pb2.py`) — 2 inbound connections
3. **annotations.proto** (`googleapis_common_protos-1.74.0/google/api/annotations.proto`) — 0 inbound connections
4. **auth.proto** (`googleapis_common_protos-1.74.0/google/api/auth.proto`) — 0 inbound connections
5. **backend.proto** (`googleapis_common_protos-1.74.0/google/api/backend.proto`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **operations_proto_pb2.pyi** (`googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi`) — 5 outbound dependencies
2. **client_pb2.pyi** (`googleapis_common_protos-1.74.0/google/api/client_pb2.pyi`) — 4 outbound dependencies
3. **control_pb2.pyi** (`googleapis_common_protos-1.74.0/google/api/control_pb2.pyi`) — 4 outbound dependencies
4. **log_pb2.pyi** (`googleapis_common_protos-1.74.0/google/api/log_pb2.pyi`) — 4 outbound dependencies
5. **metric_pb2.pyi** (`googleapis_common_protos-1.74.0/google/api/metric_pb2.pyi`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/api/service_pb2.pyi`) -> Impact: **7.2** | LOC: 39
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/logging/type/http_request_pb2.pyi`) -> Impact: **5.0** | LOC: 18
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/rpc/context/attribute_context_pb2.pyi`) -> Impact: **4.7** | LOC: 16
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/api/metric_pb2.pyi`) -> Impact: **4.5** | LOC: 18
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/rpc/context/attribute_context_pb2.pyi`) -> Impact: **4.5** | LOC: 15
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi`) -> Impact: **4.4** | LOC: 16
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/api/backend_pb2.pyi`) -> Impact: **4.3** | LOC: 14
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi`) -> Impact: **4.3** | LOC: 14
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/type/postal_address_pb2.pyi`) -> Impact: **4.3** | LOC: 14
- `__init__` **(Many-Argument Workhorses)** (@ `googleapis_common_protos-1.74.0/google/api/http_pb2.pyi`) -> Impact: **4.1** | LOC: 13

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `googleapis_common_protos-1.74.0/google/api` | 66 | 1068.14 | 0.0% | 7.75% |
| `googleapis_common_protos-1.74.0/google/type` | 34 | 392.86 | 0.0% | 13.16% |
| `googleapis_common_protos-1.74.0/google/rpc` | 7 | 156.84 | 0.0% | 11.95% |
| `googleapis_common_protos-1.74.0/google/longrunning` | 6 | 105.22 | 0.0% | 16.55% |
| `googleapis_common_protos-1.74.0/google/rpc/context` | 4 | 102.38 | 0.0% | 31.15% |
| `googleapis_common_protos-1.74.0/google/cloud` | 4 | 60.56 | 0.0% | 0.0% |
| `googleapis_common_protos-1.74.0/google/logging/type` | 4 | 56.92 | 0.0% | 6.02% |
| `googleapis_common_protos-1.74.0/google/gapic/metadata` | 2 | 47.64 | 0.0% | 0.0% |
| `googleapis_common_protos-1.74.0/google/cloud/location` | 2 | 39.38 | 0.0% | 0.0% |
| `googleapis_common_protos-1.74.0/tests/unit` | 2 | 15.48 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi` -> **99.2795%** Exposure
- `googleapis_common_protos-1.74.0/google/api/monitored_resource_pb2.pyi` -> **97.334%** Exposure
- `googleapis_common_protos-1.74.0/google/api/quota_pb2.pyi` -> **94.0652%** Exposure
- `googleapis_common_protos-1.74.0/google/rpc/context/attribute_context_pb2.pyi` -> **86.8295%** Exposure
- `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi` -> **80.0415%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi` -> **68.3157%** Exposure
- `googleapis_common_protos-1.74.0/google/rpc/error_details_pb2.pyi` -> **64.3515%** Exposure
- `googleapis_common_protos-1.74.0/google/gapic/metadata/gapic_metadata_pb2.pyi` -> **60.5464%** Exposure
- `googleapis_common_protos-1.74.0/google/cloud/location/locations_pb2.pyi` -> **57.5103%** Exposure
- `googleapis_common_protos-1.74.0/google/api/auth_pb2.pyi` -> **51.2242%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi` -> **0** Orphaned Functions | **7** Duplicates
- `googleapis_common_protos-1.74.0/google/rpc/context/attribute_context_pb2.pyi` -> **0** Orphaned Functions | **5** Duplicates
- `googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi` -> **0** Orphaned Functions | **3** Duplicates
- `googleapis_common_protos-1.74.0/google/api/monitored_resource_pb2.pyi` -> **0** Orphaned Functions | **2** Duplicates
- `googleapis_common_protos-1.74.0/google/api/quota_pb2.pyi` -> **0** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `196` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.018)
- **Top Global Matches:** file_cluster_15: 5.018, file_cluster_2: 6.166, file_cluster_11: 6.878
- **Magnitude:** 116.0 | **LOC:** 493 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (80.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 3.3)
  * `__init__` **(Parameter Forwarders)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* State Mutation `state_mutation: 25`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.api, google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/rpc/error_details_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.783)
- **Top Global Matches:** file_cluster_15: 4.783, file_cluster_2: 6.056, file_cluster_11: 6.567
- **Magnitude:** 73.08 | **LOC:** 247 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (64.4%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (45.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 16`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/rpc/context/attribute_context_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.307)
- **Top Global Matches:** file_cluster_15: 5.307, file_cluster_2: 6.43, file_cluster_11: 7.126
- **Magnitude:** 64.9 | **LOC:** 314 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (86.8%), Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (27.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 3.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 12`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.163)
- **Top Global Matches:** file_cluster_15: 5.163, file_cluster_2: 6.302, file_cluster_11: 6.564
- **Magnitude:** 35.72 | **LOC:** 127 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 29.955; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Mutation Surface (formerly State Flux) (68.3%), Connectivity (formerly Api Exposure) (57.8%), Guard Balance (formerly Safety Score) (53.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 3.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 8`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 15`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 29.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.023704
  * `Imports (Out-Degree: 0):` google.api, google.protobuf, google.protobuf.internal, google.rpc, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `googleapis_common_protos-1.74.0/google/api/distribution_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.09)
- **Top Global Matches:** file_cluster_15: 5.09, file_cluster_2: 6.337, file_cluster_11: 6.845
- **Magnitude:** 34.12 | **LOC:** 145 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (47.9%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/gapic/metadata/gapic_metadata_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.915)
- **Top Global Matches:** file_cluster_15: 4.915, file_cluster_2: 5.955, file_cluster_11: 6.416
- **Magnitude:** 32.08 | **LOC:** 126 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (60.5%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 3.3)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/metric_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.679)
- **Top Global Matches:** file_cluster_15: 5.679, file_cluster_2: 6.555, file_cluster_11: 7.329
- **Magnitude:** 29.2 | **LOC:** 194 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (32.0%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.api, google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/auth_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.961)
- **Top Global Matches:** file_cluster_15: 4.961, file_cluster_2: 5.966, file_cluster_11: 6.473
- **Magnitude:** 28.96 | **LOC:** 121 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.5%), Mutation Surface (formerly State Flux) (51.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 3.3)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/quota_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.38)
- **Top Global Matches:** file_cluster_15: 5.38, file_cluster_2: 6.539, file_cluster_11: 7.058
- **Magnitude:** 24.6 | **LOC:** 117 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (94.1%), Guard Balance (formerly Safety Score) (52.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (42.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/monitored_resource_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.459)
- **Top Global Matches:** file_cluster_15: 5.459, file_cluster_2: 6.715, file_cluster_11: 7.071
- **Magnitude:** 23.54 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.3%), Guard Balance (formerly Safety Score) (52.4%), Mutation Surface (formerly State Flux) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.4)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.api, google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/cloud/location/locations_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.093)
- **Top Global Matches:** file_cluster_15: 5.093, file_cluster_2: 6.183, file_cluster_11: 6.526
- **Magnitude:** 23.38 | **LOC:** 96 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (57.5%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 3.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.api, google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/error_reason_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.572)
- **Top Global Matches:** file_cluster_2: 1.572, file_cluster_17: 4.168, file_cluster_13: 5.258
- **Magnitude:** 18.88 | **LOC:** 113 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (12.2%), Connectivity (formerly Api Exposure) (2.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/backend_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.586)
- **Top Global Matches:** file_cluster_15: 5.586, file_cluster_2: 6.622, file_cluster_11: 7.226
- **Magnitude:** 18.12 | **LOC:** 107 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (36.8%), Connectivity (formerly Api Exposure) (6.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 4.3)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/client.proto` (PROTO | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.235)
- **Top Global Matches:** file_cluster_2: 2.235, file_cluster_17: 5.071, file_cluster_13: 6.3
- **Magnitude:** 17.9 | **LOC:** 599 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/rpc/code_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.215)
- **Top Global Matches:** file_cluster_2: 2.215, file_cluster_17: 4.237, file_cluster_13: 5.13
- **Magnitude:** 17.8 | **LOC:** 59 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/type/month_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.447)
- **Top Global Matches:** file_cluster_2: 2.447, file_cluster_17: 4.303, file_cluster_13: 5.134
- **Magnitude:** 17.64 | **LOC:** 51 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/field_behavior_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.862)
- **Top Global Matches:** file_cluster_2: 2.862, file_cluster_17: 4.451, file_cluster_13: 5.174
- **Magnitude:** 17.54 | **LOC:** 46 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/cloud/extended_operations_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.862)
- **Top Global Matches:** file_cluster_2: 2.862, file_cluster_17: 4.451, file_cluster_13: 5.174
- **Magnitude:** 17.54 | **LOC:** 46 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/logging/type/log_severity_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.771)
- **Top Global Matches:** file_cluster_2: 2.771, file_cluster_17: 4.419, file_cluster_13: 5.165
- **Magnitude:** 17.48 | **LOC:** 43 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/launch_stage_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.874)
- **Top Global Matches:** file_cluster_2: 2.874, file_cluster_17: 4.461, file_cluster_13: 5.18
- **Magnitude:** 17.44 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/type/calendar_period_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.874)
- **Top Global Matches:** file_cluster_2: 2.874, file_cluster_17: 4.461, file_cluster_13: 5.18
- **Magnitude:** 17.44 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/type/dayofweek_pb2.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.874)
- **Top Global Matches:** file_cluster_2: 2.874, file_cluster_17: 4.461, file_cluster_13: 5.18
- **Magnitude:** 17.44 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.118; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` google.protobuf, google.protobuf.internal, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/longrunning/operations_proto.proto` (PROTO | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.083)
- **Top Global Matches:** file_cluster_2: 2.083, file_cluster_17: 4.993, file_cluster_13: 6.248
- **Magnitude:** 16.7 | **LOC:** 247 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/rpc/context/attribute_context.proto` (PROTO | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.186)
- **Top Global Matches:** file_cluster_2: 2.186, file_cluster_17: 5.055, file_cluster_13: 6.278
- **Magnitude:** 16.52 | **LOC:** 351 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `googleapis_common_protos-1.74.0/google/api/service.proto` (PROTO | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.13)
- **Top Global Matches:** file_cluster_2: 2.13, file_cluster_17: 5.026, file_cluster_13: 6.259
- **Magnitude:** 16.12 | **LOC:** 191 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.118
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

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi` -> **Severity: 1.263** (Embedded: 0.0237 * Error Risk: 53.301%)
- `googleapis_common_protos-1.74.0/google/longrunning/operations_grpc_pb2.py` -> **Severity: 0.804** (Embedded: 0.0148 * Error Risk: 54.2752%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `googleapis_common_protos-1.74.0/google/longrunning/operations_proto_pb2.pyi` -> **Severity: 2995.5** (Blast Radius: 29.955 * Doc Risk: 100.0%)
- `googleapis_common_protos-1.74.0/google/api/auth_pb2.pyi` -> **Severity: 711.8** (Blast Radius: 7.118 * Doc Risk: 100.0%)
- `googleapis_common_protos-1.74.0/google/api/backend_pb2.pyi` -> **Severity: 711.8** (Blast Radius: 7.118 * Doc Risk: 100.0%)
- `googleapis_common_protos-1.74.0/google/api/billing_pb2.pyi` -> **Severity: 711.8** (Blast Radius: 7.118 * Doc Risk: 100.0%)
- `googleapis_common_protos-1.74.0/google/api/client_pb2.pyi` -> **Severity: 711.8** (Blast Radius: 7.118 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7 call pairs -- scoped 0.0%, unique 0.0%, ambiguous 0.0%, external 100.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 7 | 0.0% | 0.0% | 0.0% | 100.0% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| setuptools | 1 | 1 | 0 |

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
