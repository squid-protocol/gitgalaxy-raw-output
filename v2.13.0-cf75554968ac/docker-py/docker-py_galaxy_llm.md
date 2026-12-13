# ARCHITECTURAL_BRIEF: docker-py
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/docker/docker-py.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 159 analyzed artifact(s), 21418 LOC.
- **Load-bearing artifact:** `docker/errors.py` -- 38 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docker/api/client.py` -- pulls in 29 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/ssh/config/client/id_rsa` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 193 |
| Analyzed Artifacts (Scanned) | 159 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 34 |
| Total LOC | 21418 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 82.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4512 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2467 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 29.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1434 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 135 | 21039 | 84.9% |
| PLAINTEXT | 11 | 7 | 6.9% |
| MARKDOWN | 3 | 0 | 1.9% |
| YAML | 2 | 108 | 1.3% |
| DOCKERFILE | 2 | 36 | 1.3% |
| SHELL | 2 | 41 | 1.3% |
| MAKEFILE | 1 | 157 | 0.6% |
| CSS | 1 | 9 | 0.6% |
| HTML | 1 | 2 | 0.6% |
| JSON | 1 | 19 | 0.6% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 152 |
| unknown | unknown | 7 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 31%, Data / Markup / Trivial 19%, Parameter Forwarders Files 18%, Declarative / Non-Code 8%, Many-Argument Workhorses Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 145 | 91.2% |
| Unknown | 7 | 4.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 4.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 34*

