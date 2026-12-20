# ARCHITECTURAL_BRIEF: docker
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
- **Scope:** 68 analyzed artifact(s), 6970 LOC.
- **Load-bearing artifact:** `docker-7.1.0/docker/errors.py` -- 27 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docker-7.1.0/docker/api/client.py` -- pulls in 29 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `docker-7.1.0/docker/types/containers.py` at magnitude 1727.12 (structural weight, not risk).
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
| Total Artifacts | 72 |
| Analyzed Artifacts (Scanned) | 68 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4 |
| Total LOC | 6970 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 94.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.368 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2824 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4555 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 67 | 6970 | 98.5% |
| MARKDOWN | 1 | 0 | 1.5% |

## 4.1 SOURCE ENCODINGS
All 68 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 29%, Many-Argument Workhorses Files 19%, Large Core Modules (3) 13%, Data / Markup / Trivial 12%, Declarative / Non-Code 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 67 | 98.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 1.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 87.7 | 35.8 | 34.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.1 | 59.1 | 63.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 32.6 | 2.8 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 98.0 | 41.8 | 50.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 81.5 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.8 | 46.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 54 | 27 | 2 | `docker-7.1.0/docker/utils/utils.py` |
| cleanup | 47 | 22 | 2 | `docker-7.1.0/docker/transport/sshconn.py` |
| guards | 348 | 47 | 12 | `docker-7.1.0/docker/api/client.py` |
| danger | 394 | 44 | 13 | `docker-7.1.0/docker/types/containers.py` |
| concurrency | 15 | 6 | 0 | `docker-7.1.0/docker/api/client.py` |
| connectivity | 646 | 55 | 24 | `docker-7.1.0/docker/transport/npipesocket.py` |
| io | 52 | 14 | 3 | `docker-7.1.0/docker/utils/socket.py` |
| crypto | 1 | 1 | 0 | `docker-7.1.0/docker/context/config.py` |
| ipc | 8 | 3 | 0 | `docker-7.1.0/docker/transport/sshconn.py` |
| time | 1 | 1 | 0 | `docker-7.1.0/docker/utils/utils.py` |
| serialization | 19 | 9 | 1 | `docker-7.1.0/docker/api/build.py` |
| regex | 13 | 4 | 0 | `docker-7.1.0/docker/utils/build.py` |
| events | 38 | 5 | 0 | `docker-7.1.0/docker/auth.py` |
| tests | 0 | 0 | 0 | - |
| docs | 335 | 46 | 12 | `docker-7.1.0/docker/models/containers.py` |
| debt | 19 | 8 | 1 | `docker-7.1.0/docker/errors.py` |
| mutation | 3188 | 60 | 125 | `docker-7.1.0/docker/api/container.py` |
| dead_code | 1 | 1 | 0 | `docker-7.1.0/docker/utils/ports.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.4143**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `docker-7.1.0/docker/utils/socket.py` (Hits: 12)
- `docker-7.1.0/docker/api/client.py` (Hits: 8)
- `docker-7.1.0/docker/context/context.py` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **errors.py** (`docker-7.1.0/docker/errors.py`) — 27 inbound connections
2. **utils.py** (`docker-7.1.0/docker/utils/utils.py`) — 24 inbound connections
3. **__init__.py** (`docker-7.1.0/docker/utils/__init__.py`) — 22 inbound connections
4. **constants.py** (`docker-7.1.0/docker/constants.py`) — 16 inbound connections
5. **decorators.py** (`docker-7.1.0/docker/utils/decorators.py`) — 15 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **client.py** (`docker-7.1.0/docker/api/client.py`) — 29 outbound dependencies
2. **utils.py** (`docker-7.1.0/docker/utils/utils.py`) — 14 outbound dependencies
3. **client.py** (`docker-7.1.0/docker/client.py`) — 13 outbound dependencies
4. **sshconn.py** (`docker-7.1.0/docker/transport/sshconn.py`) — 13 outbound dependencies
5. **containers.py** (`docker-7.1.0/docker/models/containers.py`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/types/containers.py`) -> Impact: **1116.7** | LOC: 398
- `build` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/api/build.py`) -> Impact: **293.6** | LOC: 264
- `__init__` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/types/services.py`) -> Impact: **189.9** | LOC: 93
- `__init__` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/types/containers.py`) -> Impact: **125.1** | LOC: 102
- `_check_api_features` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/api/service.py`) -> Impact: **119.7** | LOC: 92
- `logs` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/api/container.py`) -> Impact: **103.5** | LOC: 81
- `__init__` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/types/swarm.py`) -> Impact: **100.1** | LOC: 84
- `update_service` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/api/service.py`) -> Impact: **95.7** | LOC: 118
- `run` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/models/containers.py`) -> Impact: **68.7** | LOC: 378
- `__init__` **(Many-Argument Workhorses)** (@ `docker-7.1.0/docker/types/services.py`) -> Impact: **67.8** | LOC: 58

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `docker-7.1.0/docker/api` | 14 | 3422.76 | 37.47% | 9.19% |
| `docker-7.1.0/docker/types` | 8 | 3009.62 | 46.25% | 1.41% |
| `docker-7.1.0/docker/utils` | 10 | 1528.44 | 47.31% | 10.0% |
| `docker-7.1.0/docker/models` | 12 | 1295.34 | 25.36% | 6.33% |
| `docker-7.1.0/docker` | 8 | 719.46 | 28.08% | 12.41% |
| `docker-7.1.0/docker/transport` | 6 | 584.2 | 47.59% | 0.0% |
| `docker-7.1.0/docker/context` | 4 | 473.06 | 42.12% | 0.0% |
| `docker-7.1.0/docker/credentials` | 5 | 110.74 | 8.93% | 0.0% |
| `docker-7.1.0` | 1 | 1.54 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `docker-7.1.0/docker/utils/ports.py` -> **99.9624%** Exposure
- `docker-7.1.0/docker/errors.py` -> **99.3054%** Exposure
- `docker-7.1.0/docker/api/exec_api.py` -> **77.73%** Exposure
- `docker-7.1.0/docker/models/swarm.py` -> **52.1538%** Exposure
- `docker-7.1.0/docker/api/swarm.py` -> **36.5413%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docker-7.1.0/docker/api/build.py` -> **100.0%** Exposure
- `docker-7.1.0/docker/api/config.py` -> **100.0%** Exposure
- `docker-7.1.0/docker/api/container.py` -> **100.0%** Exposure
- `docker-7.1.0/docker/api/daemon.py` -> **100.0%** Exposure
- `docker-7.1.0/docker/api/exec_api.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `docker-7.1.0/docker/errors.py` -> **0** Orphaned Functions | **4** Duplicates
- `docker-7.1.0/docker/utils/ports.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `119` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `docker-7.1.0/docker/types/containers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.384)
- **Top Global Matches:** file_cluster_4: 8.384, file_cluster_12: 9.741, file_cluster_15: 11.408
- **Magnitude:** 1727.12 | **LOC:** 791 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 8.96; role: Transceiver (Middle-Tier)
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
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.96
  * `Betweenness (structural):` 0.004304 | `Closeness (structural):` 0.107463
  * `Imports (Out-Degree: 4):` ..errors, ..utils.utils, .base, .healthcheck
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/types/services.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.223)
- **Top Global Matches:** file_cluster_4: 7.223, file_cluster_12: 10.826, file_cluster_6: 11.5
- **Magnitude:** 892.82 | **LOC:** 868 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 9.864; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%), Connectivity (formerly Api Exposure) (50.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 189.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 67.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 22.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 108 instances
* *State Mutation (weighted view):* 349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 133`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.864
  * `Betweenness (structural):` 0.003664 | `Closeness (structural):` 0.105127
  * `Imports (Out-Degree: 5):` ..constants, ..errors, ..utils
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/container.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.955)
- **Top Global Matches:** file_cluster_12: 6.955, file_cluster_4: 8.259, file_cluster_15: 8.29
- **Magnitude:** 721.9 | **LOC:** 1349 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 6.675; role: Pure Consumer (Orchestrator)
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
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.006223 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 9):` ..constants, ..errors, ..types, ..utils, datetime
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/utils/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.013)
- **Top Global Matches:** file_cluster_4: 7.013, file_cluster_12: 10.658, file_cluster_6: 11.409
- **Magnitude:** 590.48 | **LOC:** 518 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **14**; blast radius 61.523; role: Pure Producer (Foundation)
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
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 61.523
  * `Betweenness (structural):` 0.015353 | `Closeness (structural):` 0.371506
  * `Imports (Out-Degree: 3):` ..constants, ..errors, ..tls, base64, collections, datetime, functools, itertools...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/service.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.774)
- **Top Global Matches:** file_cluster_6: 6.774, file_cluster_4: 12.264, file_cluster_8: 14.123
- **Magnitude:** 497.18 | **LOC:** 487 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 6.675; role: Pure Consumer (Orchestrator)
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
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.002163 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 7):` ..auth, ..errors, ..types, ..utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/build.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.325)
- **Top Global Matches:** file_cluster_8: 9.325, file_cluster_6: 11.529, file_cluster_4: 19.562
- **Magnitude:** 485.92 | **LOC:** 383 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 6.675; role: Pure Consumer (Orchestrator)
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
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.000905 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 7):` ..auth, ..constants, ..errors, ..utils, json, logging, os, random
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/models/containers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.474)
- **Top Global Matches:** file_cluster_4: 6.474, file_cluster_12: 8.287, file_cluster_15: 8.319
- **Magnitude:** 424.92 | **LOC:** 1198 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 7.489; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.6%), Connectivity (formerly Api Exposure) (61.1%)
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
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.489
  * `Betweenness (structural):` 0.0048 | `Closeness (structural):` 0.033582
  * `Imports (Out-Degree: 10):` ..api, ..constants, ..errors, ..types, ..utils, .images, .resource, collections...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.812)
- **Top Global Matches:** file_cluster_16: 7.812, file_cluster_12: 7.901, file_cluster_4: 9.009
- **Magnitude:** 407.26 | **LOC:** 533 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **29**; blast radius 23.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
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
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.017
  * `Betweenness (structural):` 0.085405 | `Closeness (structural):` 0.082919
  * `Imports (Out-Degree: 28):` ..auth, ..constants, ..errors, ..tls, ..transport, ..utils, ..utils.json_stream, ..utils.proxy...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/image.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.75)
- **Top Global Matches:** file_cluster_12: 5.75, file_cluster_15: 7.89, file_cluster_16: 8.902
- **Magnitude:** 374.66 | **LOC:** 602 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 6.675; role: Pure Consumer (Orchestrator)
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
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 6):` ..auth, ..constants, ..errors, ..utils, logging, os
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/utils/build.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.869)
- **Top Global Matches:** file_cluster_12: 6.869, file_cluster_15: 7.165, file_cluster_16: 8.954
- **Magnitude:** 337.06 | **LOC:** 261 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 17.907; role: Transceiver (Middle-Tier)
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
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.907
  * `Betweenness (structural):` 0.008706 | `Closeness (structural):` 0.213009
  * `Imports (Out-Degree: 2):` ..constants, .fnmatch, io, os, re, tarfile, tempfile
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/auth.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.257)
- **Top Global Matches:** file_cluster_12: 6.257, file_cluster_7: 8.862, file_cluster_5: 9.172
- **Magnitude:** 314.6 | **LOC:** 379 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 11.606; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%), Connectivity (formerly Api Exposure) (61.1%)
- **Documentation Coverage:** 82.9787% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_config` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* """ Loads authentication data from a Docker configuration file in the given root directory or if con...
  * `resolve_authconfig` **(Compute Cores)** (Impact: 17.3)
    * *Intent:* """ Returns the authentication data from the given auth configuration for a specific registry. As wi...
  * `parse_auth` **(Many-Argument Workhorses)** (Impact: 14.9)
    * *Intent:* """ Parses authentication entries Args: entries: Dict of authentication entries. raise_on_error: If ...
  * `_resolve_authconfig_credstore` **(Stateful Encapsulated Methods)** (Impact: 11.3)
  * `get_config_header` **(Compute Cores)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 55`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 23`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.606
  * `Betweenness (structural):` 0.019392 | `Closeness (structural):` 0.112379
  * `Imports (Out-Degree: 5):` .credentials, .errors, .utils, base64, json, logging
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/models/images.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.095)
- **Top Global Matches:** file_cluster_12: 6.095, file_cluster_15: 7.461, file_cluster_13: 8.96
- **Magnitude:** 268.84 | **LOC:** 506 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 7.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%), Connectivity (formerly Api Exposure) (66.6%)
- **Documentation Coverage:** 34.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pull` **(Many-Argument Workhorses)** (Impact: 20.2)
    * *Intent:* """ Pull an image of the given name and return it. Similar to the ``docker pull`` command. If ``tag`...
  * `build` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* """ Build an image and return it. Similar to the ``docker build`` command. Either ``path`` or ``file...
  * `has_platform` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* """ Check whether the given platform identifier is available for this digest. Args: platform (str or...
  * `save` **(Many-Argument Workhorses)** (Impact: 12.1)
    * *Intent:* """ Get a tarball of an image. Similar to the ``docker save`` command. Args: chunk_size (int): The g...
  * `load` **(Compute Cores)** (Impact: 11.9)
    * *Intent:* """ Load an image that was previously saved using :py:meth:`~docker.models.images.Image.save` (or ``...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.038
  * `Betweenness (structural):` 0.000638 | `Closeness (structural):` 0.039801
  * `Imports (Out-Degree: 7):` ..api, ..constants, ..errors, ..utils, ..utils.json_stream, .resource, itertools, re...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/context/context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.46)
- **Top Global Matches:** file_cluster_12: 6.46, file_cluster_7: 8.333, file_cluster_5: 9.164
- **Magnitude:** 266.0 | **LOC:** 250 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 11.484; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Complexity Load (formerly Cognitive Load) (80.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.3)
  * `_load_certs` **(Stateful Encapsulated Methods)** (Impact: 15.4)
  * `save` **(Compute Cores)** (Impact: 9.8)
  * `set_endpoint` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `_load_meta` **(Stateful Encapsulated Methods)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 54`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 17`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.484
  * `Betweenness (structural):` 0.001809 | `Closeness (structural):` 0.033582
  * `Imports (Out-Degree: 3):` .config, docker.errors, docker.tls, json, os, shutil
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/transport/sshconn.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.777)
- **Top Global Matches:** file_cluster_15: 5.777, file_cluster_16: 6.025, file_cluster_11: 7.492
- **Magnitude:** 242.86 | **LOC:** 251 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 8.697; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%), Complexity Load (formerly Cognitive Load) (65.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_create_paramiko_client` **(Stateful Encapsulated Methods)** (Impact: 17.1)
  * `get_connection` **(Many-Argument Workhorses)** (Impact: 11.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `connect` **(Compute Cores)** (Impact: 8.3)
  * `_get_conn` **(Stateful Encapsulated Methods)** (Impact: 6.1)
    * *Intent:* # When re-using connections, urllib3 calls fileno() on our # SSH channel instance, quickly overloadi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 53`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 14`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.697
  * `Betweenness (structural):` 0.001432 | `Closeness (structural):` 0.078825
  * `Imports (Out-Degree: 2):` ..constants, .basehttpadapter, logging, os, paramiko, queue, requests.adapters, signal...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/transport/npipesocket.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.854)
- **Top Global Matches:** file_cluster_15: 6.854, file_cluster_13: 7.046, file_cluster_16: 7.329
- **Magnitude:** 200.36 | **LOC:** 231 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 13.997; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.1%), Connectivity (formerly Api Exposure) (64.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recv_into` **(Defensive Guards)** (Impact: 9.1)
  * `settimeout` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `makefile` **(Compute Cores)** (Impact: 8.3)
  * `connect` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `send` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.997
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.091418
  * `Imports (Out-Degree: 0):` functools, io, pywintypes, time, win32api, win32event, win32file, win32pipe
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/models/services.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.064)
- **Top Global Matches:** file_cluster_12: 6.064, file_cluster_7: 8.077, file_cluster_5: 8.938
- **Magnitude:** 197.96 | **LOC:** 391 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 6.401; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%), Connectivity (formerly Api Exposure) (50.1%)
- **Documentation Coverage:** 4.3478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_create_service_kwargs` **(Stateful Encapsulated Methods)** (Impact: 26.7)
    * *Intent:* # Copy over things which can be copied directly create_kwargs = {} for key in copy.copy(kwargs): if ...
  * `update` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* """ Update a service's configuration. Similar to the ``docker service update`` command. Takes the sa...
  * `create` **(Many-Argument Workhorses)** (Impact: 5.7)
    * *Intent:* """ Create a service. Similar to the ``docker service create`` command. Args: image (str): The image...
  * `list` **(Type Conversions)** (Impact: 4.6)
    * *Intent:* """ List services. Args: filters (dict): Filters to process on the nodes list. Valid filters: ``id``...
  * `tasks` **(Compute Cores)** (Impact: 4.5)
    * *Intent:* """ List the tasks in this service. Args: filters (dict): A map of filters to process on the tasks l...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.401
  * `Betweenness (structural):` 0.001112 | `Closeness (structural):` 0.0199
  * `Imports (Out-Degree: 4):` .resource, copy, docker.errors, docker.types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/swarm.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.379)
- **Top Global Matches:** file_cluster_13: 7.379, file_cluster_15: 7.578, file_cluster_12: 7.714
- **Magnitude:** 192.28 | **LOC:** 463 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 6.675; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%), Connectivity (formerly Api Exposure) (52.4%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_swarm` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `join_swarm` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `update_swarm` **(Many-Argument Workhorses)** (Impact: 10.1)
  * `leave_swarm` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* """ Leave a swarm. Args: force (bool): Leave the swarm even if this node is a manager. Default: ``Fa...
  * `unlock_swarm` **(Many-Argument Workhorses)** (Impact: 8.6)
    * *Intent:* """ Unlock a locked swarm. Args: key (string): The unlock key as provided by :py:meth:`get_unlock_ke...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 34`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.002352 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 7):` ..constants, ..errors, ..types, ..utils, http.client, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/network.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.187)
- **Top Global Matches:** file_cluster_6: 8.187, file_cluster_4: 9.679, file_cluster_12: 15.387
- **Magnitude:** 188.5 | **LOC:** 278 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 6.675; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_network` **(Many-Argument Workhorses)** (Impact: 63.3)
  * `inspect_network` **(Many-Argument Workhorses)** (Impact: 12.4)
    * *Intent:* """ Get detailed information about a network. Args: net_id (str): ID of network verbose (bool): Show...
  * `networks` **(Many-Argument Workhorses)** (Impact: 10.5)
    * *Intent:* """ List networks. Similar to the ``docker network ls`` command. Args: names (:py:class:`list`): Lis...
  * `disconnect_container_from_network` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `connect_container_to_network` **(Many-Argument Workhorses)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 4):` ..errors, ..utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/errors.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.596)
- **Top Global Matches:** file_cluster_15: 4.596, file_cluster_11: 7.319, file_cluster_13: 7.319
- **Magnitude:** 166.48 | **LOC:** 210 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **1**; blast radius 109.587; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.3%), Connectivity (formerly Api Exposure) (98.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_api_error_from_http_exception` **(Defensive Guards)** (Impact: 10.8)
    * *Intent:* """ Create a suitable APIError from requests.exceptions.HTTPError. """
  * `create_unexpected_kwargs_error` **(Compute Cores)** (Impact: 7.4)
  * `__str__` **(Compute Cores)** (Impact: 6.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.9)
  * `status_code` **(Annotated & Test Methods)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* State Mutation `state_mutation: 33`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 109.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.438806
  * `Imports (Out-Degree: 0):` requests
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/plugin.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.605)
- **Top Global Matches:** file_cluster_12: 6.605, file_cluster_7: 8.058, file_cluster_5: 9.162
- **Magnitude:** 155.46 | **LOC:** 262 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 6.675; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.2%), Connectivity (formerly Api Exposure) (52.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pull_plugin` **(Many-Argument Workhorses)** (Impact: 8.5)
    * *Intent:* """ Pull and install a plugin. After the plugin is installed, it can be enabled using :py:meth:`~ena...
  * `configure_plugin` **(Defensive Guards)** (Impact: 7.0)
    * *Intent:* """ Configure a plugin. Args: name (string): The name of the plugin. The ``:latest`` tag is optional...
  * `upgrade_plugin` **(Many-Argument Workhorses)** (Impact: 6.1)
    * *Intent:* """ Upgrade an installed plugin. Args: name (string): Name of the plugin to upgrade. The ``:latest``...
  * `plugin_privileges` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* """ Retrieve list of privileges to be granted to a plugin. Args: name (string): Name of the remote p...
  * `push_plugin` **(Compute Cores)** (Impact: 4.5)
    * *Intent:* """ Push a plugin to the registry. Args: name (string): Name of the plugin to upload. The ``:latest`...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 42`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.000905 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 4):` ..auth, ..utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/types/swarm.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.052)
