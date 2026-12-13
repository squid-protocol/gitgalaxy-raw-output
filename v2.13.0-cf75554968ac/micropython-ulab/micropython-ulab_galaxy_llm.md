# ARCHITECTURAL_BRIEF: micropython-ulab
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/v923z/micropython-ulab` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 195 analyzed artifact(s), 19322 LOC.
- **Load-bearing artifact:** `snippets/numpy/__init__.py` -- 73 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `code/numpy/numpy.c` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `code/ndarray.c` at magnitude 2363.32 (structural weight, not risk).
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
| Total Artifacts | 333 |
| Analyzed Artifacts (Scanned) | 195 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 138 |
| Total LOC | 19322 |
| Volatility Index | 0.046 |
| % Scanned of codebase = | 58.6% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5416 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5505 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3585 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 12 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 113 | 3387 | 57.9% |
| C | 66 | 15647 | 33.8% |
| MARKDOWN | 5 | 0 | 2.6% |
| SHELL | 4 | 128 | 2.1% |
| PLAINTEXT | 3 | 0 | 1.5% |
| MAKEFILE | 2 | 47 | 1.0% |
| YAML | 1 | 87 | 0.5% |
| BATCH | 1 | 26 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 195 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 58%, Data / Markup / Trivial 17%, Many-Argument Workhorses Files 11%, Compute Cores Files 3%, Large Core Modules (2) 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 187 | 95.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 4.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 138*

**Composition by Extension & Reason:**
- `.exp`: 92x Excluded (Unsupported Extension: '.exp'), 1x Unsupported Format (.exp)
- `.ipynb`: 20x Excluded (Unsupported Extension: '.ipynb')
- `.rst`: 16x Excluded (Unsupported Extension: '.rst')
- `.sh`: 4x Excluded (ignored directory: build)
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tpl`: 2x Excluded (Unsupported Extension: '.tpl')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.7 | 20.1 | 7.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.6 | 49.9 | 55.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 6.7 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 88.9 | 0.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 19.7 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 24.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 380 | 39 | 5 | `code/ndarray.c` |
| cleanup | 24 | 7 | 0 | `run-tests` |
| guards | 675 | 129 | 9 | `code/ndarray.c` |
| danger | 514 | 100 | 6 | `code/numpy/carray/carray.c` |
| concurrency | 11 | 4 | 0 | `run-tests` |
| connectivity | 387 | 67 | 4 | `code/ndarray.h` |
| io | 52 | 6 | 0 | `run-tests` |
| crypto | 0 | 0 | 0 | - |
| ipc | 15 | 1 | 0 | `run-tests` |
| time | 0 | 0 | 0 | - |
| serialization | 2 | 2 | 0 | `snippets/json_to_ndarray.py` |
| regex | 3 | 1 | 0 | `run-tests` |
| events | 2 | 1 | 0 | `run-tests` |
| tests | 2 | 1 | 0 | `tests/1d/numpy/universal_functions.py` |
| docs | 17 | 8 | 0 | `snippets/scipy/signal/filter_design.py` |
| debt | 883 | 113 | 10 | `tests/2d/numpy/numericals.py` |
| mutation | 7189 | 151 | 119 | `code/ndarray.c` |
| dead_code | 84 | 20 | 1 | `code/ndarray.c` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `code/numpy/io/io.c` |
| ml_ai | 182 | 108 | 1 | `code/numpy/vector.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `run-tests` (Hits: 20)
- `code/numpy/io/io.c` (Hits: 16)
- `tests/2d/numpy/savetxt.py` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`snippets/numpy/__init__.py`) — 73 inbound connections
2. **ulab.h** (`code/ulab.h`) — 43 inbound connections
3. **ndarray.h** (`code/ndarray.h`) — 34 inbound connections
4. **ndarray.c** (`code/ndarray.c`) — 23 inbound connections
5. **ulab_tools.h** (`code/ulab_tools.h`) — 23 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **numpy.c** (`code/numpy/numpy.c`) — 19 outbound dependencies
2. **ulab.c** (`code/ulab.c`) — 18 outbound dependencies
3. **ndarray.c** (`code/ndarray.c`) — 15 outbound dependencies
4. **transform.c** (`code/numpy/transform.c`) — 13 outbound dependencies
5. **run-tests** (`run-tests`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ndarray_binary_more` **(Many-Argument Workhorses)** (@ `code/ndarray_operators.c`) -> Impact: **321.1** | LOC: 142
- `ndarray_binary_logical` **(Many-Argument Workhorses)** (@ `code/ndarray_operators.c`) -> Impact: **283.6** | LOC: 184
- `ndarray_binary_equality` **(Many-Argument Workhorses)** (@ `code/ndarray_operators.c`) -> Impact: **235.4** | LOC: 125
- `ndarray_unary_op` **(Many-Argument Workhorses)** (@ `code/ndarray.c`) -> Impact: **180.1** | LOC: 346
- `ndarray_binary_op` **(Many-Argument Workhorses)** (@ `code/ndarray.c`) -> Impact: **170.9** | LOC: 218
- `ndarray_binary_subtract` **(Many-Argument Workhorses)** (@ `code/ndarray_operators.c`) -> Impact: **155.9** | LOC: 102
- `ndarray_binary_true_divide` **(Many-Argument Workhorses)** (@ `code/ndarray_operators.c`) -> Impact: **155.3** | LOC: 89
- `run_tests` **(Many-Argument Workhorses)** (@ `run-tests`) -> Impact: **154.5** | LOC: 248
- `ndarray_binary_modulo` **(Many-Argument Workhorses)** (@ `code/ndarray_operators.c`) -> Impact: **150.3** | LOC: 96
- `ndarray_binary_floor_divide` **(Many-Argument Workhorses)** (@ `code/ndarray_operators.c`) -> Impact: **150.2** | LOC: 93

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `code/numpy` | 22 | 5656.94 | 28.22% | 2.68% |
| `code` | 12 | 5531.54 | 27.16% | 15.93% |
| `tests/2d/numpy` | 46 | 1271.62 | 10.64% | 0.0% |
| `snippets/scipy/signal` | 2 | 1086.56 | 28.74% | 5.49% |
| `code/numpy/carray` | 4 | 1038.04 | 18.58% | 13.59% |
| `__monolith__` | 9 | 921.84 | 32.52% | 1.28% |
| `code/numpy/io` | 2 | 819.8 | 36.9% | 0.0% |
| `code/numpy/linalg` | 4 | 761.4 | 35.08% | 10.62% |
| `code/scipy/integrate` | 2 | 658.26 | 32.67% | 0.0% |
| `tests/1d/numpy` | 14 | 455.16 | 12.84% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/build.yml` -> **99.9876%** Exposure
- `code/ulab_tools.c` -> **99.5405%** Exposure
- `snippets/numpy/core/fromnumeric.py` -> **97.0688%** Exposure
- `code/numpy/ndarray/ndarray_iter.c` -> **81.7574%** Exposure
- `snippets/rclass.py` -> **79.35%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `build.sh` -> **100.0%** Exposure
- `code/micropython.mk` -> **100.0%** Exposure
- `code/ndarray.c` -> **100.0%** Exposure
- `code/numpy/approx.c` -> **100.0%** Exposure
- `code/numpy/bitwise.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `code/ndarray.c` -> **22** Orphaned Functions | **0** Duplicates
- `code/ndarray_operators.c` -> **14** Orphaned Functions | **0** Duplicates
- `code/ulab_tools.c` -> **12** Orphaned Functions | **0** Duplicates
- `code/numpy/carray/carray.c` -> **6** Orphaned Functions | **0** Duplicates
- `.github/workflows/build.yml` -> **0** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `546` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `code/ndarray.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.109)
- **Top Global Matches:** file_cluster_6: 7.109, file_cluster_4: 8.91, file_cluster_12: 16.061
- **Magnitude:** 2363.32 | **LOC:** 2118 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **15**; blast radius 12.467; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ndarray_unary_op` **(Many-Argument Workhorses)** (Impact: 180.1)
  * `ndarray_binary_op` **(Many-Argument Workhorses)** (Impact: 170.9)
  * `ndarray_assign_from_boolean_index` **(Many-Argument Workhorses)** (Impact: 133.6)
  * `ndarray_dtype_make_new` **(Many-Argument Workhorses)** (Impact: 54.1)
  * `ndarray_print` **(Many-Argument Workhorses)** (Impact: 50.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 305 instances
* *State Mutation (weighted view):* 951
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 461`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 186`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 341`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.467
  * `Betweenness (structural):` 0.003152 | `Closeness (structural):` 0.11932
  * `Imports (Out-Degree: 8):` math.h, ndarray.h, ndarray_operators.h, carray.h, carray_tools.h, binary.h, obj.h, objint.h...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `code/ndarray_operators.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 20.868)