**Composition by Extension & Reason:**
- `.rst`: 16x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 6x Unsupported Format (.undeterminable), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Binary Format Detected)
- `.ini`: 2x Excluded (Unsupported Extension: '.ini')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2243 LOC)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 362 LOC)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 87.7 | 23.2 | 16.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.1 | 48.7 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.3 | 3.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 27.2 | 11.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.6 | 2.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 38.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 65.9 | 96.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 41.8 | 0.3 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 180 | 59 | 4 | `tests/unit/utils_config_test.py` |
| cleanup | 377 | 67 | 6 | `tests/unit/dockertypes_test.py` |
| guards | 2410 | 107 | 44 | `tests/integration/api_service_test.py` |
| danger | 529 | 73 | 10 | `docker/types/containers.py` |
| concurrency | 43 | 14 | 0 | `docker/api/client.py` |
| connectivity | 2040 | 121 | 32 | `tests/integration/api_container_test.py` |
| io | 234 | 32 | 4 | `tests/integration/api_build_test.py` |
| crypto | 1 | 1 | 0 | `docker/context/config.py` |
| ipc | 50 | 6 | 0 | `Makefile` |
| time | 16 | 8 | 0 | `tests/integration/client_test.py` |
| serialization | 120 | 19 | 1 | `tests/unit/api_container_test.py` |
| regex | 19 | 9 | 0 | `docker/utils/build.py` |
| events | 38 | 5 | 0 | `docker/auth.py` |
| tests | 1520 | 62 | 30 | `tests/unit/api_container_test.py` |
| docs | 376 | 60 | 7 | `docker/models/containers.py` |
| debt | 27 | 14 | 0 | `docker/errors.py` |
| mutation | 10423 | 130 | 188 | `tests/integration/api_service_test.py` |
| dead_code | 1027 | 57 | 20 | `tests/unit/api_container_test.py` |
| credential | 5 | 2 | 0 | `tests/unit/fake_api.py` |
| threat | 10 | 2 | 0 | `tests/unit/fake_api.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/integration/api_build_test.py` (Hits: 42)
- `tests/ssh/api_build_test.py` (Hits: 38)
- `tests/unit/utils_build_test.py` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **errors.py** (`docker/errors.py`) — 38 inbound connections
2. **__init__.py** (`docker/__init__.py`) — 34 inbound connections
3. **utils.py** (`docker/utils/utils.py`) — 30 inbound connections
4. **client.py** (`docker/client.py`) — 29 inbound connections
5. **__init__.py** (`docker/utils/__init__.py`) — 29 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **client.py** (`docker/api/client.py`) — 29 outbound dependencies
2. **api_test.py** (`tests/unit/api_test.py`) — 21 outbound dependencies
3. **utils.py** (`docker/utils/utils.py`) — 14 outbound dependencies
4. **client.py** (`docker/client.py`) — 13 outbound dependencies
5. **sshconn.py** (`docker/transport/sshconn.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `docker/types/containers.py`) -> Impact: **1116.7** | LOC: 398
- `build` **(Many-Argument Workhorses)** (@ `docker/api/build.py`) -> Impact: **293.6** | LOC: 264
- `__init__` **(Many-Argument Workhorses)** (@ `docker/types/services.py`) -> Impact: **189.9** | LOC: 93
- `__init__` **(Many-Argument Workhorses)** (@ `docker/types/containers.py`) -> Impact: **125.1** | LOC: 102
- `_check_api_features` **(Many-Argument Workhorses)** (@ `docker/api/service.py`) -> Impact: **119.7** | LOC: 92
- `logs` **(Many-Argument Workhorses)** (@ `docker/api/container.py`) -> Impact: **103.5** | LOC: 81
- `__init__` **(Many-Argument Workhorses)** (@ `docker/types/swarm.py`) -> Impact: **100.1** | LOC: 84
- `update_service` **(Many-Argument Workhorses)** (@ `docker/api/service.py`) -> Impact: **95.7** | LOC: 118
- `__init__` **(Many-Argument Workhorses)** (@ `docker/types/services.py`) -> Impact: **74.1** | LOC: 60
- `run` **(Many-Argument Workhorses)** (@ `docker/models/containers.py`) -> Impact: **68.7** | LOC: 378

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/unit/testdata/certs` | 3 | 15000.0 | 0.0% | 0.0% |
| `tests/ssh/config/client` | 2 | 10000.0 | 0.0% | 0.0% |
| `tests/ssh/config/server` | 2 | 10000.0 | 0.0% | 0.0% |
| `tests/integration` | 28 | 4269.5 | 19.95% | 0.0% |
| `tests/unit` | 31 | 3607.82 | 6.32% | 0.0% |
| `docker/api` | 14 | 3422.76 | 37.47% | 9.19% |
| `docker/types` | 8 | 3018.96 | 46.27% | 1.4% |
| `docker/utils` | 10 | 1528.44 | 47.31% | 9.47% |
| `docker/models` | 12 | 1295.34 | 25.36% | 6.33% |
| `docker` | 7 | 691.22 | 27.54% | 14.19% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `docker/errors.py` -> **99.3054%** Exposure
- `docker/utils/ports.py` -> **94.7081%** Exposure
- `docker/api/exec_api.py` -> **77.73%** Exposure
- `scripts/versions.py` -> **72.0768%** Exposure
- `docker/models/swarm.py` -> **52.1538%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docker/api/build.py` -> **100.0%** Exposure
- `docker/api/config.py` -> **100.0%** Exposure
- `docker/api/container.py` -> **100.0%** Exposure
- `docker/api/daemon.py` -> **100.0%** Exposure
- `docker/api/exec_api.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/unit/api_container_test.py` -> **102** Orphaned Functions | **0** Duplicates
- `tests/integration/api_container_test.py` -> **89** Orphaned Functions | **0** Duplicates
- `tests/unit/utils_test.py` -> **75** Orphaned Functions | **0** Duplicates
- `tests/integration/api_service_test.py` -> **69** Orphaned Functions | **0** Duplicates
- `tests/unit/dockertypes_test.py` -> **62** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/unit/auth_test.py` -> **41.8296%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `406` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/ssh/config/client/id_rsa` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/ssh/config/client/id_rsa.pub` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/ssh/config/server/known_ed25519.pub` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/ssh/config/server/unknown_ed25519.pub` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/unit/testdata/certs/ca.pem` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/unit/testdata/certs/cert.pem` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/unit/testdata/certs/key.pem` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/types/containers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.384)
- **Top Global Matches:** file_cluster_4: 8.384, file_cluster_12: 9.741, file_cluster_15: 11.408
- **Magnitude:** 1727.12 | **LOC:** 791 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 5.957; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.4%)
- **Documentation Coverage:** 92.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 1116.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 125.1)
  * `__init__` **(Defensive Guards)** (Impact: 20.8)
  * `__init__` **(Defensive Guards)** (Impact: 11.1)
  * `__init__` **(Defensive Guards)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 113 instances
* *State Mutation (weighted view):* 356
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 130`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.957
  * `Betweenness (structural):` 0.007695 | `Closeness (structural):` 0.16041
  * `Imports (Out-Degree: 4):` ..errors, ..utils.utils, .base, .healthcheck
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tests/integration/api_container_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.221)
- **Top Global Matches:** file_cluster_13: 7.221, file_cluster_15: 7.281, file_cluster_11: 8.268
- **Magnitude:** 953.66 | **LOC:** 1625 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 2.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.0%), Complexity Load (formerly Cognitive Load) (41.3%), Concurrency Surface (formerly Concurrency) (22.0%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_remove_link` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* # Create containers container1 = self.client.create_container( TEST_IMG, 'cat', detach=True, stdin_o...
  * `test_get_container_stats_no_stream` **(Defensive Guards)** (Impact: 7.0)
  * `test_remove` **(Defensive Guards)** (Impact: 6.1)
  * `test_remove_with_dict_instead_of_id` **(Defensive Guards)** (Impact: 6.1)
  * `test_port` **(Defensive Guards)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 50 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 538
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 438`, Unreferenced Definitions `unreferenced_by_name: 89`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 115`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 250`, Test Assertions `test: 103`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` ..helpers, .base, datetime, docker, docker.constants, docker.utils.socket, os, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/types/services.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.213)
- **Top Global Matches:** file_cluster_4: 7.213, file_cluster_12: 10.826, file_cluster_6: 11.492
- **Magnitude:** 902.16 | **LOC:** 871 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **3**; blast radius 5.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.3%), Connectivity (formerly Api Exposure) (56.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 189.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 22.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 352
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 134`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.37
  * `Betweenness (structural):` 0.007454 | `Closeness (structural):` 0.15787
  * `Imports (Out-Degree: 5):` ..constants, ..errors, ..utils
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tests/integration/api_service_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.566)
- **Top Global Matches:** file_cluster_13: 7.566, file_cluster_15: 7.661, file_cluster_16: 8.103
- **Magnitude:** 873.86 | **LOC:** 1468 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 2.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.0%), Complexity Load (formerly Cognitive Load) (41.0%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_update_service_with_defaults_endpoint_spec` **(Defensive Guards)** (Impact: 18.4)
  * `_update_service` **(Stateful Encapsulated Methods)** (Impact: 12.1)
    * *Intent:* # service update tests seem to be a bit flaky # give them a chance to retry the update with a new ve...
  * `get_service_container` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `test_create_service_with_endpoint_spec` **(Defensive Guards)** (Impact: 9.9)
  * `test_service_logs` **(Defensive Guards)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 541
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 372`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 495`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 283`, Test Assertions `test: 68`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ..helpers, .base, docker, pytest, random, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/api/container.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.955)
- **Top Global Matches:** file_cluster_12: 6.955, file_cluster_4: 8.259, file_cluster_15: 8.29
- **Magnitude:** 721.9 | **LOC:** 1349 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 3.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%), Connectivity (formerly Api Exposure) (55.2%)
- **Documentation Coverage:** 29.0323% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `logs` **(Many-Argument Workhorses)** (Impact: 103.5)
  * `update_container` **(Many-Argument Workhorses)** (Impact: 51.8)
  * `create_container` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `containers` **(Many-Argument Workhorses)** (Impact: 36.6)
  * `attach` **(Many-Argument Workhorses)** (Impact: 33.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 259
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 111`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.124
  * `Betweenness (structural):` 0.002487 | `Closeness (structural):` 0.145372
  * `Imports (Out-Degree: 9):` ..constants, ..errors, ..types, ..utils, datetime
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docker/utils/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.013)
- **Top Global Matches:** file_cluster_4: 7.013, file_cluster_12: 10.658, file_cluster_6: 11.409
- **Magnitude:** 590.48 | **LOC:** 518 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **14**; blast radius 42.013; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (82.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.8%)
- **Documentation Coverage:** 87.7551% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_host` **(Many-Argument Workhorses)** (Impact: 64.5)
    * *Intent:* # Sensible defaults if not addr and is_win32: return DEFAULT_NPIPE if not addr or addr.strip() == 'u...
  * `convert_volume_binds` **(Defensive Guards)** (Impact: 28.1)
  * `parse_bytes` **(Defensive Guards)** (Impact: 18.9)
  * `_convert_port_binding` **(Stateful Encapsulated Methods)** (Impact: 18.3)
  * `compare_version` **(Type Conversions)** (Impact: 15.2)
    * *Intent:* """Compare docker versions >>> v1 = '1.9' >>> v2 = '1.10' >>> compare_version(v1, v2) 1 >>> compare_...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 95 instances
* *State Mutation (weighted view):* 290
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 100`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 24`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 42.013
  * `Betweenness (structural):` 0.033725 | `Closeness (structural):` 0.302071
  * `Imports (Out-Degree: 3):` ..constants, ..errors, ..tls, base64, collections, datetime, functools, itertools...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `tests/unit/api_container_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.178)
- **Top Global Matches:** file_cluster_15: 8.178, file_cluster_12: 9.126, file_cluster_11: 9.554
- **Magnitude:** 506.86 | **LOC:** 1595 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (37.9%), Connectivity (formerly Api Exposure) (12.7%), Complexity Load (formerly Cognitive Load) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_create_container_with_device_requests` **(Defensive Guards)** (Impact: 4.4)
  * `test_create_container_with_port_binds` **(Defensive Guards)** (Impact: 3.5)
  * `test_inspect_container_undefined_id` **(Defensive Guards)** (Impact: 3.1)
  * `test_create_container_with_aliases` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_create_container_with_devices` **(Defensive Guards)** (Impact: 2.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 155`, Unreferenced Definitions `unreferenced_by_name: 102`
* *Architecture:* Public / Exported Surface `api: 106`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 173`, Test Assertions `test: 134`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` ..helpers, .api_test, .fake_api, datetime, docker, docker.api, json, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/api/service.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.774)
- **Top Global Matches:** file_cluster_6: 6.774, file_cluster_4: 12.264, file_cluster_8: 14.123
- **Magnitude:** 497.18 | **LOC:** 487 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 2.901; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (66.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_api_features` **(Many-Argument Workhorses)** (Impact: 119.7)
  * `update_service` **(Many-Argument Workhorses)** (Impact: 95.7)
  * `create_service` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `_merge_task_template` **(Stateful Encapsulated Methods)** (Impact: 14.5)
  * `services` **(Many-Argument Workhorses)** (Impact: 9.4)
    * *Intent:* """ List services. Args: filters (dict): Filters to process on the nodes list. Valid filters: ``id``...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.901
  * `Betweenness (structural):` 0.000523 | `Closeness (structural):` 0.145372
  * `Imports (Out-Degree: 7):` ..auth, ..errors, ..types, ..utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker/api/build.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.325)