- **Top Global Matches:** file_cluster_3: 7.052, file_cluster_8: 20.588, file_cluster_6: 33.395
- **Magnitude:** 153.52 | **LOC:** 120 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 8.504; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.9%), Complexity Load (formerly Cognitive Load) (55.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 100.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.504
  * `Betweenness (structural):` 0.000384 | `Closeness (structural):` 0.09869
  * `Imports (Out-Degree: 3):` ..errors, ..utils
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/utils/socket.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.689)
- **Top Global Matches:** file_cluster_12: 7.689, file_cluster_9: 7.953, file_cluster_15: 8.084
- **Magnitude:** 140.46 | **LOC:** 188 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 6.675; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%), Connectivity (formerly Api Exposure) (59.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Defensive Guards)** (Impact: 19.0)
    * *Intent:* """ Reads at most n bytes from socket """
  * `consume_socket_output` **(Compute Cores)** (Impact: 17.3)
    * *Intent:* """ Iterate through frames read from the socket and return the result. Args: demux (bool): If False,...
  * `frames_iter_no_tty` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* """ Returns a generator of data read from the socket when the tty setting is not enabled. """
  * `frames_iter` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* """ Return a generator of frames read from socket. A frame is a tuple where the first item is the st...
  * `demux_adaptor` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* """ Utility to demultiplex stdout and stderr when reading frames from the socket. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 22`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 9`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 2):` ..transport, errno, os, select, socket, struct
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/utils/fnmatch.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.57)
- **Top Global Matches:** file_cluster_8: 9.57, file_cluster_6: 10.586, file_cluster_4: 18.228
- **Magnitude:** 130.38 | **LOC:** 116 | **CtrlFlow:** 39.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 13.587; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.1%), Complexity Load (formerly Cognitive Load) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `translate` **(Compute Cores)** (Impact: 35.2)
    * *Intent:* """Translate a shell PATTERN to a regular expression. There is no way to quote meta-characters. """
  * `fnmatchcase` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* """Test whether FILENAME matches PATTERN, including case. This is a version of fnmatch() which doesn...
  * `fnmatch` **(Parameter Forwarders)** (Impact: 2.7)
    * *Intent:* """Test whether FILENAME matches PATTERN. Patterns are Unix shell style: * matches everything ? matc...
  * `_purge` **(Encapsulated Accessors)** (Impact: 1.1)
    * *Intent:* """Clear the pattern cache"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.157617
  * `Imports (Out-Degree: 0):` re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/api/exec_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.953)
