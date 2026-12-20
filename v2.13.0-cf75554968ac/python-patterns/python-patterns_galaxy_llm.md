# ARCHITECTURAL_BRIEF: python-patterns
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/faif/python-patterns.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 81 analyzed artifact(s), 2540 LOC.
- **Load-bearing artifact:** `patterns/behavioral/catalog.py` -- 2 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `README.md` -- pulls in 40 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `patterns/other/graph_search.py` at magnitude 148.68 (structural weight, not risk).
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
| Total Artifacts | 123 |
| Analyzed Artifacts (Scanned) | 81 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 42 |
| Total LOC | 2540 |
| Volatility Index | 0.012 |
| % Scanned of codebase = | 65.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4242 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4237 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 26 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 73 | 2204 | 90.1% |
| YAML | 3 | 269 | 3.7% |
| PLAINTEXT | 2 | 0 | 2.5% |
| MAKEFILE | 1 | 55 | 1.2% |
| MARKDOWN | 1 | 0 | 1.2% |
| SHELL | 1 | 12 | 1.2% |

## 4.1 SOURCE ENCODINGS
All 81 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 46%, Data / Markup / Trivial 17%, Large Core Modules (2) 17%, Large Core Modules (3) 5%, Encapsulated Accessors Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 78 | 96.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 3.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 42*