- **Top Global Matches:** file_cluster_8: 9.325, file_cluster_6: 11.529, file_cluster_4: 19.562
- **Magnitude:** 485.92 | **LOC:** 383 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 3.199; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%), Complexity Load (formerly Cognitive Load) (71.8%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 293.6)
  * `_set_auth_headers` **(Stateful Encapsulated Methods)** (Impact: 17.2)
  * `prune_builds` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* """ Delete the builder cache Args: filters (dict): Filters to process on the prune list. Needs Docke...
  * `process_dockerfile` **(Compute Cores)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 46`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.199
  * `Betweenness (structural):` 0.000438 | `Closeness (structural):` 0.145675
  * `Imports (Out-Degree: 7):` ..auth, ..constants, ..errors, ..utils, json, logging, os, random
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/unit/api_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.062)
- **Top Global Matches:** file_cluster_15: 6.062, file_cluster_13: 7.771, file_cluster_12: 7.955
- **Magnitude:** 477.14 | **LOC:** 665 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **21**; blast radius 6.325; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (91.6%), Guard Balance (formerly Safety Score) (52.9%), Concurrency Surface (formerly Concurrency) (48.4%), Complexity Load (formerly Cognitive Load) (41.6%)
- **Documentation Coverage:** 95.5224% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Defensive Guards)** (Impact: 11.8)
  * `early_response_sending_handler` **(Defensive Guards)** (Impact: 9.7)
  * `fake_resp` **(Compute Cores)** (Impact: 9.4)
  * `response` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `test_early_stream_response` **(Defensive Guards)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 36 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 127`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 3`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.325
  * `Betweenness (structural):` 0.011844 | `Closeness (structural):` 0.050633
  * `Imports (Out-Degree: 7):` .fake_api, datetime, docker, docker.api, docker.constants, http.server, io, json...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `docker/models/containers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.474)
- **Top Global Matches:** file_cluster_4: 6.474, file_cluster_12: 8.287, file_cluster_15: 8.319
- **Magnitude:** 424.92 | **LOC:** 1199 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 5.252; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.6%), Connectivity (formerly Api Exposure) (63.2%)
- **Documentation Coverage:** 16.1765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 68.7)
  * `_create_container_args` **(Compute Cores)** (Impact: 29.9)
    * *Intent:* """ Convert arguments to create() to arguments to create_container(). """
  * `list` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `exec_run` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `_host_volume_from_bind` **(Stateful Encapsulated Methods)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 62`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 35`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 34`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.252
  * `Betweenness (structural):` 0.015888 | `Closeness (structural):` 0.165745
  * `Imports (Out-Degree: 10):` ..api, ..constants, ..errors, ..types, ..utils, .images, .resource, collections...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `docker/api/client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.812)
- **Top Global Matches:** file_cluster_16: 7.812, file_cluster_12: 7.901, file_cluster_4: 9.009
- **Magnitude:** 407.26 | **LOC:** 533 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **29**; blast radius 26.217; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.9%), Complexity Load (formerly Cognitive Load) (49.9%)
- **Documentation Coverage:** 68.2927% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 64.9)
  * `_read_from_socket` **(Stateful Encapsulated Methods)** (Impact: 18.3)
    * *Intent:* """Consume all data from the socket, close the response and return the data. If stream=True, then a ...
  * `_stream_helper` **(Stateful Encapsulated Methods)** (Impact: 17.0)
    * *Intent:* """Generator for data coming from a chunked-encoded HTTP response."""
  * `_post_json` **(Stateful Encapsulated Methods)** (Impact: 16.4)
    * *Intent:* # Go <1.1 can't unserialize null to a string # so we do this disgusting thing here. data2 = {} if da...
  * `_url` **(Stateful Encapsulated Methods)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 67`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 13`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.217
  * `Betweenness (structural):` 0.123058 | `Closeness (structural):` 0.183146
  * `Imports (Out-Degree: 28):` ..auth, ..constants, ..errors, ..tls, ..transport, ..utils, ..utils.json_stream, ..utils.proxy...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `tests/integration/api_build_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.65)
- **Top Global Matches:** file_cluster_12: 6.65, file_cluster_15: 8.505, file_cluster_13: 8.665
- **Magnitude:** 393.56 | **LOC:** 598 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 2.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.8%), Complexity Load (formerly Cognitive Load) (27.8%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_build_with_cache_from` **(Defensive Guards)** (Impact: 10.2)
  * `test_build_with_dockerignore` **(I/O & Config Routines)** (Impact: 6.0)
  * `test_build_with_extra_hosts` **(Defensive Guards)** (Impact: 5.6)
  * `test_build_squash` **(Annotated & Test Methods)** (Impact: 5.4)
  * `test_build_container_with_target` **(Annotated & Test Methods)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 131`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 42`, Public / Exported Surface `api: 26`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ..helpers, .base, docker, docker.utils.proxy, io, os, pytest, shutil...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/ssh/api_build_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.61)
