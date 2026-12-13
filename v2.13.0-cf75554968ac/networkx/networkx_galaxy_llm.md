# ARCHITECTURAL_BRIEF: networkx
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/networkx/networkx.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 734 analyzed artifact(s), 100299 LOC.
- **Load-bearing artifact:** `networkx/__init__.py` -- 619 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `networkx/algorithms/__init__.py` -- pulls in 75 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `networkx/drawing/nx_pylab.py` at magnitude 2107.84 (structural weight, not risk).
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
| Total Artifacts | 970 |
| Analyzed Artifacts (Scanned) | 734 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 236 |
| Total LOC | 100299 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 75.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2749 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2108 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 37.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.3135 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 685 | 98947 | 93.3% |
| YAML | 16 | 600 | 2.2% |
| PLAINTEXT | 15 | 0 | 2.0% |
| MARKDOWN | 8 | 0 | 1.1% |
| JSON | 2 | 75 | 0.3% |
| JAVASCRIPT | 2 | 120 | 0.3% |
| CSS | 2 | 33 | 0.3% |
| MAKEFILE | 1 | 96 | 0.1% |
| XML | 1 | 0 | 0.1% |
| HTML | 1 | 12 | 0.1% |
| CPP | 1 | 416 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 734 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 26%, Many-Argument Workhorses Files 23%, Data / Markup / Trivial 12%, Declarative / Non-Code 12%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 711 | 96.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 23 | 3.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 236*