**Composition by Extension & Reason:**
- `.png`: 35x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ini`: 2x Excluded (Unsupported Extension: '.ini')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 59.5 | 11.7 | 5.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.6 | 45.5 | 50.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.6 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 73.0 | 30.7 | 19.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 41.3 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 22.5 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.0 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 36.8 | 5.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.9 | 81.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 16 | 6 | 0 | `patterns/structural/mvc.py` |
| cleanup | 24 | 14 | 1 | `tests/test_hsm.py` |
| guards | 153 | 32 | 6 | `patterns/other/hsm/hsm.py` |
| danger | 80 | 26 | 3 | `patterns/behavioral/catalog.py` |
| concurrency | 2 | 2 | 0 | `patterns/behavioral/iterator.py` |
| connectivity | 531 | 66 | 13 | `patterns/other/hsm/hsm.py` |
| io | 14 | 6 | 0 | `Makefile` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 1 | 1 | 0 | `patterns/dependency_injection.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 13 | 3 | 0 | `tests/behavioral/test_publish_subscribe.py` |
| tests | 283 | 27 | 13 | `tests/test_hsm.py` |
| docs | 185 | 46 | 6 | `patterns/structural/mvc.py` |
| debt | 162 | 30 | 5 | `.github/workflows/lint_pr.yml` |
| mutation | 728 | 68 | 22 | `tests/structural/test_adapter.py` |
| dead_code | 103 | 27 | 4 | `tests/test_hsm.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 12 | 3 | 0 | `patterns/structural/decorator.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Makefile` (Hits: 5)
- `tests/structural/test_proxy.py` (Hits: 3)
- `.github/workflows/lint_pr.yml` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **catalog.py** (`patterns/behavioral/catalog.py`) — 2 inbound connections
2. **mediator.py** (`patterns/behavioral/mediator.py`) — 2 inbound connections
3. **memento.py** (`patterns/behavioral/memento.py`) — 2 inbound connections
4. **observer.py** (`patterns/behavioral/observer.py`) — 2 inbound connections
5. **publish_subscribe.py** (`patterns/behavioral/publish_subscribe.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **README.md** (`README.md`) — 40 outbound dependencies
2. **mvc.py** (`patterns/structural/mvc.py`) — 5 outbound dependencies
3. **pool.py** (`patterns/creational/pool.py`) — 4 outbound dependencies
4. **test_proxy.py** (`tests/structural/test_proxy.py`) — 4 outbound dependencies
5. **lint_pr.yml** (`.github/workflows/lint_pr.yml`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Run tox` **(I/O & Config Routines)** (@ `.github/workflows/lint_pr.yml`) -> Impact: **28.2** | LOC: 104
  * *Intent:* # Run tox
- `find_shortest_path_dfs` **(Many-Argument Workhorses)** (@ `patterns/other/graph_search.py`) -> Impact: **18.7** | LOC: 16
- `find_shortest_path_bfs` **(Many-Argument Workhorses)** (@ `patterns/other/graph_search.py`) -> Impact: **15.8** | LOC: 37
  * *Intent:* """ Finds the shortest path between two nodes in a graph using breadth-first search. :param start: The node to start from. :type start: str or int :pa...
- `find_path_dfs` **(Generic / Templated Code)** (@ `patterns/other/graph_search.py`) -> Impact: **14.1** | LOC: 13
- `Run tests with pytest` **(I/O & Config Routines)** (@ `.github/workflows/lint_pr.yml`) -> Impact: **13.8** | LOC: 36
  * *Intent:* # Run tests with pytest
- `Get changed Python files` **(I/O & Config Routines)** (@ `.github/workflows/lint_pr.yml`) -> Impact: **12.7** | LOC: 33
- `find_all_paths_dfs` **(Generic / Templated Code)** (@ `patterns/other/graph_search.py`) -> Impact: **11.8** | LOC: 13
- `template_function` **(Compute Cores)** (@ `patterns/behavioral/template.py`) -> Impact: **10.7** | LOC: 13
- `visit` **(Generic / Templated Code)** (@ `patterns/behavioral/visitor.py`) -> Impact: **9.5** | LOC: 11
- `__set__` **(Compute Cores)** (@ `patterns/behavioral/strategy.py`) -> Impact: **8.2** | LOC: 5

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `patterns/behavioral` | 18 | 676.64 | 20.87% | 17.68% |
| `patterns/structural` | 12 | 434.7 | 16.81% | 16.42% |
| `patterns/creational` | 8 | 236.88 | 15.96% | 14.78% |
| `patterns/other` | 3 | 227.52 | 23.39% | 33.32% |
| `tests/structural` | 7 | 169.1 | 4.4% | 0.0% |
| `tests/behavioral` | 9 | 149.12 | 1.41% | 0.0% |
| `tests/creational` | 7 | 128.08 | 2.88% | 0.0% |
| `patterns/other/hsm` | 2 | 118.18 | 8.29% | 50.0% |
| `.github/workflows` | 2 | 95.38 | 8.49% | 0.0% |
| `tests` | 2 | 58.04 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `patterns/behavioral/specification.py` -> **100.0%** Exposure
- `patterns/creational/builder.py` -> **100.0%** Exposure
- `patterns/other/hsm/hsm.py` -> **99.9963%** Exposure
- `patterns/behavioral/catalog.py` -> **99.9961%** Exposure
- `patterns/other/blackboard.py` -> **99.9685%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `patterns/other/graph_search.py` -> **100.0%** Exposure
- `patterns/structural/flyweight_with_metaclass.py` -> **100.0%** Exposure
- `patterns/structural/front_controller.py` -> **99.9999%** Exposure
- `patterns/behavioral/catalog.py` -> **99.9995%** Exposure
- `patterns/behavioral/memento.py` -> **99.997%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test_hsm.py` -> **12** Orphaned Functions | **2** Duplicates
- `tests/structural/test_adapter.py` -> **11** Orphaned Functions | **0** Duplicates
- `patterns/other/hsm/hsm.py` -> **0** Orphaned Functions | **6** Duplicates
- `tests/creational/test_lazy.py` -> **6** Orphaned Functions | **0** Duplicates
- `tests/creational/test_prototype.py` -> **6** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `191` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `patterns/other/graph_search.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.397)
- **Top Global Matches:** file_cluster_5: 8.397, file_cluster_7: 10.731, file_cluster_12: 10.739
- **Magnitude:** 148.68 | **LOC:** 160 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 9.911; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (46.6%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_shortest_path_dfs` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `find_shortest_path_bfs` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* """ Finds the shortest path between two nodes in a graph using breadth-first search. :param start: T...
  * `find_path_dfs` **(Generic / Templated Code)** (Impact: 14.1)
  * `find_all_paths_dfs` **(Generic / Templated Code)** (Impact: 11.8)
  * `__init__` **(Generic / Templated Code)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0125
  * `Imports (Out-Degree: 0):` doctest, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `patterns/other/hsm/hsm.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.928)
- **Top Global Matches:** file_cluster_16: 6.928, file_cluster_15: 7.093, file_cluster_11: 8.26
- **Magnitude:** 107.66 | **LOC:** 178 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (93.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on_message` **(Compute Cores)** (Impact: 5.4)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.4)
  * `_next_state` **(Encapsulated Accessors)** (Impact: 2.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 15`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/structural/mvc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.299)
- **Top Global Matches:** file_cluster_12: 7.299, file_cluster_5: 7.308, file_cluster_7: 8.43
- **Magnitude:** 97.7 | **LOC:** 217 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (72.0%), Guard Balance (formerly Safety Score) (59.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.8%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve` **(Compute Cores)** (Impact: 5.5)
  * `show_item_information` **(Type Conversions)** (Impact: 5.0)
  * `show_item_list` **(Parameter Forwarders)** (Impact: 4.2)
  * `show_item_information` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """ Show information about a {item_type} item. :param str item_name: the name of the {item_type} ite...
  * `register` **(Generic / Templated Code)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` abc, doctest, inspect, sys, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `.github/workflows/lint_pr.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.284)