- **Top Global Matches:** file_cluster_12: 6.61, file_cluster_15: 8.505, file_cluster_13: 8.661
- **Magnitude:** 392.92 | **LOC:** 589 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 2.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.0%), Complexity Load (formerly Cognitive Load) (27.9%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_build_with_cache_from` **(Defensive Guards)** (Impact: 10.2)
  * `test_build_with_extra_hosts` **(Defensive Guards)** (Impact: 5.6)
  * `test_build_with_dockerignore` **(I/O & Config Routines)** (Impact: 5.5)
  * `test_build_squash` **(Annotated & Test Methods)** (Impact: 5.4)
  * `test_build_container_with_target` **(Annotated & Test Methods)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 131`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 38`, Public / Exported Surface `api: 26`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ..helpers, .base, docker, docker.utils.proxy, io, os, pytest, shutil...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/integration/models_containers_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.945)
- **Top Global Matches:** file_cluster_15: 6.945, file_cluster_13: 7.139, file_cluster_11: 7.81
- **Magnitude:** 381.46 | **LOC:** 561 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.5%), Complexity Load (formerly Cognitive Load) (42.2%), Concurrency Surface (formerly Concurrency) (29.4%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_list_sparse` **(Defensive Guards)** (Impact: 6.6)
  * `test_list` **(Defensive Guards)** (Impact: 6.5)
  * `test_ports_target_none` **(Defensive Guards)** (Impact: 5.2)
  * `test_ports_target_tuple` **(Defensive Guards)** (Impact: 5.2)
  * `test_ports_target_list` **(Defensive Guards)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 171`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 85`, Test Assertions `test: 50`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ..helpers, .base, docker, os, pytest, tempfile, threading
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/api/image.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.75)
- **Top Global Matches:** file_cluster_12: 5.75, file_cluster_15: 7.89, file_cluster_16: 8.902
- **Magnitude:** 374.66 | **LOC:** 602 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 3.482; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.1%), Connectivity (formerly Api Exposure) (51.6%)
- **Documentation Coverage:** 48.7179% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pull` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `images` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* """ List images. Similar to the ``docker images`` command. Args: name (str): Only show images belong...
  * `import_image` **(Many-Argument Workhorses)** (Impact: 28.0)
  * `push` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `_import_image_params` **(Stateful Encapsulated Methods)** (Impact: 15.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 60`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.482
  * `Betweenness (structural):` 0.00045 | `Closeness (structural):` 0.146286
  * `Imports (Out-Degree: 6):` ..auth, ..constants, ..errors, ..utils, logging, os
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/unit/utils_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.412)
- **Top Global Matches:** file_cluster_12: 7.412, file_cluster_15: 8.166, file_cluster_11: 9.281
- **Magnitude:** 343.48 | **LOC:** 661 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 2.105; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (30.9%), Complexity Load (formerly Cognitive Load) (16.2%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 98.6928% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parse_host` **(I/O & Config Routines)** (Impact: 6.8)
  * `test_convert_filters` **(Defensive Guards)** (Impact: 3.3)
  * `test_parse_host_empty_value` **(Defensive Guards)** (Impact: 3.2)
  * `test_split_port_with_protocol` **(Defensive Guards)** (Impact: 3.2)
  * `test_update_headers` **(Defensive Guards)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 94`, Unreferenced Definitions `unreferenced_by_name: 75`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 88`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Documentation Blocks `doc: 1`, Test Assertions `test: 101`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` base64, docker.api.client, docker.constants, docker.errors, docker.utils, docker.utils.ports, json, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docker/utils/build.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.869)