**Composition by Extension & Reason:**
- `.rst`: 131x Excluded (Unsupported Extension: '.rst'), 43x Excluded (ignored directory: release), 5x Excluded (ignored directory: classes)
- `.png`: 10x Excluded (Explicitly Denied Extension: '.png')
- `.txt`: 3x Excluded (Machine-Generated Source Code Signature: 5 LOC), 3x Excluded (Machine-Generated Source Code Signature: 7 LOC), 2x Excluded (Machine-Generated Source Code Signature: 11 LOC)
- `.bz2`: 5x Excluded (Explicitly Denied Extension: '.bz2')
- `.gz`: 4x Excluded (Explicitly Denied Extension: '.gz')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 2x Excluded (ignored directory: release), 1x Excluded (Saturation: Line 12 exceeds 500 chars)
- `.edgelist`: 2x Excluded (Unsupported Extension: '.edgelist')
- `.zip`: 2x Excluded (Explicitly Denied Extension: '.zip')
- `.geojson`: 2x Excluded (Saturation: Line 5 exceeds 500 chars)
- `.a99`: 2x Excluded (Unsupported Extension: '.A99')
- `.b99`: 2x Excluded (Unsupported Extension: '.B99')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.sh`: 1x Excluded (ignored directory: release)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.1 | 28.5 | 31.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.8 | 58.7 | 60.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 85.2 | 17.2 | 11.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 40.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 26.0 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.4 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 53.3 | 64.3 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3629 | 433 | 13 | `networkx/algorithms/tests/test_simple_paths.py` |
| cleanup | 1152 | 239 | 5 | `networkx/utils/tests/test_config.py` |
| guards | 10885 | 447 | 43 | `networkx/classes/tests/test_reportviews.py` |
| danger | 2452 | 356 | 10 | `networkx/algorithms/__init__.py` |
| concurrency | 456 | 98 | 1 | `networkx/readwrite/gml.py` |
| connectivity | 7668 | 581 | 27 | `networkx/classes/tests/test_reportviews.py` |
| io | 180 | 47 | 0 | `networkx/readwrite/gml.py` |
| crypto | 1 | 1 | 0 | `networkx/algorithms/graph_hashing.py` |
| ipc | 1 | 1 | 0 | `examples/algorithms/plot_parallel_betweenness.py` |
| time | 157 | 10 | 0 | `networkx/algorithms/tests/test_time_dependent.py` |
| serialization | 65 | 15 | 0 | `networkx/classes/tests/test_reportviews.py` |
| regex | 12 | 4 | 0 | `networkx/readwrite/gml.py` |
| events | 45 | 8 | 0 | `networkx/utils/backends.py` |
| tests | 7252 | 271 | 35 | `networkx/algorithms/tests/test_distance_measures.py` |
| docs | 2809 | 536 | 10 | `networkx/classes/graph.py` |
| debt | 471 | 118 | 1 | `networkx/algorithms/tests/test_link_prediction.py` |
| mutation | 59814 | 644 | 203 | `networkx/algorithms/isomorphism/tests/test_vf2pp_helpers.py` |
| dead_code | 3807 | 303 | 19 | `networkx/algorithms/tests/test_distance_measures.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 389 | 142 | 1 | `networkx/drawing/layout.py` |
| ui | 28 | 1 | 0 | `examples/graph/plot_morse_trie.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5774**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `networkx/readwrite/gml.py` (Hits: 22)
- `networkx/utils/tests/test_decorators.py` (Hits: 19)
- `networkx/readwrite/tests/test_gml.py` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`networkx/__init__.py`) — 619 inbound connections
2. **graph.py** (`networkx/classes/graph.py`) — 405 inbound connections
3. **classic.py** (`networkx/generators/classic.py`) — 246 inbound connections
4. **digraph.py** (`networkx/classes/digraph.py`) — 225 inbound connections
5. **backends.py** (`networkx/utils/backends.py`) — 195 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`networkx/algorithms/__init__.py`) — 75 outbound dependencies
2. **__init__.py** (`networkx/generators/__init__.py`) — 29 outbound dependencies
3. **__init__.py** (`networkx/algorithms/centrality/__init__.py`) — 20 outbound dependencies
4. **backends.py** (`networkx/utils/backends.py`) — 19 outbound dependencies
5. **nx_pylab.py** (`networkx/drawing/nx_pylab.py`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `optimize_edit_paths` **(Many-Argument Workhorses)** (@ `networkx/algorithms/similarity.py`) -> Impact: **648.6** | LOC: 656
- `max_weight_matching` **(Many-Argument Workhorses)** (@ `networkx/algorithms/matching.py`) -> Impact: **395.4** | LOC: 828
  * *Intent:* """Compute a maximum-weighted matching of G. A matching is a subset of edges in which no node occurs more than once. The weight of a matching is the s...
- `display` **(Many-Argument Workhorses)** (@ `networkx/drawing/nx_pylab.py`) -> Impact: **263.6** | LOC: 832
- `draw_networkx_edges` **(Many-Argument Workhorses)** (@ `networkx/drawing/nx_pylab.py`) -> Impact: **234.4** | LOC: 371
- `_call_if_any_backends_installed` **(Many-Argument Workhorses)** (@ `networkx/utils/backends.py`) -> Impact: **232.6** | LOC: 492
  * *Intent:* # Dispatch to backends based on inputs, `backend=` arg, or configuration """Returns the result of the original function, or the backend function if th...
- `_convert_and_call_for_tests` **(Many-Argument Workhorses)** (@ `networkx/utils/backends.py`) -> Impact: **208.2** | LOC: 293
- `preflow_push_impl` **(Many-Argument Workhorses)** (@ `networkx/algorithms/flow/preflowpush.py`) -> Impact: **197.2** | LOC: 267
  * *Intent:* """Implementation of the highest-label preflow-push algorithm."""
- `syntactic_feasibility` **(Many-Argument Workhorses)** (@ `networkx/algorithms/isomorphism/isomorphvf2.py`) -> Impact: **191.1** | LOC: 221
  * *Intent:* """Returns True if adding (G1_node, G2_node) is syntactically feasible. This function returns True if it is adding the candidate pair to the current p...
- `_convert_arguments` **(Many-Argument Workhorses)** (@ `networkx/utils/backends.py`) -> Impact: **182.5** | LOC: 210
  * *Intent:* """Convert graph arguments to the specified backend. Returns ------- args tuple and kwargs dict """
- `procedure_P` **(Many-Argument Workhorses)** (@ `networkx/algorithms/coloring/equitable_coloring.py`) -> Impact: **171.3** | LOC: 246
  * *Intent:* """Procedure P as described in the paper."""

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `networkx/algorithms` | 57 | 16193.66 | 40.1% | 5.53% |
| `networkx/algorithms/tests` | 58 | 9620.74 | 17.71% | 0.0% |
| `networkx/generators` | 30 | 7022.32 | 36.96% | 2.44% |
| `networkx/readwrite` | 13 | 5242.44 | 42.25% | 1.56% |
| `networkx/drawing` | 6 | 4650.74 | 45.59% | 7.93% |
| `networkx/classes/tests` | 16 | 4531.6 | 27.3% | 0.0% |
| `networkx/utils` | 10 | 4080.48 | 40.96% | 5.28% |
| `networkx/algorithms/isomorphism` | 9 | 3925.96 | 41.55% | 15.57% |
| `networkx/classes` | 10 | 3770.46 | 36.61% | 19.95% |
| `networkx/algorithms/isomorphism/tests` | 11 | 3508.3 | 26.88% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `benchmarks/benchmarks/benchmark_classes.py` -> **100.0%** Exposure
- `networkx/classes/coreviews.py` -> **100.0%** Exposure
- `networkx/algorithms/centrality/reaching.py` -> **99.9998%** Exposure
- `benchmarks/benchmarks/benchmark_neighbors.py` -> **99.999%** Exposure
- `networkx/algorithms/simple_paths.py` -> **99.9971%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benchmarks/benchmarks/benchmark_algorithms.py` -> **100.0%** Exposure
- `benchmarks/benchmarks/benchmark_harmonic_centrality.py` -> **100.0%** Exposure
- `benchmarks/benchmarks/benchmark_regular.py` -> **100.0%** Exposure
- `doc/conf.py` -> **100.0%** Exposure
- `networkx/algorithms/approximation/clique.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `networkx/algorithms/tests/test_distance_measures.py` -> **93** Orphaned Functions | **3** Duplicates
- `networkx/algorithms/tests/test_simple_paths.py` -> **79** Orphaned Functions | **4** Duplicates
- `networkx/drawing/tests/test_pylab.py` -> **79** Orphaned Functions | **0** Duplicates
- `networkx/algorithms/tests/test_similarity.py` -> **63** Orphaned Functions | **0** Duplicates
- `networkx/algorithms/tests/test_dag.py` -> **61** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2278` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `networkx/drawing/nx_pylab.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.238)
- **Top Global Matches:** file_cluster_4: 6.238, file_cluster_6: 7.826, file_cluster_12: 13.527
- **Magnitude:** 2107.84 | **LOC:** 2979 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **81** in-repo importer(s); it depends on **16**; blast radius 7.278; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%), Guard Balance (formerly Safety Score) (75.6%)
- **Documentation Coverage:** 63.0952% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `display` **(Many-Argument Workhorses)** (Impact: 263.6)
  * `draw_networkx_edges` **(Many-Argument Workhorses)** (Impact: 234.4)
  * `draw_networkx_edge_labels` **(Many-Argument Workhorses)** (Impact: 125.3)
  * `draw_networkx_nodes` **(Many-Argument Workhorses)** (Impact: 70.3)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 62.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 257 instances
* *State Mutation (weighted view):* 827
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 260`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 313`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.278
  * `Betweenness (structural):` 0.000816 | `Closeness (structural):` 0.316846
  * `Imports (Out-Degree: 5):` collections, collections.abc, inspect, itertools, math, matplotlib, matplotlib.cm, matplotlib.collections...
  * `Imported By (In-Degree: 81):` (Excluded from Brief to save tokens)

### `networkx/utils/backends.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.703)
- **Top Global Matches:** file_cluster_6: 6.703, file_cluster_8: 11.696, file_cluster_4: 13.88
- **Magnitude:** 2074.08 | **LOC:** 2184 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **195** in-repo importer(s); it depends on **19**; blast radius 57.072; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.9%)
- **Documentation Coverage:** 48.4375% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_call_if_any_backends_installed` **(Many-Argument Workhorses)** (Impact: 232.6)
    * *Intent:* # Dispatch to backends based on inputs, `backend=` arg, or configuration """Returns the result of th...
  * `_convert_and_call_for_tests` **(Many-Argument Workhorses)** (Impact: 208.2)
  * `_convert_arguments` **(Many-Argument Workhorses)** (Impact: 182.5)
    * *Intent:* """Convert graph arguments to the specified backend. Returns ------- args tuple and kwargs dict """
  * `__new__` **(Many-Argument Workhorses)** (Impact: 140.5)
  * `_get_from_cache` **(Many-Argument Workhorses)** (Impact: 77.9)
    * *Intent:* """Search the networkx cache for a graph that is compatible with ``key``. Parameters ---------- cach...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 265 instances
* *State Mutation (weighted view):* 833
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 335`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 303`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Documentation Blocks `doc: 22`, Test Assertions `test: 6`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 57.072
  * `Betweenness (structural):` 0.002889 | `Closeness (structural):` 0.519834
  * `Imports (Out-Degree: 5):` .configs, .decorators, collections.abc, copy, functools, importlib.metadata, inspect, io...
  * `Imported By (In-Degree: 195):` (Excluded from Brief to save tokens)

### `networkx/algorithms/similarity.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.873)
- **Top Global Matches:** file_cluster_6: 7.873, file_cluster_8: 9.396, file_cluster_4: 15.96
- **Magnitude:** 1893.52 | **LOC:** 2108 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.449; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (63.7%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `optimize_edit_paths` **(Many-Argument Workhorses)** (Impact: 648.6)
  * `match_edges` **(Many-Argument Workhorses)** (Impact: 113.2)
    * *Intent:* """ Parameters: u, v: matched vertices, u=None or v=None for deletion/insertion pending_g, pending_h...
  * `get_edit_ops` **(Many-Argument Workhorses)** (Impact: 85.9)
  * `get_edit_paths` **(Many-Argument Workhorses)** (Impact: 81.6)
  * `_simrank_similarity_python` **(Many-Argument Workhorses)** (Impact: 50.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 174 instances
* *State Mutation (weighted view):* 544
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 202`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 196`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.449
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.29153
  * `Imports (Out-Degree: 11):` dataclasses, itertools, math, networkx, networkx.utils, numpy, scipy, time
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `networkx/drawing/layout.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.425)
- **Top Global Matches:** file_cluster_4: 6.425, file_cluster_9: 10.697, file_cluster_6: 10.754
- **Magnitude:** 1589.02 | **LOC:** 2041 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); it depends on **5**; blast radius 6.21; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.8%)
- **Documentation Coverage:** 65.8537% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `forceatlas2_layout` **(Many-Argument Workhorses)** (Impact: 133.8)
  * `spring_layout` **(Many-Argument Workhorses)** (Impact: 130.3)
  * `arf_layout` **(Many-Argument Workhorses)** (Impact: 50.9)
  * `kamada_kawai_layout` **(Many-Argument Workhorses)** (Impact: 44.0)
  * `_sparse_fruchterman_reingold` **(Many-Argument Workhorses)** (Impact: 37.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 252 instances
* *State Mutation (weighted view):* 839
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 335`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.21
  * `Betweenness (structural):` 0.001942 | `Closeness (structural):` 0.314066
  * `Imports (Out-Degree: 13):` networkx, networkx.utils, numpy, scipy, warnings
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

### `networkx/algorithms/matching.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.035)
- **Top Global Matches:** file_cluster_8: 7.035, file_cluster_6: 12.571, file_cluster_4: 21.163
- **Magnitude:** 1420.7 | **LOC:** 1149 | **CtrlFlow:** 39.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **3**; blast radius 0.918; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.4%)
- **Documentation Coverage:** 64.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `max_weight_matching` **(Many-Argument Workhorses)** (Impact: 395.4)
    * *Intent:* """Compute a maximum-weighted matching of G. A matching is a subset of edges in which no node occurs...
  * `addBlossom` **(Many-Argument Workhorses)** (Impact: 60.6)
    * *Intent:* # Construct a new blossom with given base, through S-vertices v and w. # Label the new blossom as S;...
  * `expandBlossom` **(Many-Argument Workhorses)** (Impact: 52.4)
    * *Intent:* # Expand the given top-level blossom. # This is an obnoxiously complicated recursive function for th...
  * `_recurse` **(Many-Argument Workhorses)** (Impact: 46.2)
    * *Intent:* # This is an obnoxiously complicated recursive function for the sake of # a stack-transformation. So...
  * `is_maximal_matching` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* """Return True if ``matching`` is a maximal matching of ``G`` A *maximal matching* in a graph is a m...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 196 instances
* *State Mutation (weighted view):* 620
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 228`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.918
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.295897
  * `Imports (Out-Degree: 6):` itertools, networkx, networkx.utils
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `networkx/readwrite/gexf.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.615)
- **Top Global Matches:** file_cluster_4: 8.615, file_cluster_12: 9.492, file_cluster_7: 11.318
- **Magnitude:** 1400.22 | **LOC:** 1085 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.947; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.5%)
- **Documentation Coverage:** 87.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_attributes` **(Many-Argument Workhorses)** (Impact: 59.6)
    * *Intent:* # Add attrvalues to node or edge attvalues = Element("attvalues") if len(data) == 0: return data mod...
  * `make_graph` **(Many-Argument Workhorses)** (Impact: 38.5)
    * *Intent:* # start with empty DiGraph or MultiDiGraph edgedefault = graph_xml.get("defaultedgetype", None) if e...
  * `add_edge` **(Many-Argument Workhorses)** (Impact: 33.9)
    * *Intent:* # add an edge to the graph # raise error if we find mixed directed and undirected edges edge_directi...
  * `add_edges` **(Type Conversions)** (Impact: 27.4)
  * `indent` **(Compute Cores)** (Impact: 26.8)
    * *Intent:* # in-place prettyprint formatter i = "\n" + " " * level if len(elem): if not elem.text or not elem.t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 272 instances
* *State Mutation (weighted view):* 887
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 343`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 35`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.947
  * `Betweenness (structural):` 5.5e-05 | `Closeness (structural):` 0.291086
  * `Imports (Out-Degree: 10):` itertools, networkx, networkx.utils, numpy, time, xml.etree.ElementTree
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `networkx/algorithms/planarity.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.072)
- **Top Global Matches:** file_cluster_4: 7.072, file_cluster_12: 7.358, file_cluster_15: 8.875
- **Magnitude:** 1257.36 | **LOC:** 1489 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **3**; blast radius 1.423; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (63.3%)
- **Documentation Coverage:** 11.236% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_constraints` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `remove_back_edges` **(Compute Cores)** (Impact: 33.1)
  * `add_half_edge` **(Many-Argument Workhorses)** (Impact: 33.1)
    * *Intent:* """Adds a half-edge from `start_node` to `end_node`. If the half-edge is not the first one out of `s...
  * `dfs_orientation` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* """Orient the graph by DFS, compute lowpoints and nesting order."""
  * `dfs_testing` **(Compute Cores)** (Impact: 23.2)
    * *Intent:* """Test for LR partition."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 222 instances
* *State Mutation (weighted view):* 705
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 261`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 44`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.423
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.307988
  * `Imports (Out-Degree: 8):` collections, copy, networkx
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `networkx/classes/tests/test_reportviews.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.593)
- **Top Global Matches:** file_cluster_12: 8.593, file_cluster_15: 8.608, file_cluster_13: 9.315
- **Magnitude:** 1172.3 | **LOC:** 1422 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.344; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (43.3%), Guard Balance (formerly Safety Score) (34.4%), Connectivity (formerly Api Exposure) (14.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iterkeys` **(Defensive Guards)** (Impact: 32.8)
  * `test_iter` **(Defensive Guards)** (Impact: 21.5)
  * `test_iterdata` **(Defensive Guards)** (Impact: 14.3)
  * `test_contains` **(Defensive Guards)** (Impact: 10.7)
  * `test_xor` **(Defensive Guards)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 107 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 586
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 646`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 372`, Duplicated Logic `duplicate_logic: 23`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 164`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 443`, Test Assertions `test: 124`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.344
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` copy, networkx, networkx.classes, networkx.classes.reportviews, pickle, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `networkx/drawing/tests/test_pylab.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.701)
- **Top Global Matches:** file_cluster_12: 6.701, file_cluster_15: 8.284, file_cluster_11: 8.594
- **Magnitude:** 1169.94 | **LOC:** 1583 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.344; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.4%), Complexity Load (formerly Cognitive Load) (24.1%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_display_edge_style` **(Defensive Guards)** (Impact: 19.2)
  * `test_display_edge_position` **(Defensive Guards)** (Impact: 17.0)
  * `test_display_edge_single_color` **(Defensive Guards)** (Impact: 16.9)
  * `test_display_edge_width` **(Defensive Guards)** (Impact: 15.0)
  * `test_individualized_font_attributes` **(Defensive Guards)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 669
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 293`, Unreferenced Definitions `unreferenced_by_name: 79`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 160`, Documentation Blocks `doc: 28`, Test Assertions `test: 136`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.344
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` itertools, matplotlib.collections, matplotlib.patches, networkx, os, pytest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `networkx/algorithms/cycles.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.378)
- **Top Global Matches:** file_cluster_6: 6.378, file_cluster_4: 11.665, file_cluster_8: 14.537
- **Magnitude:** 1151.12 | **LOC:** 1235 | **CtrlFlow:** 45.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 0.619; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (57.4%)
- **Documentation Coverage:** 44.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chordless_cycles` **(Many-Argument Workhorses)** (Impact: 104.1)
    * *Intent:* """Find simple chordless cycles of a graph. A `simple cycle` is a closed path where no node appears ...
  * `simple_cycles` **(Many-Argument Workhorses)** (Impact: 60.3)
    * *Intent:* """Find simple cycles (elementary circuits) of a graph. A "simple cycle", or "elementary circuit", i...
  * `find_cycle` **(Many-Argument Workhorses)** (Impact: 53.9)
    * *Intent:* """Returns a cycle found via depth-first traversal. The cycle is a list of edges indicating the cycl...
  * `_chordless_cycle_search` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* """The main loop for chordless cycle enumeration. This algorithm is strongly inspired by that of Dia...
  * `_min_cycle` **(Many-Argument Workhorses)** (Impact: 32.5)
    * *Intent:* """ Computes the minimum weight cycle in G, orthogonal to the vector orth as per [p. 338, 1] Use (u,...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 202 instances
* *State Mutation (weighted view):* 611
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 207`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.619
  * `Betweenness (structural):` 0.000866 | `Closeness (structural):` 0.292572
  * `Imports (Out-Degree: 15):` collections, itertools, math, networkx, networkx.utils
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `networkx/classes/reportviews.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.955)
- **Top Global Matches:** file_cluster_12: 6.955, file_cluster_15: 7.327, file_cluster_16: 7.536
- **Magnitude:** 1136.22 | **LOC:** 1550 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **3**; blast radius 8.3; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.0%)
- **Documentation Coverage:** 96.2264% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 41.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 20.6)
  * `__iter__` **(Compute Cores)** (Impact: 16.8)
  * `__iter__` **(Compute Cores)** (Impact: 16.6)
  * `__getitem__` **(Compute Cores)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 517
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 259`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 193`, Duplicated Logic `duplicate_logic: 24`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.3
  * `Betweenness (structural):` 6.7e-05 | `Closeness (structural):` 0.386804
  * `Imports (Out-Degree: 3):` abc, collections.abc, networkx
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `networkx/algorithms/isomorphism/ismags.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.125)
- **Top Global Matches:** file_cluster_6: 7.125, file_cluster_4: 9.971, file_cluster_12: 16.647
- **Magnitude:** 1118.76 | **LOC:** 1314 | **CtrlFlow:** 37.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 0.539; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (47.5%)
- **Documentation Coverage:** 40.7407% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_map_nodes` **(Many-Argument Workhorses)** (Impact: 102.7)
    * *Intent:* """ Find all subgraph isomorphisms honoring constraints. The collection `candidate_sets` is stored a...
  * `_process_ordered_pair_partitions` **(Many-Argument Workhorses)** (Impact: 71.1)
  * `create_aligned_partitions` **(Many-Argument Workhorses)** (Impact: 53.9)
    * *Intent:* """Partitions of "things" (nodes or edges) from subgraph and graph based on function `thing_matcher`...
  * `_refine_opp` **(Many-Argument Workhorses)** (Impact: 53.9)
  * `make_partition` **(Many-Argument Workhorses)** (Impact: 37.3)
    * *Intent:* """ Partitions items into sets based on the outcome of ``test(item1, item2)``. Pairs of items for wh...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 166 instances
* *State Mutation (weighted view):* 528
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 196`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.539
  * `Betweenness (structural):` 9.2e-05 | `Closeness (structural):` 0.220924
  * `Imports (Out-Degree: 3):` collections, functools, itertools, networkx
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `networkx/generators/random_graphs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.517)
- **Top Global Matches:** file_cluster_6: 7.517, file_cluster_4: 8.656, file_cluster_9: 14.781
- **Magnitude:** 1116.76 | **LOC:** 1496 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **9**; blast radius 1.855; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (52.5%)
- **Documentation Coverage:** 32.5581% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extended_barabasi_albert_graph` **(Many-Argument Workhorses)** (Impact: 84.8)
    * *Intent:* """Returns an extended Barabási–Albert model graph. An extended Barabási–Albert model graph is a ran...
  * `dual_barabasi_albert_graph` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `random_regular_graph` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `fast_gnp_random_graph` **(Many-Argument Workhorses)** (Impact: 35.7)
    * *Intent:* """Returns a $G_{n,p}$ random graph, also known as an Erdős-Rényi graph or a binomial graph. Paramet...
  * `powerlaw_cluster_graph` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* """Holme and Kim algorithm for growing graphs with powerlaw degree distribution and approximate aver...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 174 instances
* *State Mutation (weighted view):* 545
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 197`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.855
  * `Betweenness (structural):` 0.000533 | `Closeness (structural):` 0.301345
  * `Imports (Out-Degree: 12):` ..utils.misc, .classic, .degree_seq, collections, itertools, math, networkx, networkx.utils...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `networkx/algorithms/threshold.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.199)
- **Top Global Matches:** file_cluster_4: 7.199, file_cluster_12: 10.589, file_cluster_9: 11.255
- **Magnitude:** 1111.64 | **LOC:** 982 | **CtrlFlow:** 32.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 0.41; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.1%)
- **Documentation Coverage:** 3.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `creation_sequence` **(Many-Argument Workhorses)** (Impact: 34.9)
    * *Intent:* """ Determines the creation sequence for the given threshold degree sequence. The creation sequence ...
  * `weights_to_creation_sequence` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* # return wseq
  * `shortest_path` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* """ Find the shortest path between u and v in a threshold graph G with the given creation_sequence. ...
  * `shortest_path_length` **(Defensive Guards)** (Impact: 28.2)
    * *Intent:* """ Return the shortest path length from indicated node to every other node for the threshold graph ...
  * `creation_sequence_to_weights` **(Defensive Guards)** (Impact: 24.8)
    * *Intent:* """ Returns a list of node weights which create the threshold graph designated by the creation seque...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 236 instances
* *State Mutation (weighted view):* 725
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 253`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.41
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.002729
  * `Imports (Out-Degree: 7):` math, networkx, networkx.utils
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `networkx/algorithms/approximation/traveling_salesman.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.989)
- **Top Global Matches:** file_cluster_8: 7.989, file_cluster_6: 12.035, file_cluster_4: 20.418
- **Magnitude:** 1080.08 | **LOC:** 1509 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 0.519; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (52.0%)
- **Documentation Coverage:** 21.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `held_karp_ascent` **(Many-Argument Workhorses)** (Impact: 98.7)
    * *Intent:* """ Minimizes the Held-Karp relaxation of the TSP for `G` Solves the Held-Karp relaxation of the inp...
  * `simulated_annealing_tsp` **(Many-Argument Workhorses)** (Impact: 87.6)
  * `threshold_accepting_tsp` **(Many-Argument Workhorses)** (Impact: 81.1)
  * `asadpour_atsp` **(Many-Argument Workhorses)** (Impact: 63.7)
    * *Intent:* """ Returns an approximate solution to the traveling salesman problem. This approximate solution is ...
  * `traveling_salesman_problem` **(Many-Argument Workhorses)** (Impact: 47.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 176 instances
* *State Mutation (weighted view):* 546
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 144`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 194`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.519
  * `Betweenness (structural):` 0.000365 | `Closeness (structural):` 0.222382
  * `Imports (Out-Degree: 21):` math, networkx, networkx.algorithms.tree.mst, networkx.utils, numpy, scipy
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `networkx/algorithms/isomorphism/tests/test_vf2pp_helpers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.471)
- **Top Global Matches:** file_cluster_15: 7.471, file_cluster_2: 8.331, file_cluster_16: 8.352
- **Magnitude:** 1074.38 | **LOC:** 1315 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.344; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (28.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.5%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_feasible_look_ahead_same_labels` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `test_covered_neighbors_with_labels` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `test_covered_neighbors_no_labels` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `test_no_covered_neighbors_no_labels` **(Many-Argument Workhorses)** (Impact: 21.0)
  * `test_feasible_look_ahead_different_labels` **(Many-Argument Workhorses)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 173 instances
* *State Mutation (weighted view):* 802
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 456`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 88`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.344
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` itertools, networkx, networkx.algorithms.isomorphism.vf2pp, operator, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `networkx/algorithms/shortest_paths/weighted.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.957)
- **Top Global Matches:** file_cluster_4: 6.957, file_cluster_6: 8.43, file_cluster_12: 12.955
- **Magnitude:** 1063.82 | **LOC:** 2543 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **5**; blast radius 1.832; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (51.7%)
- **Documentation Coverage:** 23.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_dijkstra_multisource` **(Many-Argument Workhorses)** (Impact: 76.9)
  * `_inner_bellman_ford` **(Many-Argument Workhorses)** (Impact: 67.0)
  * `bidirectional_dijkstra` **(Many-Argument Workhorses)** (Impact: 56.7)
  * `goldberg_radzik` **(Many-Argument Workhorses)** (Impact: 55.0)
    * *Intent:* """Compute shortest path lengths and predecessors on shortest paths in weighted graphs. The algorith...
  * `_bellman_ford` **(Many-Argument Workhorses)** (Impact: 31.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 461
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 161`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 31`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.832
  * `Betweenness (structural):` 0.000474 | `Closeness (structural):` 0.251253
  * `Imports (Out-Degree: 7):` collections, heapq, itertools, networkx, networkx.algorithms.shortest_paths.generic
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `networkx/readwrite/gml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.769)
- **Top Global Matches:** file_cluster_8: 7.769, file_cluster_6: 14.042, file_cluster_4: 22.378
- **Magnitude:** 955.7 | **LOC:** 883 | **CtrlFlow:** 33.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 1.025; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.8%), Complexity Load (formerly Cognitive Load) (62.1%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_gml_lines` **(Many-Argument Workhorses)** (Impact: 145.4)
    * *Intent:* """Parse GML `lines` into a graph."""
  * `stringize` **(Many-Argument Workhorses)** (Impact: 84.0)
  * `generate_gml` **(Many-Argument Workhorses)** (Impact: 82.2)
  * `literal_stringizer` **(Defensive Guards)** (Impact: 46.0)
    * *Intent:* """Convert a `value` to a Python literal in GML representation. Parameters ---------- value : object...
  * `stringize` **(Defensive Guards)** (Impact: 44.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 351
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 129`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 27`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.025
  * `Betweenness (structural):` 7.3e-05 | `Closeness (structural):` 0.291382
  * `Imports (Out-Degree: 10):` ast, collections, enum, html.entities, io, networkx, networkx.utils, re...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `networkx/algorithms/isomorphism/vf2pp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.49)
- **Top Global Matches:** file_cluster_8: 6.49, file_cluster_3: 17.987, file_cluster_6: 18.404
- **Magnitude:** 928.54 | **LOC:** 1066 | **CtrlFlow:** 40.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **3**; blast radius 0.612; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (58.6%)
- **Documentation Coverage:** 20.6897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_restore_Tinout_Di` **(Many-Argument Workhorses)** (Impact: 91.3)
    * *Intent:* # If the node to remove from the mapping has >=1 covered neighbor, add it to T1. _, _, directed, FG,...
  * `_feasible_look_ahead` **(Many-Argument Workhorses)** (Impact: 81.3)
  * `_feasible_node_pair` **(Many-Argument Workhorses)** (Impact: 80.7)
  * `_find_candidates_Di` **(Many-Argument Workhorses)** (Impact: 48.4)
  * `_all_morphisms` **(Many-Argument Workhorses)** (Impact: 47.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 118 instances
* *State Mutation (weighted view):* 384
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 148`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.612
  * `Betweenness (structural):` 0.000211 | `Closeness (structural):` 0.293472
  * `Imports (Out-Degree: 6):` collections, networkx, operator
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `networkx/algorithms/tests/test_cycles.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.695)
- **Top Global Matches:** file_cluster_12: 6.695, file_cluster_15: 7.925, file_cluster_13: 9.732
- **Magnitude:** 927.24 | **LOC:** 983 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.344; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (67.1%), Complexity Load (formerly Cognitive Load) (43.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.8%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 98.6486% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_cycle` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `check_cycle_algorithm` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `test_chordless_cycles_giant_hamiltonian` **(Compute Cores)** (Impact: 20.7)
    * *Intent:* # ... o - e - o - e - o ... # o = odd, e = even # ... ---/ \-----/ \--- ... # <-- "long" edges # # e...
  * `test_simple_cycles_notable_clique_sequences` **(Compute Cores)** (Impact: 20.6)
    * *Intent:* # A000292: Number of labeled graphs on n+3 nodes that are triangles. g_family = [self.K(n) for n in ...
  * `test_chordless_cycles_directed` **(Compute Cores)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 110 instances
* *State Mutation (weighted view):* 451
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 231`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* Public / Exported Surface `api: 78`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 1`, Test Assertions `test: 71`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.344
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` itertools, math, networkx, networkx.algorithms.traversal.edgedfs, pytest, random
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `networkx/algorithms/isomorphism/isomorphvf2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.522)
- **Top Global Matches:** file_cluster_6: 8.522, file_cluster_4: 13.498, file_cluster_8: 14.864
- **Magnitude:** 916.14 | **LOC:** 1263 | **CtrlFlow:** 46.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 0.941; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (52.3%)
- **Documentation Coverage:** 4.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `syntactic_feasibility` **(Many-Argument Workhorses)** (Impact: 191.1)
    * *Intent:* """Returns True if adding (G1_node, G2_node) is syntactically feasible. This function returns True i...
  * `syntactic_feasibility` **(Many-Argument Workhorses)** (Impact: 78.1)
    * *Intent:* """Returns True if adding (G1_node, G2_node) is syntactically feasible. This function returns True i...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 69.9)
    * *Intent:* """Initializes DiGMState object. Pass in the DiGraphMatcher to which this DiGMState belongs and the ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 41.1)
    * *Intent:* """Initializes GMState object. Pass in the GraphMatcher to which this GMState belongs and the new no...
  * `candidate_pairs_iter` **(Compute Cores)** (Impact: 29.1)
    * *Intent:* """Iterator over candidate pairs of nodes in G1 and G2."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 110 instances