- **Top Global Matches:** file_cluster_3: 20.868, file_cluster_1: 29.295, file_cluster_8: 42.022
- **Magnitude:** 2353.18 | **LOC:** 1246 | **CtrlFlow:** 59.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 3.46; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ndarray_binary_more` **(Many-Argument Workhorses)** (Impact: 321.1)
  * `ndarray_binary_logical` **(Many-Argument Workhorses)** (Impact: 283.6)
  * `ndarray_binary_equality` **(Many-Argument Workhorses)** (Impact: 235.4)
  * `ndarray_binary_subtract` **(Many-Argument Workhorses)** (Impact: 155.9)
  * `ndarray_binary_true_divide` **(Many-Argument Workhorses)** (Impact: 155.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 134 instances
* *State Mutation (weighted view):* 404
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 662`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 136`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.46
  * `Betweenness (structural):` 4.3e-05 | `Closeness (structural):` 0.064433
  * `Imports (Out-Degree: 8):` math.h, ndarray.h, ndarray_operators.h, carray.h, objtuple.h, runtime.h, ulab.h, ulab_tools.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `code/numpy/numerical.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.123)
- **Top Global Matches:** file_cluster_8: 9.123, file_cluster_3: 18.002, file_cluster_6: 20.05
- **Magnitude:** 1457.5 | **LOC:** 1430 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.7%), Complexity Load (formerly Cognitive Load) (76.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `numerical_sum_mean_std_ndarray` **(Many-Argument Workhorses)** (Impact: 111.7)
  * `numerical_all_any` **(Many-Argument Workhorses)** (Impact: 105.6)
  * `numerical_cross` **(Many-Argument Workhorses)** (Impact: 83.1)
    * *Intent:* //| def cross(a: ulab.numpy.ndarray, b: ulab.numpy.ndarray) -> ulab.numpy.ndarray: //| """Return the...
  * `numerical_argmin_argmax_ndarray` **(Many-Argument Workhorses)** (Impact: 79.4)
  * `numerical_roll` **(Many-Argument Workhorses)** (Impact: 68.0)
    * *Intent:* //| def roll(array: ulab.numpy.ndarray, distance: int, *, axis: Optional[int] = None) -> None: //| "...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 204 instances
* *State Mutation (weighted view):* 638
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 230`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` ulab.h, ulab_tools.h, carray_tools.h, math.h, numerical.h, builtin.h, misc.h, obj.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/create.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.195)
- **Top Global Matches:** file_cluster_3: 7.195, file_cluster_8: 24.075, file_cluster_6: 36.928
- **Magnitude:** 1111.08 | **LOC:** 1217 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_take` **(Many-Argument Workhorses)** (Impact: 99.5)
  * `create_meshgrid` **(Many-Argument Workhorses)** (Impact: 66.0)
    * *Intent:* //| def meshgrid(*xi, indexing="xy"): //| """ //| .. param: xi //| 1-D arrays representing the coord...
  * `create_concatenate` **(Many-Argument Workhorses)** (Impact: 55.7)
    * *Intent:* //| def concatenate(arrays: Tuple[ulab.numpy.ndarray], *, axis: int = 0) -> ulab.numpy.ndarray: //| ...
  * `create_arange` **(Many-Argument Workhorses)** (Impact: 48.8)
    * *Intent:* //| """ //| .. param: start //| First value in the array, optional, defaults to 0 //| .. param: stop...
  * `create_logspace` **(Many-Argument Workhorses)** (Impact: 40.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 180 instances
* *State Mutation (weighted view):* 550
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 190`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ulab.h, ulab_tools.h, create.h, math.h, obj.h, runtime.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `snippets/scipy/signal/filter_design.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.826)
- **Top Global Matches:** file_cluster_6: 6.826, file_cluster_4: 8.583, file_cluster_12: 15.432
- **Magnitude:** 1076.04 | **LOC:** 1480 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 11.943; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (57.5%)
- **Documentation Coverage:** 63.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iirfilter` **(Many-Argument Workhorses)** (Impact: 102.4)
  * `zpk2sos` **(Many-Argument Workhorses)** (Impact: 77.0)
    * *Intent:* """ Return second-order sections from zeros, poles, and gain of a system Parameters ---------- z : a...
  * `buttord` **(Many-Argument Workhorses)** (Impact: 58.8)
    * *Intent:* """Butterworth filter order selection. Return the order of the lowest order digital or analog Butter...
  * `zpk2tf` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* """ Return polynomial transfer function representation from zeros and poles Parameters ---------- z ...
  * `_cplxreal` **(Many-Argument Workhorses)** (Impact: 22.5)
    * *Intent:* """ Split into complex and real parts, combining conjugate pairs. The 1-D input vector `z` is split ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 204 instances
