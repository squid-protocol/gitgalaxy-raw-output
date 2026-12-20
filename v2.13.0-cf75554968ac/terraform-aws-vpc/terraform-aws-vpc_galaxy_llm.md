# ARCHITECTURAL_BRIEF: terraform-aws-vpc
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/terraform-aws-modules/terraform-aws-vpc.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 103 analyzed artifact(s), 10703 LOC.
- **Load-bearing artifact:** `main.tf` -- 14 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `.github/workflows/pre-commit.yml` -- pulls in 5 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `main.tf` at magnitude 395.82 (structural weight, not risk).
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
| Total Artifacts | 111 |
| Analyzed Artifacts (Scanned) | 103 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 8 |
| Total LOC | 10703 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.8% |
| Dominant Lang | HCL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2976 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1289 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| HCL | 77 | 10447 | 74.8% |
| MARKDOWN | 21 | 0 | 20.4% |
| YAML | 5 | 256 | 4.9% |

## 4.1 SOURCE ENCODINGS
All 103 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 41%, Interface Declarations Files 27%, Large Core Modules 26%, Large Core Modules (2) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 82 | 79.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 21 | 20.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 8*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 2x Excluded (ignored directory: docs), 1x Excluded (Lexical Monotony: High structural repetition detected in 2033 LOC)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 7.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 50.5 | 3.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 7.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 3.5 | 0.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 18.0 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 16.8 | 0.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.3 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 30.4 | 50.0 | 50.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 0 | 0 | 0 | - |
| cleanup | 2 | 2 | 0 | `.github/workflows/pre-commit.yml` |
| guards | 409 | 10 | 0 | `wrappers/main.tf` |
| danger | 4 | 3 | 0 | `modules/flow-log/variables.tf` |
| concurrency | 1 | 1 | 0 | `.github/workflows/pre-commit.yml` |
| connectivity | 35 | 7 | 0 | `modules/flow-log/main.tf` |
| io | 42 | 15 | 2 | `.github/workflows/pre-commit.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 4 | 2 | 0 | `modules/vpc-endpoints/main.tf` |
| time | 0 | 0 | 0 | - |
| serialization | 1 | 1 | 0 | `examples/flow-log/main.tf` |
| regex | 14 | 3 | 0 | `main.tf` |
| events | 6 | 4 | 0 | `.github/workflows/lock.yml` |
| tests | 0 | 0 | 0 | - |
| docs | 1616 | 35 | 103 | `variables.tf` |
| debt | 14 | 4 | 0 | `.github/workflows/pre-commit.yml` |
| mutation | 6014 | 67 | 206 | `variables.tf` |
| dead_code | 58 | 41 | 2 | `examples/ipam/main.tf` |
| credential | 2 | 1 | 0 | `examples/flow-log/main.tf` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `.github/workflows/pre-commit.yml` (Hits: 15)
- `examples/block-public-access/main.tf` (Hits: 2)
- `examples/complete/main.tf` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **main.tf** (`main.tf`) — 14 inbound connections
2. **outputs.tf** (`outputs.tf`) — 14 inbound connections
3. **variables.tf** (`variables.tf`) — 14 inbound connections
4. **versions.tf** (`versions.tf`) — 14 inbound connections
5. **vpc-flow-logs.tf** (`vpc-flow-logs.tf`) — 14 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **pre-commit.yml** (`.github/workflows/pre-commit.yml`) — 5 outbound dependencies
2. **main.tf** (`examples/flow-log/main.tf`) — 5 outbound dependencies
3. **release.yml** (`.github/workflows/release.yml`) — 3 outbound dependencies
4. **main.tf** (`examples/complete/main.tf`) — 3 outbound dependencies
5. **contributing.md** (`.github/contributing.md`) — 1 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `data` **(I/O & Config Routines)** (@ `modules/flow-log/main.tf`) -> Impact: **23.4** | LOC: 89
- `data` **(I/O & Config Routines)** (@ `modules/flow-log/main.tf`) -> Impact: **19.8** | LOC: 96
- `resource` **(Defensive Guards)** (@ `modules/vpc-endpoints/main.tf`) -> Impact: **11.4** | LOC: 49
- `module` **(I/O & Config Routines)** (@ `examples/complete/main.tf`) -> Impact: **11.0** | LOC: 159
  * *Intent:* ################################################################################ # VPC Module ########################################################...
- `module` **(I/O & Config Routines)** (@ `examples/ipv6-dualstack/main.tf`) -> Impact: **10.8** | LOC: 75
  * *Intent:* ################################################################################ # VPC Module ########################################################...
- `module` **(I/O & Config Routines)** (@ `examples/network-acls/main.tf`) -> Impact: **10.3** | LOC: 66
  * *Intent:* ################################################################################ # VPC Module ########################################################...
- `resource` **(I/O & Config Routines)** (@ `modules/flow-log/main.tf`) -> Impact: **9.8** | LOC: 35
  * *Intent:* ################################################################################ # Flow Log ##########################################################...
- `resource` **(I/O & Config Routines)** (@ `main.tf`) -> Impact: **9.5** | LOC: 30
- `resource` **(I/O & Config Routines)** (@ `main.tf`) -> Impact: **9.4** | LOC: 29
- `resource` **(I/O & Config Routines)** (@ `main.tf`) -> Impact: **9.4** | LOC: 28

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 6 | 945.5 | 23.24% | 11.91% |
| `examples/complete` | 5 | 185.82 | 1.17% | 0.0% |
| `examples/network-acls` | 5 | 167.56 | 1.09% | 0.0% |
| `examples/ipv6-dualstack` | 5 | 164.52 | 1.42% | 0.0% |
| `examples/block-public-access` | 5 | 163.74 | 1.06% | 0.0% |
| `examples/ipam` | 5 | 163.28 | 0.0% | 0.0% |
| `modules/flow-log` | 5 | 163.16 | 10.8% | 7.55% |
| `examples/outpost` | 5 | 162.06 | 1.02% | 0.0% |
| `examples/separate-route-tables` | 5 | 161.14 | 1.78% | 0.0% |
| `examples/secondary-cidr-blocks` | 5 | 159.0 | 1.45% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/stale-actions.yaml` -> **99.593%** Exposure
- `.github/workflows/pr-title.yml` -> **37.7541%** Exposure
- `modules/flow-log/versions.tf` -> **37.7541%** Exposure
- `modules/vpc-endpoints/versions.tf` -> **37.7541%** Exposure
- `versions.tf` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/workflows/pr-title.yml` -> **16.7982%** Exposure
- `.github/workflows/release.yml` -> **16.7982%** Exposure
- `.github/workflows/pre-commit.yml` -> **10.7521%** Exposure
- `modules/vpc-endpoints/main.tf` -> **10.2965%** Exposure
- `main.tf` -> **8.7309%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `examples/flow-log/main.tf` -> **3** Orphaned Functions | **0** Duplicates
- `examples/manage-default-vpc/main.tf` -> **3** Orphaned Functions | **0** Duplicates
- `examples/block-public-access/main.tf` -> **2** Orphaned Functions | **0** Duplicates
- `examples/complete/main.tf` -> **2** Orphaned Functions | **0** Duplicates
- `examples/ipam/main.tf` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `15` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `main.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.033)
- **Top Global Matches:** file_cluster_11: 8.033, file_cluster_2: 8.323, file_cluster_15: 8.416
- **Magnitude:** 395.82 | **LOC:** 1544 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); blast radius 27.493; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resource` **(I/O & Config Routines)** (Impact: 9.5)
  * `resource` **(I/O & Config Routines)** (Impact: 9.4)
  * `resource` **(I/O & Config Routines)** (Impact: 9.4)
  * `resource` **(I/O & Config Routines)** (Impact: 9.4)
  * `resource` **(I/O & Config Routines)** (Impact: 9.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 215`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 74`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.493
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.137255
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `variables.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 4.368)
- **Top Global Matches:** file_cluster_11: 4.368, file_cluster_2: 5.584, file_cluster_15: 6.963
- **Magnitude:** 320.18 | **LOC:** 1692 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); blast radius 27.493; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (8.1%)
- **Documentation Coverage:** 9.4937% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `variable` **(I/O & Config Routines)** (Impact: 2.0)
  * `variable` **(I/O & Config Routines)** (Impact: 2.0)
  * `variable` **(I/O & Config Routines)** (Impact: 1.7)
  * `variable` **(I/O & Config Routines)** (Impact: 1.7)
  * `variable` **(I/O & Config Routines)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 237`, Function Declarations `func_start: 237`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 237`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.493
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.137255
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.043)
- **Top Global Matches:** file_cluster_11: 7.043, file_cluster_15: 8.208, file_cluster_2: 8.364
- **Magnitude:** 160.62 | **LOC:** 670 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); blast radius 27.493; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.7%), Debt Markers (formerly Tech Debt) (9.2%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 7.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 3.2)
  * `output` **(Interface Declarations)** (Impact: 2.2)
  * `output` **(Interface Declarations)** (Impact: 2.2)
  * `output` **(Interface Declarations)** (Impact: 2.2)
  * `output` **(Interface Declarations)** (Impact: 2.2)
    * *Intent:* ################################################################################ # Customer Gateway ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Function Declarations `func_start: 120`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 119`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.493
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.137255
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `examples/block-public-access/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.932)
- **Top Global Matches:** file_cluster_11: 3.932, file_cluster_2: 5.436, file_cluster_17: 6.728
- **Magnitude:** 138.24 | **LOC:** 541 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.463% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Function Declarations `func_start: 108`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 108`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/complete/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.929)
- **Top Global Matches:** file_cluster_11: 3.929, file_cluster_2: 5.433, file_cluster_17: 6.726
- **Magnitude:** 135.68 | **LOC:** 531 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4717% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Function Declarations `func_start: 106`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 106`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/ipam/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/ipv6-dualstack/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/ipv6-only/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/manage-default-vpc/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/network-acls/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/outpost/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/secondary-cidr-blocks/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/separate-route-tables/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/simple/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.925)
- **Top Global Matches:** file_cluster_11: 3.925, file_cluster_2: 5.43, file_cluster_17: 6.724
- **Magnitude:** 131.84 | **LOC:** 515 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Function Declarations `func_start: 103`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 103`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `modules/flow-log/main.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.275)
- **Top Global Matches:** file_cluster_4: 8.275, file_cluster_15: 11.582, file_cluster_11: 11.899
- **Magnitude:** 98.64 | **LOC:** 343 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 11.128; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `data` **(I/O & Config Routines)** (Impact: 23.4)
  * `data` **(I/O & Config Routines)** (Impact: 19.8)
  * `resource` **(I/O & Config Routines)** (Impact: 9.8)
    * *Intent:* ################################################################################ # Flow Log ########...
  * `locals` **(I/O & Config Routines)** (Impact: 7.7)
    * *Intent:* ################################################################################ # CloudWatch Log Gr...
  * `resource` **(I/O & Config Routines)** (Impact: 5.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.128
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.019608
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `vpc-flow-logs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.383)
- **Top Global Matches:** file_cluster_15: 8.383, file_cluster_11: 8.508, file_cluster_2: 8.71
- **Magnitude:** 51.3 | **LOC:** 163 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); blast radius 27.493; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.0%), Debt Markers (formerly Tech Debt) (16.4%), Test Surface (formerly Verification) (2.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resource` **(I/O & Config Routines)** (Impact: 6.3)
    * *Intent:* ################################################################################ # Flow Log ########...
  * `locals` **(Defensive Guards)** (Impact: 5.7)
  * `resource` **(I/O & Config Routines)** (Impact: 5.6)
  * `resource` **(I/O & Config Routines)** (Impact: 5.4)
  * `data` **(I/O & Config Routines)** (Impact: 5.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.493
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.137255
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `modules/flow-log/variables.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 4.116)
- **Top Global Matches:** file_cluster_11: 4.116, file_cluster_2: 5.379, file_cluster_15: 6.847
- **Magnitude:** 50.78 | **LOC:** 278 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 11.128; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 9.4595% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `variable` **(I/O & Config Routines)** (Impact: 2.0)
  * `variable` **(I/O & Config Routines)** (Impact: 2.0)
  * `variable` **(I/O & Config Routines)** (Impact: 1.4)
  * `variable` **(Interface Declarations)** (Impact: 1.2)
  * `variable` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Function Declarations `func_start: 37`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.128
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.019608
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `examples/flow-log/main.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.75)
- **Top Global Matches:** file_cluster_11: 6.75, file_cluster_2: 7.206, file_cluster_17: 7.568
- **Magnitude:** 40.98 | **LOC:** 358 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 8.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `module` **(I/O & Config Routines)** (Impact: 3.6)
    * *Intent:* ################################################################################ # Supporting Resour...
  * `module` **(I/O & Config Routines)** (Impact: 3.5)
    * *Intent:* ################################################################################ # VPC Module Flow L...
  * `module` **(I/O & Config Routines)** (Impact: 3.0)
    * *Intent:* # Delivering to S3 is what makes the Parquet and partitioning options meaningful
  * `module` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # Pointing at a log group and role created elsewhere, rather than having the module make them
  * `module` **(I/O & Config Routines)** (Impact: 2.0)
    * *Intent:* ################################################################################ # Flow Log ########...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 14`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` .., flow-log, log-group, iam-role, aws
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/complete/main.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.522)
- **Top Global Matches:** file_cluster_11: 6.522, file_cluster_2: 7.118, file_cluster_17: 7.603
- **Magnitude:** 34.6 | **LOC:** 376 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 8.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `module` **(I/O & Config Routines)** (Impact: 11.0)
    * *Intent:* ################################################################################ # VPC Module ######...
  * `module` **(I/O & Config Routines)** (Impact: 3.5)
    * *Intent:* ################################################################################ # VPC Endpoints Mod...
  * `module` **(I/O & Config Routines)** (Impact: 2.0)
    * *Intent:* # A fixed security group name rather than a prefix, plus an existing group attached # alongside the ...
  * `data` **(I/O & Config Routines)** (Impact: 2.0)
    * *Intent:* ################################################################################ # Supporting Resour...
  * `data` **(I/O & Config Routines)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` .., vpc-endpoints, aws
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `modules/vpc-endpoints/main.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.181)
- **Top Global Matches:** file_cluster_15: 9.181, file_cluster_2: 9.319, file_cluster_16: 9.691
- **Magnitude:** 32.1 | **LOC:** 122 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 11.128; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (76.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (21.7%), Debt Markers (formerly Tech Debt) (21.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resource` **(Defensive Guards)** (Impact: 11.4)
  * `resource` **(Defensive Guards)** (Impact: 5.0)
  * `data` **(Defensive Guards)** (Impact: 4.8)
  * `locals` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* ################################################################################ # Endpoint(s) #####...
  * `resource` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* ################################################################################ # Security Group ##...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.128
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.019608
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `examples/issues/outputs.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.745)
- **Top Global Matches:** file_cluster_11: 3.745, file_cluster_2: 5.305, file_cluster_17: 6.627
- **Magnitude:** 23.04 | **LOC:** 111 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 8.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `output` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* ################################################################################ # Issue 44 ########...
  * `output` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* # Subnets
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
  * `output` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Function Declarations `func_start: 18`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/network-acls/main.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.327)
- **Top Global Matches:** file_cluster_11: 6.327, file_cluster_2: 6.939, file_cluster_15: 7.606
- **Magnitude:** 20.32 | **LOC:** 266 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `module` **(I/O & Config Routines)** (Impact: 10.3)
    * *Intent:* ################################################################################ # VPC Module ######...
  * `locals` **(I/O & Config Routines)** (Impact: 2.0)
  * `module` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* ################################################################################ # Disabled ########...
  * `provider` **(Interface Declarations)** (Impact: 1.1)
  * `data` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ..
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `modules/vpc-endpoints/variables.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 3.763)
- **Top Global Matches:** file_cluster_11: 3.763, file_cluster_2: 5.237, file_cluster_17: 6.602
- **Magnitude:** 18.2 | **LOC:** 88 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 11.128; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 7.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `variable` **(Interface Declarations)** (Impact: 1.2)
  * `variable` **(Interface Declarations)** (Impact: 1.2)
  * `variable` **(Interface Declarations)** (Impact: 1.2)
  * `variable` **(Interface Declarations)** (Impact: 1.2)
  * `variable` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Function Declarations `func_start: 14`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.128
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.019608
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `examples/ipv6-dualstack/main.tf` (HCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.804)
- **Top Global Matches:** file_cluster_11: 6.804, file_cluster_2: 7.88, file_cluster_15: 7.992
- **Magnitude:** 17.36 | **LOC:** 110 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `module` **(I/O & Config Routines)** (Impact: 10.8)
    * *Intent:* ################################################################################ # VPC Module ######...
  * `locals` **(I/O & Config Routines)** (Impact: 1.6)
  * `module` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* ################################################################################ # Disabled ########...
  * `provider` **(Interface Declarations)** (Impact: 1.1)
  * `data` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ..
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.github/workflows/pr-title.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.831)
- **Top Global Matches:** file_cluster_2: 3.831, file_cluster_17: 4.884, file_cluster_13: 5.839
- **Magnitude:** 16.6 | **LOC:** 53 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.514; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` action-semantic-pull-request@v6.1.1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `vpc-flow-logs.tf` (HCL) | Magnitude: 51.3 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Global State (globals: 71), Variable Declarations (core_var_decl: 68), snake_case Names (design_snake_case: 68)
- `modules/vpc-endpoints/main.tf` (HCL) | Magnitude: 32.1 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Variable Declarations (core_var_decl: 53), snake_case Names (design_snake_case: 53), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `wrappers/vpc-endpoints/main.tf` (HCL) | Magnitude: 3.36 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 16), Global State (globals: 15)
- `wrappers/flow-log/main.tf` (HCL) | Magnitude: 4.32 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 39), Global State (globals: 38)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `main.tf` -> **semantic-release-bot** (100.0% isolated ownership) | Magnitude: 395.82
- `variables.tf` -> **semantic-release-bot** (100.0% isolated ownership) | Magnitude: 320.18
- `outputs.tf` -> **semantic-release-bot** (100.0% isolated ownership) | Magnitude: 160.62
- `examples/block-public-access/outputs.tf` -> **semantic-release-bot** (100.0% isolated ownership) | Magnitude: 138.24
- `examples/complete/outputs.tf` -> **semantic-release-bot** (100.0% isolated ownership) | Magnitude: 135.68

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `main.tf` -> **Severity: 6.744** (Embedded: 0.1373 * Error Risk: 49.1313%)
- `modules/vpc-endpoints/main.tf` -> **Severity: 0.425** (Embedded: 0.0196 * Error Risk: 21.6902%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `main.tf` -> **Severity: 1374.65** (Blast Radius: 27.493 * Doc Risk: 50.0%)
- `versions.tf` -> **Severity: 1374.65** (Blast Radius: 27.493 * Doc Risk: 50.0%)
- `vpc-flow-logs.tf` -> **Severity: 1374.65** (Blast Radius: 27.493 * Doc Risk: 50.0%)
- `modules/flow-log/main.tf` -> **Severity: 556.4** (Blast Radius: 11.128 * Doc Risk: 50.0%)
- `modules/flow-log/versions.tf` -> **Severity: 556.4** (Blast Radius: 11.128 * Doc Risk: 50.0%)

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