- **Top Global Matches:** file_cluster_12: 6.869, file_cluster_15: 7.165, file_cluster_16: 8.954
- **Magnitude:** 337.06 | **LOC:** 261 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 10.306; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.3%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_archive` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `walk` **(Compute Cores)** (Impact: 20.8)
  * `rec_walk` **(Compute Cores)** (Impact: 17.2)
  * `tar` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `matches` **(Compute Cores)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 58`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 16`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.306
  * `Betweenness (structural):` 0.007357 | `Closeness (structural):` 0.198234
  * `Imports (Out-Degree: 2):` ..constants, .fnmatch, io, os, re, tarfile, tempfile
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/unit/utils_build_test.py` (PYTHON) | Magnitude: 213.14 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 424), Structural Keywords (return/def/void/export) (structural_boundaries: 147), Test Assertions (test: 75), Variable Declarations (core_var_decl: 58)
- `tests/integration/api_container_test.py` (PYTHON) | Magnitude: 953.66 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1354), Variable Declarations (core_var_decl: 486), snake_case Names (design_snake_case: 486), State Mutation (state_mutation: 438)
- `tests/integration/api_service_test.py` (PYTHON) | Magnitude: 873.86 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1336), Variable Declarations (core_var_decl: 613), snake_case Names (design_snake_case: 613), State Mutation (state_mutation: 495)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/integration/api_volume_test.py` (PYTHON) | Magnitude: 50.2 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 17)
- `tests/unit/types_containers_test.py` (PYTHON) | Magnitude: 3.18 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `tests/unit/models_configs_test.py` (PYTHON) | Magnitude: 5.76 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 4), Test Assertions (test: 3), Imports & Includes (import: 3)
- `tests/unit/models_secrets_test.py` (PYTHON) | Magnitude: 5.76 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 4), Test Assertions (test: 3), Imports & Includes (import: 3)
- `tests/integration/errors_test.py` (PYTHON) | Magnitude: 6.16 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 9), Test Assertions (test: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `docker/api/client.py` (PYTHON) | Magnitude: 407.26 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 338), Structural Keywords (return/def/void/export) (structural_boundaries: 138), Variable Declarations (core_var_decl: 70), snake_case Names (design_snake_case: 70)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `docker/client.py` -> **Severity: 14.683** (Bridge: 0.1469 * Flux: 99.9682%)
- `docker/api/client.py` -> **Severity: 12.306** (Bridge: 0.1231 * Flux: 99.9999%)
- `docker/constants.py` -> **Severity: 9.586** (Bridge: 0.0959 * Flux: 99.9997%)
- `docker/utils/utils.py` -> **Severity: 3.372** (Bridge: 0.0337 * Flux: 100.0%)
- `docker/version.py` -> **Severity: 2.971** (Bridge: 0.0958 * Flux: 31.0026%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `docker/utils/utils.py` -> **Severity: 23.808** (Embedded: 0.3021 * Error Risk: 78.8159%)
- `docker/constants.py` -> **Severity: 21.957** (Embedded: 0.3472 * Error Risk: 63.2477%)
- `docker/errors.py` -> **Severity: 21.567** (Embedded: 0.3046 * Error Risk: 70.8005%)
- `docker/tls.py` -> **Severity: 17.341** (Embedded: 0.2725 * Error Risk: 63.6453%)
- `docker/utils/build.py` -> **Severity: 16.585** (Embedded: 0.1982 * Error Risk: 83.6648%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `docker/errors.py` -> **Severity: 7652.593** (Blast Radius: 82.648 * Doc Risk: 92.5926%)
- `docker/utils/utils.py` -> **Severity: 3686.855** (Blast Radius: 42.013 * Doc Risk: 87.7551%)
- `docker/api/client.py` -> **Severity: 1790.43** (Blast Radius: 26.217 * Doc Risk: 68.2927%)
- `docker/utils/decorators.py` -> **Severity: 1694.7** (Blast Radius: 16.947 * Doc Risk: 100.0%)
- `docker/client.py` -> **Severity: 1673.253** (Blast Radius: 36.107 * Doc Risk: 46.3415%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 296 literal sites + 25 sites through wrappers = 321

- `raise_version_error` (function, panics_and_aborts, primitive): 24 call sites in 1 files -- `docker/api/service.py`
- `_raise_invalid_port` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `docker/utils/ports.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6270 call pairs -- scoped 30.4%, unique 0.0%, ambiguous 32.7%, external 36.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6263 | 30.4% | 0.0% | 32.7% | 36.9% |
| shell | 7 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 123 source files by call graph, 0 headers by include count, 36 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `docker/models/swarm.py` | 33 | 116 | 139 |
| `docker/utils/utils.py` | 29 | 107 | 512 |
| `docker/api/container.py` | 19 | 215 | 194 |
| `docker/api/client.py` | 17 | 131 | 494 |
| `docker/utils/decorators.py` | 15 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 36 | 36 | 0 |
| requests | 10 | 12 | 0 |
| urllib3 | 5 | 8 | 0 |
| paramiko | 3 | 3 | 0 |
| pywintypes | 1 | 1 | 0 |
| websocket | 1 | 1 | 0 |
| win32api | 1 | 1 | 0 |
| win32event | 1 | 1 | 0 |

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