* *State Mutation (weighted view):* 657
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 249`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.943
  * `Betweenness (structural):` 0.001602 | `Closeness (structural):` 0.020619
  * `Imports (Out-Degree: 8):` ...numpy, math, ulab
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `code/numpy/carray/carray.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.656)
- **Top Global Matches:** file_cluster_8: 10.656, file_cluster_6: 15.604, file_cluster_4: 23.568
- **Magnitude:** 971.46 | **LOC:** 835 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 3.857; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `carray_binary_subtract` **(Many-Argument Workhorses)** (Impact: 92.4)
  * `carray_binary_equal_not_equal` **(Many-Argument Workhorses)** (Impact: 75.6)
  * `carray_binary_add` **(Many-Argument Workhorses)** (Impact: 68.6)
  * `carray_binary_divide` **(Many-Argument Workhorses)** (Impact: 65.6)
  * `carray_binary_multiply` **(Many-Argument Workhorses)** (Impact: 38.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 130 instances
* *State Mutation (weighted view):* 444
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 169`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 184`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.857
  * `Betweenness (structural):` 3.9e-05 | `Closeness (structural):` 0.065748
  * `Imports (Out-Degree: 6):` ndarray.h, ulab.h, ulab_tools.h, carray.h, math.h, builtin.h, misc.h, obj.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `code/numpy/io/io.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.035)
- **Top Global Matches:** file_cluster_3: 6.035, file_cluster_8: 20.419, file_cluster_6: 33.352
- **Magnitude:** 806.16 | **LOC:** 807 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (73.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `io_loadtxt` **(Many-Argument Workhorses)** (Impact: 146.1)
  * `io_load` **(Compute Cores)** (Impact: 79.9)
  * `io_savetxt` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `io_save` **(Many-Argument Workhorses)** (Impact: 34.7)
  * `io_format_float` **(Many-Argument Workhorses)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 428
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 150`
* *Architecture:* File & Network I/O `io: 16`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ndarray.h, ulab_tools.h, vfs.h, io.h, math.h, builtin.h, formatfloat.h, obj.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `run-tests` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.568)
- **Top Global Matches:** file_cluster_8: 7.568, file_cluster_6: 11.26, file_cluster_4: 19.539
- **Magnitude:** 765.82 | **LOC:** 571 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.931; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.7%), Concurrency Surface (formerly Concurrency) (88.9%), Guard Balance (formerly Safety Score) (82.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_tests` **(Many-Argument Workhorses)** (Impact: 154.5)
  * `run_micropython` **(Many-Argument Workhorses)** (Impact: 99.3)
  * `run_one_test` **(Compute Cores)** (Impact: 46.2)
  * `main` **(I/O & Config Routines)** (Impact: 24.1)
  * `convert_regex_escapes` **(Type Conversions)** (Impact: 10.7)
    * *Intent:* # unescape wanted regex chars and escape unwanted ones
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 106 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 348
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 136`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` argparse, glob, multiprocessing, multiprocessing.pool, os, platform, pty, pyboard...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/compare.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.478)
- **Top Global Matches:** file_cluster_8: 11.478, file_cluster_3: 16.432, file_cluster_6: 22.615
- **Magnitude:** 663.64 | **LOC:** 774 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.4%), Guard Balance (formerly Safety Score) (77.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compare_function` **(Many-Argument Workhorses)** (Impact: 127.0)
  * `compare_bincount` **(Many-Argument Workhorses)** (Impact: 74.2)
  * `compare_where` **(Many-Argument Workhorses)** (Impact: 41.5)
    * *Intent:* //| //| :param condition: //| Input scalar or array. If an element (or scalar) is truthy, //| the co...
  * `compare_nonzero` **(Compute Cores)** (Impact: 35.9)
    * *Intent:* //| def nonzero(x: _ScalarOrArrayLike) -> ulab.numpy.ndarray: //| """ //| Returns the indices of ele...
  * `compare_isinf_isfinite` **(Stateful Encapsulated Methods)** (Impact: 35.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 102`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` ndarray_operators.h, ulab.h, ulab_tools.h, carray_tools.h, compare.h, math.h, misc.h, obj.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/bitwise.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.197)
- **Top Global Matches:** file_cluster_3: 10.197, file_cluster_8: 16.736, file_cluster_6: 29.188
- **Magnitude:** 660.46 | **LOC:** 431 | **CtrlFlow:** 40.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bitwise_left_shift_loop` **(Many-Argument Workhorses)** (Impact: 87.9)
  * `bitwise_right_shift_loop` **(Many-Argument Workhorses)** (Impact: 87.9)
  * `bitwise_bitwise_and_loop` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `bitwise_bitwise_or_loop` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `bitwise_bitwise_xor_loop` **(Many-Argument Workhorses)** (Impact: 74.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 67`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` bitwise.h, math.h, obj.h, runtime.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/scipy/integrate/integrate.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.748)
- **Top Global Matches:** file_cluster_6: 5.748, file_cluster_4: 9.282, file_cluster_8: 16.02
- **Magnitude:** 641.92 | **LOC:** 702 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tanhsinh` **(Many-Argument Workhorses)** (Impact: 81.8)
    * *Intent:* // integrate function f, range a..b, max levels n, error tolerance eps
  * `exp_sinh_opt_d` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* // Tanh-Sinh, Sinh-Sinh and Exp-Sinh quadrature // https://www.genivia.com/qthsh.html // return opti...
  * `qromb` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* // Romberg quadrature // This function is deprecated as of SciPy 1.12.0 and will be removed in SciPy...
  * `qakro` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `integrate_tanhsinh` **(Stateful Encapsulated Methods)** (Impact: 14.1)
    * *Intent:* //| ) -> float: //| """ //| :param callable f: The function to integrate //| :param float a: The low...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 378
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 132`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ndarray.h, ulab.h, ulab_tools.h, integrate.h, math.h, misc.h, obj.h, objtuple.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/linalg/linalg.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.127)
- **Top Global Matches:** file_cluster_8: 9.127, file_cluster_6: 18.437, file_cluster_3: 20.716
- **Magnitude:** 526.2 | **LOC:** 543 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `linalg_qr` **(Many-Argument Workhorses)** (Impact: 54.0)
    * *Intent:* //| def qr(m: ulab.numpy.ndarray) -> Tuple[ulab.numpy.ndarray, ulab.numpy.ndarray]: //| """ //| :par...
  * `linalg_norm` **(Many-Argument Workhorses)** (Impact: 38.2)
    * *Intent:* //| def norm(x: ulab.numpy.ndarray) -> float: //| """ //| :param ~ulab.numpy.ndarray x: a vector or ...
  * `linalg_cholesky` **(Compute Cores)** (Impact: 24.0)
    * *Intent:* //| def cholesky(A: ulab.numpy.ndarray) -> ulab.numpy.ndarray: //| """ //| :param ~ulab.numpy.ndarra...
  * `linalg_det` **(Compute Cores)** (Impact: 21.3)
    * *Intent:* //| def det(m: ulab.numpy.ndarray) -> float: //| """ //| :param: m, a square matrix //| :return floa...
  * `linalg_eig` **(Stateful Encapsulated Methods)** (Impact: 13.8)
    * *Intent:* //| def eig(m: ulab.numpy.ndarray) -> Tuple[ulab.numpy.ndarray, ulab.numpy.ndarray]: //| """ //| :pa...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 118 instances
* *State Mutation (weighted view):* 360
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 124`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` ulab.h, ulab_tools.h, carray_tools.h, linalg.h, math.h, misc.h, obj.h, runtime.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/vector.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.238)
- **Top Global Matches:** file_cluster_6: 8.238, file_cluster_4: 12.105, file_cluster_8: 16.203
- **Magnitude:** 502.72 | **LOC:** 979 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.1%), Complexity Load (formerly Cognitive Load) (30.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vector_exp` **(Many-Argument Workhorses)** (Impact: 110.1)
  * `vector_generic_vector` **(Many-Argument Workhorses)** (Impact: 53.4)
  * `vector_sqrt` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `vector_arctan2` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* //| def arctan2(ya: _ScalarOrArrayLike, xa: _ScalarOrArrayLike) -> _ScalarOrNdArray: //| """Computes...
  * `vector_vectorized_function_call` **(Many-Argument Workhorses)** (Impact: 26.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 61`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` ulab.h, ulab_tools.h, carray_tools.h, math.h, binary.h, obj.h, objarray.h, runtime.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/transform.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.766)
- **Top Global Matches:** file_cluster_3: 7.766, file_cluster_8: 21.24, file_cluster_6: 33.974
- **Magnitude:** 403.7 | **LOC:** 457 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (68.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transform_delete` **(Many-Argument Workhorses)** (Impact: 74.8)
  * `transform_compress` **(Many-Argument Workhorses)** (Impact: 48.7)
  * `transform_dot` **(Many-Argument Workhorses)** (Impact: 25.3)
    * *Intent:* //| def dot(m1: ulab.numpy.ndarray, m2: ulab.numpy.ndarray) -> Union[ulab.numpy.ndarray, _float]: //...
  * `transform_size` **(Stateful Encapsulated Methods)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 13`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` ulab.h, ulab_tools.h, carray_tools.h, math.h, numerical.h, misc.h, obj.h, runtime.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/utils/utils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.494)
- **Top Global Matches:** file_cluster_8: 9.494, file_cluster_6: 18.285, file_cluster_3: 21.281
- **Magnitude:** 362.82 | **LOC:** 415 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (72.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `utils_from_intbuffer_helper` **(Many-Argument Workhorses)** (Impact: 89.1)
  * `utils_spectrogram` **(Many-Argument Workhorses)** (Impact: 72.6)
    * *Intent:* //| import ulab.numpy //| //| def spectrogram(r: ulab.numpy.ndarray) -> ulab.numpy.ndarray: //| """ ...
  * `utils_from_int16_buffer` **(Encapsulated Accessors)** (Impact: 2.1)
  * `utils_from_uint16_buffer` **(Encapsulated Accessors)** (Impact: 2.1)
  * `utils_from_int32_buffer` **(Encapsulated Accessors)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` fft_tools.h, ulab_tools.h, math.h, misc.h, obj.h, runtime.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/ulab_tools.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 10.169)
- **Top Global Matches:** file_cluster_7: 10.169, file_cluster_12: 10.394, file_cluster_5: 11.619
- **Magnitude:** 315.16 | **LOC:** 332 | **CtrlFlow:** 37.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **5**; blast radius 8.392; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ndarray_upcast_dtype` **(Compute Cores)** (Impact: 43.1)
  * `ulab_tools_inspect_out` **(Many-Argument Workhorses)** (Impact: 20.9)
  * `ndarray_get_float_index` **(Type Conversions)** (Impact: 18.7)
  * `ndarray_get_float_value` **(Type Conversions)** (Impact: 16.3)
  * `tools_reduce_axes` **(Many-Argument Workhorses)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.392
  * `Betweenness (structural):` 0.000293 | `Closeness (structural):` 0.100677
  * `Imports (Out-Degree: 4):` ndarray.h, runtime.h, string.h, ulab.h, ulab_tools.h
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `code/numpy/fft/fft_tools.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.496)
- **Top Global Matches:** file_cluster_9: 8.496, file_cluster_12: 12.051, file_cluster_7: 13.525
- **Magnitude:** 307.88 | **LOC:** 267 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 2.751; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fft_fft_ifft` **(Many-Argument Workhorses)** (Impact: 34.9)
  * `fft_fft_ifft` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* /* * The following function is a helper interface to the python side. * It has been factored out fro...
  * `fft_kernel` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `fft_kernel` **(Many-Argument Workhorses)** (Impact: 18.2)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 81`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.751
  * `Betweenness (structural):` 0.000219 | `Closeness (structural):` 0.010309
  * `Imports (Out-Degree: 6):` ndarray.h, ulab_tools.h, carray_tools.h, fft_tools.h, math.h, runtime.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `code/scipy/optimize/optimize.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.149)
- **Top Global Matches:** file_cluster_6: 7.149, file_cluster_4: 9.31, file_cluster_16: 15.739
- **Magnitude:** 229.2 | **LOC:** 418 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.2%), Complexity Load (formerly Cognitive Load) (64.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `optimize_fmin` **(Many-Argument Workhorses)** (Impact: 44.5)
    * *Intent:* //| ) -> float: //| """ //| :param callable f: The function to bisect //| :param float x0: The initi...
  * `optimize_bisect` **(Stateful Encapsulated Methods)** (Impact: 20.2)
    * *Intent:* //| ) -> float: //| """ //| :param callable f: The function to bisect //| :param float a: The left s...
  * `optimize_jacobi` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `optimize_curve_fit` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `optimize_newton` **(Stateful Encapsulated Methods)** (Impact: 13.9)
    * *Intent:* //| ) -> float: //| """ //| :param callable f: The function to bisect //| :param float x0: The initi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ndarray.h, ulab.h, ulab_tools.h, math.h, optimize.h, misc.h, obj.h, runtime.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/poly.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.727)
- **Top Global Matches:** file_cluster_8: 7.727, file_cluster_6: 17.753, file_cluster_3: 20.243
- **Magnitude:** 223.3 | **LOC:** 219 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poly_polyfit` **(Many-Argument Workhorses)** (Impact: 42.1)
  * `poly_polyval` **(Many-Argument Workhorses)** (Impact: 18.5)
  * `poly_eval` **(Stateful Encapsulated Methods)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` ulab.h, ulab_tools.h, carray_tools.h, linalg_tools.h, poly.h, obj.h, objarray.h, runtime.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/scipy/linalg/linalg.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 10.23)
- **Top Global Matches:** file_cluster_9: 10.23, file_cluster_12: 12.381, file_cluster_7: 13.185
- **Magnitude:** 223.14 | **LOC:** 282 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `solve_triangular` **(Many-Argument Workhorses)** (Impact: 30.9)
    * *Intent:* //| def solve_triangular(A: ulab.numpy.ndarray, b: ulab.numpy.ndarray, lower: bool) -> ulab.numpy.nd...
  * `cho_solve` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* //| def cho_solve(L: ulab.numpy.ndarray, b: ulab.numpy.ndarray) -> ulab.numpy.ndarray: //| """ //| :...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 73`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` linalg_tools.h, ulab.h, ulab_tools.h, linalg.h, math.h, misc.h, obj.h, runtime.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/random/random.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.572)
- **Top Global Matches:** file_cluster_6: 7.572, file_cluster_4: 9.735, file_cluster_16: 16.432
- **Magnitude:** 209.44 | **LOC:** 362 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.8%), Complexity Load (formerly Cognitive Load) (56.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `random_random` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `random_normal` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `random_generator_make_new` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `random_uniform` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `pcg32_next` **(Encapsulated Accessors)** (Impact: 3.2)
    * *Intent:* // END OF GENERATOR COMPONENTS
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 50`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` math.h, builtin.h, obj.h, runtime.h, random.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/numpy/linalg/linalg_tools.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.388)
- **Top Global Matches:** file_cluster_9: 5.388, file_cluster_15: 11.96, file_cluster_16: 12.082
- **Magnitude:** 201.68 | **LOC:** 171 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 2.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `linalg_jacobi_rotations` **(Many-Argument Workhorses)** (Impact: 34.2)
    * *Intent:* /* * The following function calculates the eigenvalues and eigenvectors of a symmetric * real matrix...
  * `linalg_invert_matrix` **(Compute Cores)** (Impact: 25.3)
    * *Intent:* /* * The following function inverts a matrix, whose entries are given in the input array * The funct...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.37
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.010309
  * `Imports (Out-Degree: 1):` linalg_tools.h, math.h, runtime.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `code/numpy/approx.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.055)