* *State Mutation (weighted view):* 353
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 133`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.941
  * `Betweenness (structural):` 0.000531 | `Closeness (structural):` 0.177245
  * `Imports (Out-Degree: 4):` networkx, sys
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `networkx/readwrite/graphml.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.499)
- **Top Global Matches:** file_cluster_4: 6.499, file_cluster_12: 8.523, file_cluster_15: 10.061
- **Magnitude:** 871.42 | **LOC:** 1054 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 0.947; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (52.3%)
- **Documentation Coverage:** 57.377% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_graph_element` **(Many-Argument Workhorses)** (Impact: 45.0)
    * *Intent:* """ Serialize graph G in GraphML to the stream. """
  * `decode_data_elements` **(Many-Argument Workhorses)** (Impact: 36.9)
    * *Intent:* """Use the key information to decode the data XML if present."""
  * `make_graph` **(Many-Argument Workhorses)** (Impact: 31.4)
    * *Intent:* # set default graph type edgedefault = graph_xml.get("edgedefault", None) if G is None: if edgedefau...
  * `indent` **(Compute Cores)** (Impact: 26.8)
    * *Intent:* # in-place prettyprint formatter i = "\n" + level * " " if len(elem): if not elem.text or not elem.t...
  * `attr_type` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* """Infer the attribute type of data named name. Currently this only supports inference of numeric ty...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 136 instances
* *State Mutation (weighted view):* 454
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 182`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 33`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.947
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.291086
  * `Imports (Out-Degree: 11):` collections, lxml.etree, networkx, networkx.utils, numpy, warnings, xml.etree.ElementTree
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `networkx/algorithms/tree/branchings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.567)
- **Top Global Matches:** file_cluster_4: 7.567, file_cluster_12: 8.574, file_cluster_9: 10.617
- **Magnitude:** 832.96 | **LOC:** 1035 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 0.548; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (45.5%)
- **Documentation Coverage:** 36.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maximum_branching` **(Many-Argument Workhorses)** (Impact: 153.5)
  * `edmonds_step_I2` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* """ Perform step I2 from Edmonds' paper First, check if the last step I1 created a cycle. If it did ...
  * `greedy_branching` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* """ Returns a branching obtained through a greedy algorithm. This algorithm is wrong, and cannot giv...
  * `_write_partition` **(Stateful Encapsulated Methods)** (Impact: 22.5)
    * *Intent:* """ Writes the desired partition into the graph to calculate the minimum spanning tree. Also, if one...
  * `maximum_spanning_arborescence` **(Many-Argument Workhorses)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 128 instances
* *State Mutation (weighted view):* 408
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 152`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.548
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.293622
  * `Imports (Out-Degree: 14):` .recognition, dataclasses, networkx, networkx.utils, operator, queue, string
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `networkx/algorithms/tree/mst.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.39)
- **Top Global Matches:** file_cluster_6: 5.39, file_cluster_4: 12.097, file_cluster_8: 12.665
- **Magnitude:** 755.38 | **LOC:** 1323 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **10**; blast radius 0.761; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.2%)
- **Documentation Coverage:** 30.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prim_mst_edges` **(Many-Argument Workhorses)** (Impact: 100.3)
    * *Intent:* """Iterate over edges of Prim's algorithm min/max spanning tree. Parameters ---------- G : NetworkX ...
  * `kruskal_mst_edges` **(Many-Argument Workhorses)** (Impact: 82.1)
  * `random_spanning_tree` **(Many-Argument Workhorses)** (Impact: 56.0)
    * *Intent:* """ Sample a random spanning tree using the edges weights of `G`. This function supports two differe...
  * `boruvka_mst_edges` **(Many-Argument Workhorses)** (Impact: 49.7)
  * `number_of_spanning_trees` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* """Returns the number of spanning trees in `G`. A spanning tree for an undirected graph is a tree th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 312
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 126`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 24`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.761
  * `Betweenness (structural):` 0.000553 | `Closeness (structural):` 0.29605
  * `Imports (Out-Degree: 18):` dataclasses, enum, heapq, itertools, math, networkx, networkx.utils, numpy...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `networkx/algorithms/flow/networksimplex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.108)
- **Top Global Matches:** file_cluster_4: 7.108, file_cluster_12: 8.483, file_cluster_15: 10.628
- **Magnitude:** 713.9 | **LOC:** 663 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 0.573; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (44.2%)
- **Documentation Coverage:** 17.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `network_simplex` **(Many-Argument Workhorses)** (Impact: 130.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `find_apex` **(Compute Cores)** (Impact: 15.1)
    * *Intent:* """ Find the lowest common ancestor of nodes p and q in the spanning tree. """
  * `find_entering_edges` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* """Yield entering edges until none can be found."""
  * `update_potentials` **(Many-Argument Workhorses)** (Impact: 9.5)
    * *Intent:* """ Update the potentials of the nodes in the subtree rooted at a node q connected to its parent p b...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 415
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 171`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.573
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.223685
  * `Imports (Out-Degree: 6):` itertools, math, networkx, networkx.utils
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `networkx/algorithms/tests/test_smallworld.py` (PYTHON) | Magnitude: 49.38 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Variable Declarations (core_var_decl: 30), State Mutation (state_mutation: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `networkx/algorithms/tests/test_walks.py` (PYTHON) | Magnitude: 93.78 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Variable Declarations (core_var_decl: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 44), State Mutation (state_mutation: 44)
- `networkx/algorithms/connectivity/tests/test_kcutsets.py` (PYTHON) | Magnitude: 241.18 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 166), Variable Declarations (core_var_decl: 74), State Mutation (state_mutation: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `networkx/classes/tests/test_reportviews.py` (PYTHON) | Magnitude: 1172.3 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1161), Structural Keywords (return/def/void/export) (structural_boundaries: 646), Defensive Checks (assert/try/guards) (safety: 443), State Mutation (state_mutation: 372)
- `networkx/classes/graph.py` (PYTHON) | Magnitude: 545.26 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 328), Structural Keywords (return/def/void/export) (structural_boundaries: 123), State Mutation (state_mutation: 87), Branches & Conditionals (branch: 63)
- `networkx/algorithms/tests/test_clique.py` (PYTHON) | Magnitude: 126.06 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 253), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Variable Declarations (core_var_decl: 54), State Mutation (state_mutation: 47)
- `networkx/algorithms/operators/tests/test_all.py` (PYTHON) | Magnitude: 157.62 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 249), Variable Declarations (core_var_decl: 108), State Mutation (state_mutation: 95), Short Names (design_short_vars: 84)
- `networkx/utils/tests/test_misc.py` (PYTHON) | Magnitude: 205.4 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 266), Structural Keywords (return/def/void/export) (structural_boundaries: 127), Variable Declarations (core_var_decl: 117), Defensive Checks (assert/try/guards) (safety: 103)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `networkx/algorithms/bipartite/tests/test_cluster.py` (PYTHON) | Magnitude: 39.22 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 24), Defensive Checks (assert/try/guards) (safety: 19)
- `networkx/readwrite/tests/test_adjlist.py` (PYTHON) | Magnitude: 195.72 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 296), Variable Declarations (core_var_decl: 112), State Mutation (state_mutation: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 92)
- `networkx/algorithms/approximation/tests/test_maxcut.py` (PYTHON) | Magnitude: 59.38 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 17)
- `networkx/algorithms/centrality/current_flow_closeness.py` (PYTHON) | Magnitude: 45.76 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `networkx/algorithms/tree/recognition.py` (PYTHON) | Magnitude: 52.96 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Branches & Conditionals (branch: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Decorators, Annotations & Attributes (decorators: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `networkx/algorithms/tests/test_smetric.py` (PYTHON) | Magnitude: 3.2 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Test Assertions (test: 2), Imports & Includes (import: 2), Space Indentation (indent_spaces: 2)
- `networkx/algorithms/operators/unary.py` (PYTHON) | Magnitude: 22.82 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 3)
- `networkx/readwrite/tests/test_graphml.py` (PYTHON) | Magnitude: 505.36 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 635), Variable Declarations (core_var_decl: 246), Structural Keywords (return/def/void/export) (structural_boundaries: 229), State Mutation (state_mutation: 223)
- `examples/algorithms/plot_parallel_betweenness.py` (PYTHON) | Magnitude: 44.84 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Variable Declarations (core_var_decl: 15), State Mutation (state_mutation: 14), snake_case Names (design_snake_case: 14)
- `examples/drawing/plot_multigraphs.py` (PYTHON) | Magnitude: 33.26 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `networkx/algorithms/flow/utils.py` (PYTHON) | Magnitude: 170.62 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), State Mutation (state_mutation: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 24)
- `networkx/algorithms/connectivity/edge_kcomponents.py` (PYTHON) | Magnitude: 250.9 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Branches & Conditionals (branch: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 37), State Mutation (state_mutation: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/milestone-merged-prs.yaml` (YAML) | Magnitude: 15.32 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Documentation Blocks (doc: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `networkx/classes/tests/test_filters.py` (PYTHON) | Magnitude: 57.78 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Defensive Checks (assert/try/guards) (safety: 79), Test Assertions (test: 64)
- `networkx/algorithms/centrality/tests/test_betweenness_centrality_subset.py` (PYTHON) | Magnitude: 251.16 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 288), Variable Declarations (core_var_decl: 108), State Mutation (state_mutation: 93), snake_case Names (design_snake_case: 85)
- `examples/external/plot_iplotx.py` (PYTHON) | Magnitude: 0.02 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 16), Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `networkx/algorithms/centrality/tests/test_load_centrality.py` (PYTHON) | Magnitude: 219.14 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 289), State Mutation (state_mutation: 67), Variable Declarations (core_var_decl: 64), Short Names (design_short_vars: 53)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `networkx/algorithms/tree/distance_measures.py` (PYTHON) | Magnitude: 118.64 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), State Mutation (state_mutation: 21), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 15)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/test.yml` -> Churn: **92.08%** | Cog Load: 11.419% | Debt: 94.3702%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `networkx/drawing/layout.py` -> **Fabio Zanini** (100.0% isolated ownership) | Magnitude: 1589.02
- `networkx/algorithms/planarity.py` -> **Varand Arakelian** (100.0% isolated ownership) | Magnitude: 1257.36
- `networkx/algorithms/cycles.py` -> **Ross Barnowski** (100.0% isolated ownership) | Magnitude: 1151.12
- `networkx/algorithms/isomorphism/ismags.py` -> **Dan Schult** (100.0% isolated ownership) | Magnitude: 1118.76
- `networkx/algorithms/isomorphism/tests/test_vf2pp_helpers.py` -> **Dan Schult** (100.0% isolated ownership) | Magnitude: 1074.38

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `networkx/__init__.py` -> **Severity: 15.142** (Bridge: 0.3028 * Flux: 50.0%)
- `networkx/classes/function.py` -> **Severity: 0.724** (Bridge: 0.0072 * Flux: 100.0%)
- `networkx/classes/graph.py` -> **Severity: 0.531** (Bridge: 0.0053 * Flux: 100.0%)
- `networkx/utils/backends.py` -> **Severity: 0.289** (Bridge: 0.0029 * Flux: 100.0%)
- `networkx/generators/classic.py` -> **Severity: 0.245** (Bridge: 0.0024 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `networkx/__init__.py` -> **Severity: 67.594** (Embedded: 0.8449 * Error Risk: 80.0%)
- `networkx/classes/graph.py` -> **Severity: 43.575** (Embedded: 0.6213 * Error Risk: 70.1328%)
- `networkx/utils/__init__.py` -> **Severity: 41.065** (Embedded: 0.5133 * Error Risk: 80.0%)
- `networkx/algorithms/__init__.py` -> **Severity: 40.776** (Embedded: 0.4337 * Error Risk: 94.0294%)
- `networkx/generators/__init__.py` -> **Severity: 40.045** (Embedded: 0.434 * Error Risk: 92.2728%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `networkx/__init__.py` -> **Severity: 10814.0** (Blast Radius: 108.14 * Doc Risk: 100.0%)
- `networkx/exception.py` -> **Severity: 6651.7** (Blast Radius: 66.517 * Doc Risk: 100.0%)
- `networkx/utils/backends.py` -> **Severity: 2764.425** (Blast Radius: 57.072 * Doc Risk: 48.4375%)
- `networkx/utils/configs.py` -> **Severity: 1413.748** (Blast Radius: 14.601 * Doc Risk: 96.8254%)
- `networkx/utils/misc.py` -> **Severity: 1291.223** (Blast Radius: 26.241 * Doc Risk: 49.2063%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 1102 literal sites + 7 sites through wrappers = 1109

- `pop_attr` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `networkx/readwrite/gml.py`
- `_stub_func` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `networkx/utils/tests/test_backends.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 33925 call pairs -- scoped 48.5%, unique 0.0%, ambiguous 13.5%, external 37.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 33883 | 48.6% | 0.0% | 13.6% | 37.9% |
| javascript | 42 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 588 source files by call graph, 0 headers by include count, 146 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `networkx/classes/graph.py` | 293 (+148 possible) | 1126 | 675 |
| `networkx/classes/digraph.py` | 217 (+192 possible) | 726 | 227 |
| `networkx/utils/backends.py` | 193 (+1 possible) | 0 | 4 |
| `networkx/generators/classic.py` | 181 (+64 possible) | 733 | 199 |
| `networkx/readwrite/graphml.py` | 149 | 335 | 1087 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 231 | 231 | 0 |
| matplotlib | 82 | 98 | 0 |
| numpy | 64 | 65 | 0 |
| scipy | 35 | 35 | 0 |
| pandas | 7 | 7 | 0 |
| geopandas | 4 | 4 | 0 |
| libpysal | 4 | 5 | 0 |
| contextily | 3 | 3 | 0 |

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