- **Top Global Matches:** file_cluster_4: 8.284, file_cluster_6: 11.618, file_cluster_2: 12.063
- **Magnitude:** 83.66 | **LOC:** 289 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 9.699; role: Isolated/Orphan
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.8%), Complexity Load (formerly Cognitive Load) (12.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Run tox` **(I/O & Config Routines)** (Impact: 28.2)
    * *Intent:* # Run tox
  * `Run tests with pytest` **(I/O & Config Routines)** (Impact: 13.8)
    * *Intent:* # Run tests with pytest
  * `Get changed Python files` **(I/O & Config Routines)** (Impact: 12.7)
  * `Summarize results` **(I/O & Config Routines)** (Impact: 5.5)
  * `PR information` **(I/O & Config Routines)** (Impact: 4.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.699
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` cache@v5, checkout@v6, setup-python@v6
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `patterns/behavioral/catalog.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.012)
- **Top Global Matches:** file_cluster_12: 7.012, file_cluster_7: 8.122, file_cluster_5: 9.166
- **Magnitude:** 80.48 | **LOC:** 176 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (67.4%), Complexity Load (formerly Cognitive Load) (42.2%)
- **Documentation Coverage:** 54.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 5.9)
    * *Intent:* # dictionary that will be used to determine which static method is # to be executed but that will be...
  * `__init__` **(Compute Cores)** (Impact: 5.6)
  * `__init__` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* # simple test to validate param value if param in self._class_method_choices: self.param = param els...
  * `__init__` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* # simple test to validate param value if param in self._static_method_choices: self.param = param el...
  * `main_method` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """will execute either _static_method_1 or _static_method_2 depending on self.param value """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 13`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` doctest
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/other/blackboard.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.982)
- **Top Global Matches:** file_cluster_12: 6.982, file_cluster_13: 7.942, file_cluster_15: 7.95
- **Magnitude:** 68.32 | **LOC:** 143 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 9.911; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (66.2%), Guard Balance (formerly Safety Score) (59.4%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_loop` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* """ This function is a loop that runs until the progress reaches 100. It checks if an expert is eage...
  * `is_eager_to_contribute` **(Annotated & Test Methods)** (Impact: 2.9)
  * `__init__` **(Annotated & Test Methods)** (Impact: 1.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
  * `add_expert` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 16`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0125
  * `Imports (Out-Degree: 0):` abc, doctest, random
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/structural/test_adapter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.022)
- **Top Global Matches:** file_cluster_15: 6.022, file_cluster_11: 7.071, file_cluster_2: 7.261
- **Magnitude:** 66.48 | **LOC:** 75 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 9.699; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.9%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_car_adapter_shall_make_very_loud_noise` **(Parameter Forwarders)** (Impact: 1.8)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.7)
  * `test_dog_adapter_shall_make_noise` **(Parameter Forwarders)** (Impact: 1.7)
  * `test_cat_adapter_shall_make_noise` **(Parameter Forwarders)** (Impact: 1.7)
  * `test_human_adapter_shall_make_noise` **(Parameter Forwarders)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.699
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` patterns.structural.adapter, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `patterns/behavioral/memento.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.686)
- **Top Global Matches:** file_cluster_7: 7.686, file_cluster_5: 8.806, file_cluster_14: 9.438
- **Magnitude:** 59.84 | **LOC:** 146 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (64.5%), Complexity Load (formerly Cognitive Load) (48.1%)
- **Documentation Coverage:** 80.6452% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `memento` **(Parameter Forwarders)** (Impact: 3.9)
  * `rollback` **(Parameter Forwarders)** (Impact: 3.0)
  * `commit` **(Compute Cores)** (Impact: 2.9)
  * `Transactional` **(Defensive Guards)** (Impact: 2.7)
    * *Intent:* """Adds transactional semantics to methods. Methods decorated with @Transactional will roll back to ...
  * `__get__` **(Defensive Guards)** (Impact: 2.7)
    * *Intent:* """ A decorator that makes a function transactional. :param method: The function to be decorated. ""...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` copy, doctest, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/behavioral/specification.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.409)
- **Top Global Matches:** file_cluster_0: 7.409, file_cluster_13: 9.006, file_cluster_15: 9.124
- **Magnitude:** 59.66 | **LOC:** 111 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 9.911; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (61.7%), Guard Balance (formerly Safety Score) (49.1%), Mutation Surface (formerly State Flux) (15.3%)
- **Documentation Coverage:** 93.9394% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_satisfied_by` **(Type Conversions)** (Impact: 3.7)
  * `is_satisfied_by` **(Type Conversions)** (Impact: 3.7)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.1)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.1)
  * `and_specification` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0125
  * `Imports (Out-Degree: 0):` abc, doctest, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `patterns/structural/front_controller.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.902)
- **Top Global Matches:** file_cluster_12: 6.902, file_cluster_7: 7.414, file_cluster_5: 9.546
- **Magnitude:** 57.72 | **LOC:** 96 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 9.911; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.4%), Connectivity (formerly Api Exposure) (59.7%), Complexity Load (formerly Cognitive Load) (32.7%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatch` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* """ This function is used to dispatch the request based on the type of device. If it is a mobile, th...
  * `dispatch_request` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """ This function takes a request object and sends it to the dispatcher. """
  * `__init__` **(Compute Cores)** (Impact: 5.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.6)
  * `show_index_page` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0125
  * `Imports (Out-Degree: 0):` __future__, doctest, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `patterns/behavioral/strategy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.477)
- **Top Global Matches:** file_cluster_15: 5.477, file_cluster_11: 6.618, file_cluster_13: 7.941
- **Magnitude:** 53.42 | **LOC:** 93 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (68.9%), Complexity Load (formerly Cognitive Load) (54.2%), Guard Balance (formerly Safety Score) (54.0%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__set__` **(Compute Cores)** (Impact: 8.2)
  * `validate` **(Defensive Guards)** (Impact: 5.7)
  * `apply_discount` **(Compute Cores)** (Impact: 4.6)
  * `__set_name__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__get__` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` __future__, doctest, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/behavioral/observer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.462)
- **Top Global Matches:** file_cluster_12: 7.462, file_cluster_5: 7.545, file_cluster_7: 8.207
- **Magnitude:** 48.94 | **LOC:** 136 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (58.2%), Connectivity (formerly Api Exposure) (55.3%), Complexity Load (formerly Cognitive Load) (22.7%)
- **Documentation Coverage:** 45.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `attach` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* """ Attach an observer to the subject. Args: observer (Observer): The observer instance to attach. "...
  * `notify` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """ Notify all attached observers by calling their update method. """
  * `detach` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* """ Detach an observer from the subject. Args: observer (Observer): The observer instance to detach....
  * `update` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """ Receive update from the subject. Args: subject (Subject): The subject instance sending the updat...
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` __future__, doctest, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/behavioral/chain_of_responsibility.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.108)
- **Top Global Matches:** file_cluster_0: 6.108, file_cluster_13: 9.207, file_cluster_11: 9.893
- **Magnitude:** 48.58 | **LOC:** 124 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 9.911; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (63.9%), Guard Balance (formerly Safety Score) (56.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.8%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* """ Handle request and stop. If can't - call next handler in chain. As an alternative you might even...
  * `check_range` **(Generic / Templated Code)** (Impact: 3.8)
  * `check_range` **(Generic / Templated Code)** (Impact: 3.7)
  * `check_range` **(Generic / Templated Code)** (Impact: 3.1)
  * `__init__` **(Generic / Templated Code)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0125
  * `Imports (Out-Degree: 0):` abc, doctest, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `patterns/behavioral/publish_subscribe.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.768)
- **Top Global Matches:** file_cluster_7: 6.768, file_cluster_12: 8.296, file_cluster_5: 9.613
- **Magnitude:** 48.0 | **LOC:** 96 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Connectivity (formerly Api Exposure) (68.4%), Guard Balance (formerly Safety Score) (63.6%), Complexity Load (formerly Cognitive Load) (28.8%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Compute Cores)** (Impact: 4.5)
  * `subscribe` **(Parameter Forwarders)** (Impact: 2.1)
  * `unsubscribe` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `notify` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` __future__, doctest
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/test_hsm.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.416)
- **Top Global Matches:** file_cluster_13: 7.416, file_cluster_15: 7.732, file_cluster_11: 8.454
- **Magnitude:** 47.52 | **LOC:** 99 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 9.699; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (28.8%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_given_standby_on_message_switchover_shall_call_hsm_methods` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_calling_next_state_shall_change_current_state` **(Defensive Guards)** (Impact: 1.7)
  * `test_method_perform_switchover_shall_return_specifically` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """Exemplary HierachicalStateMachine method test. (here: _perform_switchover()). Add additional test...
  * `test_given_standby_on_message_diagnostics_failed_shall_raise_exception_and_keep_in_state` **(Defensive Guards)** (Impact: 1.7)
  * `test_given_standby_on_message_diagnostics_passed_shall_raise_exception_and_keep_in_state` **(Defensive Guards)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 7`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`, Test Assertions `test: 36`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.699
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` patterns.other.hsm.hsm, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `patterns/behavioral/state.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.514)
- **Top Global Matches:** file_cluster_15: 5.514, file_cluster_11: 5.672, file_cluster_2: 7.271
- **Magnitude:** 45.86 | **LOC:** 90 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Connectivity (formerly Api Exposure) (64.8%), Guard Balance (formerly Safety Score) (62.4%), Complexity Load (formerly Cognitive Load) (41.3%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scan` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """Scan the dial to the next station"""
  * `__init__` **(Parameter Forwarders)** (Impact: 2.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """We have an AM state and an FM state"""
  * `toggle_amfm` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` __future__, doctest
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/structural/flyweight_with_metaclass.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.361)
- **Top Global Matches:** file_cluster_15: 7.361, file_cluster_16: 8.004, file_cluster_13: 8.339
- **Magnitude:** 45.62 | **LOC:** 64 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 9.699; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.1%), Guard Balance (formerly Safety Score) (63.0%), Complexity Load (formerly Cognitive Load) (59.5%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Parameter Forwarders)** (Impact: 4.5)
  * `__new__` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* """ Set up object pool :param name: class name :param parents: class parents :param dct: dict: inclu...
  * `_serialize_params` **(Encapsulated Accessors)** (Impact: 2.5)
    * *Intent:* """ Serialize input parameters to a key. Simple implementation is just to serialize it as a string "...
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* # print('Init {}: {}'.format(self.__class__, (args, kwargs))) pass if __name__ == "__main__": instan...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.699
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` weakref
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `patterns/creational/builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.104)
- **Top Global Matches:** file_cluster_11: 6.104, file_cluster_15: 6.113, file_cluster_2: 7.501
- **Magnitude:** 43.14 | **LOC:** 113 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (96.1%), Connectivity (formerly Api Exposure) (73.0%), Guard Balance (formerly Safety Score) (54.7%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `construct_building` **(Parameter Forwarders)** (Impact: 1.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.6)
  * `build_floor` **(Parameter Forwarders)** (Impact: 1.5)
  * `build_size` **(Parameter Forwarders)** (Impact: 1.5)
  * `__repr__` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` doctest
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/creational/lazy_evaluation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.482)
- **Top Global Matches:** file_cluster_13: 7.482, file_cluster_0: 7.558, file_cluster_11: 7.929
- **Magnitude:** 42.04 | **LOC:** 113 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.8%), Connectivity (formerly Api Exposure) (46.9%), Complexity Load (formerly Cognitive Load) (34.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__get__` **(Generic / Templated Code)** (Impact: 4.3)
  * `lazy_property2` **(Stateful Encapsulated Methods)** (Impact: 3.6)
    * *Intent:* """ A lazy property decorator. The function decorated is called the first time to retrieve the resul...
  * `_lazy_property` **(Encapsulated Accessors)** (Impact: 3.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` doctest, functools, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/behavioral/servant.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.48)
- **Top Global Matches:** file_cluster_15: 6.48, file_cluster_11: 6.691, file_cluster_13: 7.569
- **Magnitude:** 39.88 | **LOC:** 132 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Connectivity (formerly Api Exposure) (54.8%), Guard Balance (formerly Safety Score) (48.7%), Complexity Load (formerly Cognitive Load) (18.8%)
- **Documentation Coverage:** 27.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calculate_area` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """ Calculate the area of a given shape. Args: shape: The geometric shape whose area is to be calcul...
  * `calculate_perimeter` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """ Calculate the perimeter of a given shape. Args: shape: The geometric shape whose perimeter is to...
  * `__init__` **(Parameter Forwarders)** (Impact: 2.4)
  * `move_to` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* """ Move a given shape to a new position. Args: shape: The geometric shape to be moved. new_position...
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` doctest, math
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/structural/adapter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.085)
- **Top Global Matches:** file_cluster_5: 8.085, file_cluster_7: 8.269, file_cluster_14: 9.916
- **Magnitude:** 38.78 | **LOC:** 126 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Guard Balance (formerly Safety Score) (70.0%), Connectivity (formerly Api Exposure) (64.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.7%)
- **Documentation Coverage:** 52.1739% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Generic / Templated Code)** (Impact: 2.2)
    * *Intent:* """We set the adapted methods in the object's dict."""
  * `__getattr__` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """All non-adapted calls are passed to the object."""
  * `make_noise` **(Parameter Forwarders)** (Impact: 1.8)
  * `original_dict` **(Generic / Templated Code)** (Impact: 1.6)
    * *Intent:* """Print original object dict."""
  * `__init__` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` doctest, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `patterns/creational/pool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.315)
- **Top Global Matches:** file_cluster_0: 6.315, file_cluster_11: 8.419, file_cluster_15: 8.715
- **Magnitude:** 37.76 | **LOC:** 95 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.3%), Connectivity (formerly Api Exposure) (44.6%), Complexity Load (formerly Cognitive Load) (33.0%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__exit__` **(Generic / Templated Code)** (Impact: 4.9)
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.2)
  * `__enter__` **(Parameter Forwarders)** (Impact: 3.0)
  * `__del__` **(Parameter Forwarders)** (Impact: 3.0)
  * `main` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* """ >>> import queue >>> def test_object(queue): ... pool = ObjectPool(queue, True) ... print('Insid...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` doctest, queue, types, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/creational/test_prototype.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.071)
- **Top Global Matches:** file_cluster_10: 7.071, file_cluster_15: 7.656, file_cluster_13: 7.716
- **Magnitude:** 36.74 | **LOC:** 49 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 9.699; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.4%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUp` **(Parameter Forwarders)** (Impact: 1.9)
  * `test_extended_property_values_cloning` **(Callbacks & Closures)** (Impact: 1.7)
  * `test_cloning_propperty_innate_values` **(Parameter Forwarders)** (Impact: 1.6)
  * `test_cloning_propperty_assigned_values` **(Parameter Forwarders)** (Impact: 1.6)
  * `test_particular_properties_retrieving` **(Annotated & Test Methods)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.699
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` patterns.creational.prototype, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `patterns/dependency_injection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 4.972)
- **Top Global Matches:** file_cluster_11: 4.972, file_cluster_15: 5.723, file_cluster_2: 7.132
- **Magnitude:** 36.42 | **LOC:** 117 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 9.911; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (57.2%), Guard Balance (formerly Safety Score) (56.4%), Debt Markers (formerly Tech Debt) (18.2%)
- **Documentation Coverage:** 64.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_current_time_as_html_fragment` **(Parameter Forwarders)** (Impact: 2.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
  * `set_time_provider` **(Parameter Forwarders)** (Impact: 1.8)
  * `get_current_time_as_html_fragment` **(Parameter Forwarders)** (Impact: 1.7)
  * `get_current_time_as_html_fragment` **(Parameter Forwarders)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0125
  * `Imports (Out-Degree: 0):` datetime, doctest, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `patterns/creational/abstract_factory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.591)
- **Top Global Matches:** file_cluster_0: 6.591, file_cluster_11: 7.663, file_cluster_15: 7.75
- **Magnitude:** 34.46 | **LOC:** 100 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 18.155; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Connectivity (formerly Api Exposure) (60.9%), Guard Balance (formerly Safety Score) (55.7%), Complexity Load (formerly Cognitive Load) (9.3%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buy_pet` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* """Creates and shows a pet using the abstract factory"""
  * `__init__` **(Generic / Templated Code)** (Impact: 1.9)
    * *Intent:* """pet_factory is our abstract factory. We can set it at will."""
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
  * `speak` **(Parameter Forwarders)** (Impact: 1.5)
  * `__str__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 0):` doctest, random, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `patterns/creational/builder.py` (PYTHON) | Magnitude: 43.14 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Public / Exported Surface (api: 16), Calls & Signatures With Arguments (args: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `patterns/structural/mvc.py` (PYTHON) | Magnitude: 97.7 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Public / Exported Surface (api: 23), Calls & Signatures With Arguments (args: 20)
- `patterns/behavioral/observer.py` (PYTHON) | Magnitude: 48.94 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Public / Exported Surface (api: 14), Calls & Signatures With Arguments (args: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/creational/test_factory.py` (PYTHON) | Magnitude: 16.3 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Test Assertions (test: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 5)
- `patterns/creational/lazy_evaluation.py` (PYTHON) | Magnitude: 42.04 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 20), State Mutation (state_mutation: 9), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `patterns/creational/prototype.py` (PYTHON) | Magnitude: 25.86 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 17), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/structural/test_facade.py` (PYTHON) | Magnitude: 4.98 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Defensive Checks (assert/try/guards) (safety: 4), State Mutation (state_mutation: 2)
- `tests/behavioral/test_catalog.py` (PYTHON) | Magnitude: 17.16 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 8)
- `tests/creational/test_borg.py` (PYTHON) | Magnitude: 20.38 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Test Assertions (test: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/structural/test_flyweight.py` (PYTHON) | Magnitude: 13.0 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 8), Defensive Checks (assert/try/guards) (safety: 6)
- `tests/behavioral/test_mediator.py` (PYTHON) | Magnitude: 8.84 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `patterns/structural/mvc.py` -> **BinilRaj KuttikkattuBaburaj** (100.0% isolated ownership) | Magnitude: 97.7
- `.github/workflows/lint_pr.yml` -> **Pádraic Slattery** (100.0% isolated ownership) | Magnitude: 83.66
- `patterns/behavioral/memento.py` -> **BinilRaj KuttikkattuBaburaj** (100.0% isolated ownership) | Magnitude: 59.84

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `patterns/behavioral/memento.py` -> **Severity: 2.0** (Embedded: 0.025 * Error Risk: 80.0%)
- `patterns/creational/prototype.py` -> **Severity: 1.75** (Embedded: 0.025 * Error Risk: 70.0%)
- `patterns/structural/adapter.py` -> **Severity: 1.75** (Embedded: 0.025 * Error Risk: 70.0%)
- `patterns/behavioral/catalog.py` -> **Severity: 1.686** (Embedded: 0.025 * Error Risk: 67.4207%)
- `patterns/behavioral/publish_subscribe.py` -> **Severity: 1.591** (Embedded: 0.025 * Error Risk: 63.6453%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `patterns/fundamental/delegation_pattern.py` -> **Severity: 1815.5** (Blast Radius: 18.155 * Doc Risk: 100.0%)
- `patterns/other/hsm/hsm.py` -> **Severity: 1815.5** (Blast Radius: 18.155 * Doc Risk: 100.0%)
- `patterns/behavioral/strategy.py` -> **Severity: 1664.209** (Blast Radius: 18.155 * Doc Risk: 91.6667%)
- `patterns/creational/builder.py` -> **Severity: 1664.209** (Blast Radius: 18.155 * Doc Risk: 91.6667%)
- `patterns/behavioral/publish_subscribe.py` -> **Severity: 1642.595** (Blast Radius: 18.155 * Doc Risk: 90.4762%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 131 literal sites + 1 sites through wrappers = 132

- `saver` (function, debug_prints, primitive): 1 call sites in 1 files -- `patterns/behavioral/template.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 664 call pairs -- scoped 35.8%, unique 0.0%, ambiguous 8.1%, external 56.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 655 | 36.3% | 0.0% | 8.2% | 55.4% |
| shell | 9 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 69 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `patterns/structural/mvc.py` | 9 | 20 | 14 |
| `patterns/structural/composite.py` | 2 | 2 | 2 |
| `patterns/behavioral/catalog.py` | 1 | 4 | 0 |
| `patterns/behavioral/mediator.py` | 1 | 1 | 1 |
| `patterns/behavioral/memento.py` | 1 | 3 | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 10 | 10 | 0 |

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