- **Top Global Matches:** file_cluster_3: 9.055, file_cluster_8: 21.806, file_cluster_6: 34.352
- **Magnitude:** 186.12 | **LOC:** 228 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.931; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `approx_interp` **(Many-Argument Workhorses)** (Impact: 40.4)
    * *Intent:* //| left: Optional[_float] = None, //| right: Optional[_float] = None //| ) -> ulab.numpy.ndarray: /...
  * `approx_trapz` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* //| def trapz(y: ulab.numpy.ndarray, x: Optional[ulab.numpy.ndarray] = None, dx: _float = 1.0) -> _f...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 51`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` ulab.h, ulab_tools.h, approx.h, carray_tools.h, math.h, misc.h, obj.h, runtime.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/ndarray.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 4.382)
- **Top Global Matches:** file_cluster_17: 4.382, file_cluster_2: 6.031, file_cluster_15: 7.149
- **Magnitude:** 167.48 | **LOC:** 809 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **5**; blast radius 47.512; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (84.9%), Guard Balance (formerly Safety Score) (56.8%), Dead Code Surface (formerly Dead Code) (5.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 57`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 77`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 47.512
  * `Betweenness (structural):` 0.000178 | `Closeness (structural):` 0.209343
  * `Imports (Out-Degree: 1):` binary.h, objarray.h, objlist.h, objstr.h, ulab.h
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `code/numpy/numerical.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 4.65)
- **Top Global Matches:** file_cluster_17: 4.65, file_cluster_2: 4.715, file_cluster_15: 7.033
- **Magnitude:** 106.38 | **LOC:** 524 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 2.705; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Guard Balance (formerly Safety Score) (59.0%), Debt Markers (formerly Tech Debt) (9.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 82`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.705
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.020619
  * `Imports (Out-Degree: 2):` ndarray.h, ulab.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/2d/scipy/integrate.py` (PYTHON) | Magnitude: 22.48 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 11), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/2d/numpy/linalg.py` (PYTHON) | Magnitude: 76.7 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 52), State Mutation (state_mutation: 40), Short Names (design_short_vars: 28)