- **Top Global Matches:** file_cluster_9: 7.953, file_cluster_12: 8.375, file_cluster_15: 9.565
- **Magnitude:** 122.2 | **LOC:** 177 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 6.675; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (77.7%), Guard Balance (formerly Safety Score) (69.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exec_create` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `exec_start` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `exec_resize` **(Many-Argument Workhorses)** (Impact: 5.3)
    * *Intent:* """ Resize the tty session used by the specified exec command. Args: exec_id (str): ID of the exec i...
  * `exec_inspect` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* """ Return low-level information about an exec command. Args: exec_id (str): ID of the exec instance...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.675
  * `Betweenness (structural):` 0.00121 | `Closeness (structural):` 0.062275
  * `Imports (Out-Degree: 6):` ..errors, ..types, ..utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docker-7.1.0/docker/context/api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.757)
- **Top Global Matches:** file_cluster_12: 6.757, file_cluster_15: 9.158, file_cluster_7: 9.212
- **Magnitude:** 113.88 | **LOC:** 207 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 8.949; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.4%), Connectivity (formerly Api Exposure) (59.3%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_context` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `remove_context` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* """Remove a context. Similar to the ``docker context rm`` command. Args: name (str): The name of the...
  * `contexts` **(Defensive Guards)** (Impact: 8.3)
    * *Intent:* """Context list. Returns: (Context): List of context objects. Raises: :py:class:`docker.errors.APIEr...
  * `inspect_context` **(Compute Cores)** (Impact: 8.3)
    * *Intent:* """Remove a context. Similar to the ``docker context inspect`` command. Args: name (str): The name o...
  * `get_context` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* """Retrieves a context object. Args: name (str): The name of the context Example: >>> from docker.co...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.949
  * `Betweenness (structural):` 0.001357 | `Closeness (structural):` 0.0199
  * `Imports (Out-Degree: 3):` .config, .context, docker, json, os
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `docker-7.1.0/docker/api/client.py` (PYTHON) | Magnitude: 407.26 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 338), Structural Keywords (return/def/void/export) (structural_boundaries: 138), Variable Declarations (core_var_decl: 70), snake_case Names (design_snake_case: 70)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `docker-7.1.0/docker/api/client.py` -> **Severity: 8.54** (Bridge: 0.0854 * Flux: 99.9999%)
- `docker-7.1.0/docker/constants.py` -> **Severity: 1.99** (Bridge: 0.0199 * Flux: 99.9997%)
- `docker-7.1.0/docker/auth.py` -> **Severity: 1.939** (Bridge: 0.0194 * Flux: 100.0%)
- `docker-7.1.0/docker/utils/utils.py` -> **Severity: 1.535** (Bridge: 0.0154 * Flux: 100.0%)
- `docker-7.1.0/docker/client.py` -> **Severity: 0.875** (Bridge: 0.0088 * Flux: 99.9682%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `docker-7.1.0/docker/errors.py` -> **Severity: 31.068** (Embedded: 0.4388 * Error Risk: 70.8005%)
- `docker-7.1.0/docker/utils/utils.py` -> **Severity: 29.281** (Embedded: 0.3715 * Error Risk: 78.8159%)
- `docker-7.1.0/docker/constants.py` -> **Severity: 23.895** (Embedded: 0.3778 * Error Risk: 63.2477%)
- `docker-7.1.0/docker/utils/build.py` -> **Severity: 17.821** (Embedded: 0.213 * Error Risk: 83.6648%)
- `docker-7.1.0/docker/tls.py` -> **Severity: 17.146** (Embedded: 0.2694 * Error Risk: 63.6453%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `docker-7.1.0/docker/errors.py` -> **Severity: 10146.945** (Blast Radius: 109.587 * Doc Risk: 92.5926%)
- `docker-7.1.0/docker/utils/utils.py` -> **Severity: 5398.957** (Blast Radius: 61.523 * Doc Risk: 87.7551%)
- `docker-7.1.0/docker/utils/decorators.py` -> **Severity: 3151.8** (Blast Radius: 31.518 * Doc Risk: 100.0%)
- `docker-7.1.0/docker/models/resource.py` -> **Severity: 1907.536** (Blast Radius: 28.052 * Doc Risk: 68.0%)
- `docker-7.1.0/docker/utils/build.py` -> **Severity: 1671.319** (Blast Radius: 17.907 * Doc Risk: 93.3333%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 279 literal sites + 25 sites through wrappers = 304

- `raise_version_error` (function, panics_and_aborts, primitive): 24 call sites in 1 files -- `docker-7.1.0/docker/api/service.py`
- `_raise_invalid_port` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `docker-7.1.0/docker/utils/ports.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1810 call pairs -- scoped 35.1%, unique 0.0%, ambiguous 29.3%, external 35.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1810 | 35.1% | 0.0% | 29.3% | 35.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 55 source files by call graph, 0 headers by include count, 13 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `docker-7.1.0/docker/utils/utils.py` | 23 | 56 | 68 |
| `docker-7.1.0/docker/utils/decorators.py` | 14 | 0 | 0 |
| `docker-7.1.0/docker/api/client.py` | 13 | 103 | 170 |
| `docker-7.1.0/docker/models/swarm.py` | 13 | 27 | 28 |
| `docker-7.1.0/docker/models/resource.py` | 9 (+1 possible) | 20 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| requests | 6 | 8 | 0 |
| urllib3 | 4 | 7 | 0 |
| paramiko | 1 | 1 | 0 |
| pywintypes | 1 | 1 | 0 |
| websocket | 1 | 1 | 0 |
| win32api | 1 | 1 | 0 |
| win32event | 1 | 1 | 0 |
| win32file | 1 | 1 | 0 |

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