- `snippets/numpy/lib/function_base.py` (PYTHON) | Magnitude: 22.76 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 8), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `snippets/numpy/core/numeric.py` (PYTHON) | Magnitude: 7.3 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 2), Space Indentation (indent_spaces: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `code/numpy/numerical.h` (C) | Magnitude: 106.38 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 372), Pointers & Addressing (pointers: 96), State Mutation (state_mutation: 82), Variable Declarations (core_var_decl: 70)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `code/numpy/io/io.h` (C) | Magnitude: 13.64 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 2)
- `code/numpy/transform.h` (C) | Magnitude: 15.3 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 8), Preprocessor Directives & Macros (macros: 2), Math & Scientific Calls (scientific: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `snippets/numpy/lib/type_check.py` (PYTHON) | Magnitude: 33.46 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 6), Branches & Conditionals (branch: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `code/numpy/create.c` -> Churn: **100.0%** | Cog Load: 73.4844% | Debt: 8.4228%
- `docs/manual/source/conf.py` -> Churn: **100.0%** | Cog Load: 53.9915% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `code/numpy/create.c` -> **Iyassou Shimels** (100.0% isolated ownership) | Magnitude: 1111.08

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `code/ndarray.c` -> **Severity: 0.315** (Bridge: 0.0032 * Flux: 100.0%)
- `snippets/scipy/signal/filter_design.py` -> **Severity: 0.16** (Bridge: 0.0016 * Flux: 100.0%)
- `snippets/numpy/core/fromnumeric.py` -> **Severity: 0.13** (Bridge: 0.0013 * Flux: 100.0%)
- `snippets/numpy/lib/polynomial.py` -> **Severity: 0.105** (Bridge: 0.001 * Flux: 100.0%)
- `snippets/numpy/lib/function_base.py` -> **Severity: 0.059** (Bridge: 0.0006 * Flux: 99.9932%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `snippets/numpy/__init__.py` -> **Severity: 18.712** (Embedded: 0.3448 * Error Risk: 54.2752%)
- `snippets/numpy/core/__init__.py` -> **Severity: 14.204** (Embedded: 0.2029 * Error Risk: 70.0%)
- `snippets/numpy/lib/__init__.py` -> **Severity: 13.658** (Embedded: 0.1951 * Error Risk: 70.0%)
- `code/ndarray.h` -> **Severity: 11.891** (Embedded: 0.2093 * Error Risk: 56.8019%)
- `snippets/numpy/lib/polynomial.py` -> **Severity: 10.958** (Embedded: 0.1455 * Error Risk: 75.2927%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `snippets/numpy/core/multiarray.py` -> **Severity: 7018.0** (Blast Radius: 70.18 * Doc Risk: 100.0%)
- `snippets/numpy/core/shape_base.py` -> **Severity: 2014.1** (Blast Radius: 20.141 * Doc Risk: 100.0%)
- `snippets/numpy/lib/function_base.py` -> **Severity: 1957.2** (Blast Radius: 19.572 * Doc Risk: 100.0%)
- `snippets/numpy/lib/polynomial.py` -> **Severity: 1601.4** (Blast Radius: 16.014 * Doc Risk: 100.0%)
- `snippets/numpy/lib/block.py` -> **Severity: 1474.5** (Blast Radius: 14.745 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2678 call pairs -- scoped 18.9%, unique 0.1%, ambiguous 1.3%, external 79.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 1802 | 22.7% | 0.1% | 0.6% | 76.6% |
| python | 850 | 11.1% | 0.0% | 2.8% | 86.1% |
| shell | 26 | 7.7% | 0.0% | 0.0% | 92.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 52 source files by call graph, 33 headers by include count, 110 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `code/ndarray.c` | 23 | 90 | 136 |
| `code/ulab_tools.c` | 18 | 51 | 30 |
| `snippets/numpy/core/multiarray.py` | 7 | 8 | 13 |
| `code/numpy/carray/carray.c` | 3 | 7 | 7 |
| `snippets/numpy/core/overrides.py` | 3 | 0 | 0 |

| Header | Files that include it |
|---|---|
| `code/ulab.h` | 43 |
| `code/ndarray.h` | 34 |
| `code/ulab_tools.h` | 23 |
| `code/numpy/carray/carray_tools.h` | 13 |
| `code/numpy/carray/carray.h` | 5 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| docutils | 1 | 1 | 0 |
| sphinx | 1 | 2 | 0 |
| sphinx_rtd_theme | 1 | 1 | 0 |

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
