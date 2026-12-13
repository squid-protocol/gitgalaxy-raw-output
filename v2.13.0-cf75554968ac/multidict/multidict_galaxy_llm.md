# ARCHITECTURAL_BRIEF: multidict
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
- **Scope:** 56 analyzed artifact(s), 12937 LOC.
- **Load-bearing artifact:** `multidict-6.7.1/multidict/__init__.py` -- 21 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `multidict-6.7.1/tests/test_multidict.py` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `multidict-6.7.1/multidict/_multilib/hashtable.h` at magnitude 1452.48 (structural weight, not risk).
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
| Total Artifacts | 109 |
| Analyzed Artifacts (Scanned) | 56 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 53 |
| Total LOC | 12937 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 51.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4901 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6418 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4754 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 28 | 4991 | 50.0% |
| PLAINTEXT | 15 | 0 | 26.8% |
| CPP | 9 | 6135 | 16.1% |
| MAKEFILE | 2 | 200 | 3.6% |
| BATCH | 1 | 212 | 1.8% |
| C | 1 | 1399 | 1.8% |

## 4.1 SOURCE ENCODINGS
All 56 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 27%, Encapsulated Accessors Files 14%, Large Core Modules (2) 14%, Declarative / Non-Code 12%, Large Core Modules (3) 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 41 | 73.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 15 | 26.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 53*

**Composition by Extension & Reason:**
- `.rst`: 7x Excluded (Unsupported Extension: '.rst'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.0`: 6x Excluded (Unsupported Extension: '.0')
- `.2`: 6x Excluded (Binary Format Detected)
- `.3`: 6x Excluded (Binary Format Detected)
- `.4`: 6x Excluded (Binary Format Detected)
- `.5`: 6x Excluded (Binary Format Detected)
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.1`: 5x Excluded (Binary Format Detected)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 411 LOC)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 65.3 | 19.8 | 13.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 77.4 | 48.3 | 55.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.4 | 6.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 76.4 | 16.8 | 8.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 4.9 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 78.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 312 | 18 | 22 | `multidict-6.7.1/tests/test_views_benchmarks.py` |
| cleanup | 117 | 20 | 4 | `multidict-6.7.1/tests/test_multidict.py` |
| guards | 1044 | 29 | 62 | `multidict-6.7.1/tests/test_multidict.py` |
| danger | 199 | 22 | 9 | `multidict-6.7.1/multidict/_multidict_py.py` |
| concurrency | 38 | 3 | 0 | `multidict-6.7.1/multidict/_multidict_py.py` |
| connectivity | 641 | 35 | 25 | `multidict-6.7.1/tests/test_multidict.py` |
| io | 9 | 7 | 1 | `multidict-6.7.1/tests/gen_pickles.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 10 | 4 | 0 | `multidict-6.7.1/tests/test_leaks.py` |
| time | 0 | 0 | 0 | - |
| serialization | 9 | 2 | 0 | `multidict-6.7.1/tests/test_pickle.py` |
| regex | 0 | 0 | 0 | - |
| events | 20 | 2 | 0 | `multidict-6.7.1/multidict/_multilib/hashtable.h` |
| tests | 598 | 21 | 26 | `multidict-6.7.1/tests/test_multidict.py` |
| docs | 87 | 15 | 4 | `multidict-6.7.1/multidict/_multidict_py.py` |
| debt | 140 | 15 | 6 | `multidict-6.7.1/docs/Makefile` |
| mutation | 2976 | 39 | 207 | `multidict-6.7.1/multidict/_multidict_py.py` |
| dead_code | 331 | 20 | 17 | `multidict-6.7.1/tests/test_multidict.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.1667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `multidict-6.7.1/tests/gen_pickles.py` (Hits: 2)
- `multidict-6.7.1/tests/test_pickle.py` (Hits: 2)
- `multidict-6.7.1/Makefile` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`multidict-6.7.1/multidict/__init__.py`) — 21 inbound connections
2. **_multidict_py.py** (`multidict-6.7.1/multidict/_multidict_py.py`) — 13 inbound connections
3. **state.h** (`multidict-6.7.1/multidict/_multilib/state.h`) — 6 inbound connections
4. **pythoncapi_compat.h** (`multidict-6.7.1/multidict/_multilib/pythoncapi_compat.h`) — 5 inbound connections
5. **dict.h** (`multidict-6.7.1/multidict/_multilib/dict.h`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_multidict.py** (`multidict-6.7.1/tests/test_multidict.py`) — 12 outbound dependencies
2. **test_circular_imports.py** (`multidict-6.7.1/tests/test_circular_imports.py`) — 11 outbound dependencies
3. **_multidict_py.py** (`multidict-6.7.1/multidict/_multidict_py.py`) — 10 outbound dependencies
4. **conftest.py** (`multidict-6.7.1/tests/conftest.py`) — 10 outbound dependencies
5. **_multidict.c** (`multidict-6.7.1/multidict/_multidict.c`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parse2` **(Many-Argument Workhorses)** (@ `multidict-6.7.1/multidict/_multilib/parser.h`) -> Impact: **103.3** | LOC: 106
  * *Intent:* */
- `md_update_from_seq` **(Many-Argument Workhorses)** (@ `multidict-6.7.1/multidict/_multilib/hashtable.h`) -> Impact: **74.2** | LOC: 123
- `_multidict_extend` **(Many-Argument Workhorses)** (@ `multidict-6.7.1/multidict/_multidict.c`) -> Impact: **64.7** | LOC: 69
- `multidict_view_richcompare` **(Many-Argument Workhorses)** (@ `multidict-6.7.1/multidict/_multilib/views.h`) -> Impact: **58.5** | LOC: 89
- `md_repr` **(Many-Argument Workhorses)** (@ `multidict-6.7.1/multidict/_multilib/hashtable.h`) -> Impact: **58.1** | LOC: 89
- `_multidict_extend_parse_args` **(Many-Argument Workhorses)** (@ `multidict-6.7.1/multidict/_multidict.c`) -> Impact: **54.4** | LOC: 60
- `md_update_from_ht` **(Many-Argument Workhorses)** (@ `multidict-6.7.1/multidict/_multilib/hashtable.h`) -> Impact: **47.5** | LOC: 70
- `_md_update` **(Many-Argument Workhorses)** (@ `multidict-6.7.1/multidict/_multilib/hashtable.h`) -> Impact: **41.8** | LOC: 52
- `multidict_itemsview_or2` **(Compute Cores)** (@ `multidict-6.7.1/multidict/_multilib/views.h`) -> Impact: **40.6** | LOC: 84
- `multidict_itemsview_sub1` **(Compute Cores)** (@ `multidict-6.7.1/multidict/_multilib/views.h`) -> Impact: **40.6** | LOC: 84

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `multidict-6.7.1/multidict/_multilib` | 9 | 4147.0 | 35.07% | 1.15% |
| `multidict-6.7.1/tests` | 19 | 2863.46 | 12.23% | 0.0% |
| `multidict-6.7.1/multidict` | 5 | 2313.34 | 32.92% | 30.41% |
| `multidict-6.7.1/tests/isolated` | 5 | 102.74 | 11.32% | 0.0% |
| `multidict-6.7.1/docs` | 3 | 57.28 | 1.29% | 4.65% |
| `multidict-6.7.1` | 3 | 56.62 | 13.29% | 33.12% |
| `multidict-6.7.1/requirements` | 8 | 8.0 | 0.0% | 0.0% |
| `multidict-6.7.1/multidict.egg-info` | 4 | 5.16 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `multidict-6.7.1/Makefile` -> **99.3614%** Exposure
- `multidict-6.7.1/multidict/_multidict_py.py` -> **81.6978%** Exposure
- `multidict-6.7.1/multidict/_compat.py` -> **62.2459%** Exposure
- `multidict-6.7.1/docs/Makefile` -> **13.9467%** Exposure
- `multidict-6.7.1/multidict/_multilib/htkeys.h` -> **10.3521%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `multidict-6.7.1/multidict/_multidict_py.py` -> **100.0%** Exposure
- `multidict-6.7.1/multidict/_multilib/parser.h` -> **99.9995%** Exposure
- `multidict-6.7.1/setup.py` -> **99.9994%** Exposure
- `multidict-6.7.1/multidict/_multilib/htkeys.h` -> **99.9848%** Exposure
- `multidict-6.7.1/multidict/_multilib/hashtable.h` -> **99.975%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `multidict-6.7.1/tests/test_multidict.py` -> **110** Orphaned Functions | **4** Duplicates
- `multidict-6.7.1/tests/test_multidict_benchmarks.py` -> **49** Orphaned Functions | **27** Duplicates
- `multidict-6.7.1/tests/test_mutable_multidict.py` -> **39** Orphaned Functions | **0** Duplicates
- `multidict-6.7.1/tests/test_views_benchmarks.py` -> **25** Orphaned Functions | **0** Duplicates
- `multidict-6.7.1/tests/test_version.py` -> **20** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `163` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `multidict-6.7.1/multidict/_multilib/hashtable.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.293)
- **Top Global Matches:** file_cluster_4: 6.293, file_cluster_6: 7.525, file_cluster_15: 13.462
- **Magnitude:** 1452.48 | **LOC:** 2004 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 7.94; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.0%), Connectivity (formerly Api Exposure) (53.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `md_update_from_seq` **(Many-Argument Workhorses)** (Impact: 74.2)
  * `md_repr` **(Many-Argument Workhorses)** (Impact: 58.1)
  * `md_update_from_ht` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `_md_update` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `md_pop_all` **(Many-Argument Workhorses)** (Impact: 39.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 146 instances
* *State Mutation (weighted view):* 461
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 355`, Structural Keywords (return/def/void/export) `structural_boundaries: 307`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 60`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 169`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Test Assertions `test: 35`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.94
  * `Betweenness (structural):` 0.001178 | `Closeness (structural):` 0.054545
  * `Imports (Out-Degree: 5):` dict.h, htkeys.h, istr.h, pythoncapi_compat.h, state.h, stdbool.h, stddef.h, stdint.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/multidict/_multidict_py.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.952)
- **Top Global Matches:** file_cluster_5: 6.952, file_cluster_12: 8.672, file_cluster_0: 10.215
- **Magnitude:** 1415.02 | **LOC:** 1243 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **10**; blast radius 296.886; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.4%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_args` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `__eq__` **(Defensive Guards)** (Impact: 20.1)
  * `new` **(Compute Cores)** (Impact: 16.9)
  * `popall` **(Many-Argument Workhorses)** (Impact: 15.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 210 instances
* *State Mutation (weighted view):* 680
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 306`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 127`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 260`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Public / Exported Surface `api: 65`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 296.886
  * `Betweenness (structural):` 0.00202 | `Closeness (structural):` 0.299221
  * `Imports (Out-Degree: 1):` ._abc, array, collections.abc, dataclasses, enum, functools, reprlib, sys...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/multidict/_multilib/views.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.457)
- **Top Global Matches:** file_cluster_6: 6.457, file_cluster_8: 10.721, file_cluster_4: 14.075
- **Magnitude:** 1058.06 | **LOC:** 1724 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.308; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multidict_view_richcompare` **(Many-Argument Workhorses)** (Impact: 58.5)
  * `multidict_itemsview_or2` **(Compute Cores)** (Impact: 40.6)
  * `multidict_itemsview_sub1` **(Compute Cores)** (Impact: 40.6)
  * `multidict_itemsview_or1` **(Many-Argument Workhorses)** (Impact: 38.7)
  * `multidict_itemsview_sub2` **(Compute Cores)** (Impact: 38.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 271
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 341`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 91`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.308
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 4):` dict.h, hashtable.h, state.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/multidict/_multilib/pythoncapi_compat.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.501)
- **Top Global Matches:** file_cluster_15: 6.501, file_cluster_12: 8.153, file_cluster_16: 8.444
- **Magnitude:** 1054.62 | **LOC:** 2247 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 18.314; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.3%), Guard Balance (formerly Safety Score) (59.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyConfig_Get` **(Compute Cores)** (Impact: 39.2)
  * `PyObject_Vectorcall` **(Many-Argument Workhorses)** (Impact: 36.9)
  * `PyDict_SetDefaultRef` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `PyTime_PerfCounter` **(Compute Cores)** (Impact: 21.8)
  * `PyDict_Pop` **(Many-Argument Workhorses)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 358
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 382`, Calls & Signatures With Arguments `args: 247`, Function Declarations `func_start: 114`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 130`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 85`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 48`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.314
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.093506
  * `Imports (Out-Degree: 0):` Python.h, frameobject.h, stddef.h, structmember.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/tests/test_multidict_benchmarks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.215)
- **Top Global Matches:** file_cluster_0: 8.215, file_cluster_16: 9.043, file_cluster_13: 9.738
- **Magnitude:** 787.08 | **LOC:** 703 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (72.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.0%), Connectivity (formerly Api Exposure) (5.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cimultidict_extend_istr_with_kwargs` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `test_multidict_extend_str_with_kwargs` **(Stateful Encapsulated Methods)** (Impact: 9.3)
  * `test_cimultidict_update_istr_with_kwargs` **(Stateful Encapsulated Methods)** (Impact: 8.9)
  * `test_cimultidict_extend_istr` **(Stateful Encapsulated Methods)** (Impact: 8.9)
  * `test_cimultidict_pop_istr` **(Stateful Encapsulated Methods)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 318
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 98`
* *Risk/State:* State Mutation `state_mutation: 110`, Duplicated Logic `duplicate_logic: 27`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 49`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` multidict, pytest_codspeed, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/multidict/_multidict.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.569)
- **Top Global Matches:** file_cluster_4: 7.569, file_cluster_12: 9.216, file_cluster_16: 9.961
- **Magnitude:** 780.48 | **LOC:** 1592 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.1%), Complexity Load (formerly Cognitive Load) (65.3%), Guard Balance (formerly Safety Score) (60.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_multidict_extend` **(Many-Argument Workhorses)** (Impact: 64.7)
  * `_multidict_extend_parse_args` **(Many-Argument Workhorses)** (Impact: 54.4)
  * `multidict_tp_richcompare` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `module_exec` **(Compute Cores)** (Impact: 34.5)
  * `_multidict_clone_fast` **(Stateful Encapsulated Methods)** (Impact: 23.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 62`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 71`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 17`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` Python.h, dict.h, hashtable.h, istr.h, iter.h, parser.h, pythoncapi_compat.h, state.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_multidict.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.232)
- **Top Global Matches:** file_cluster_5: 7.232, file_cluster_12: 10.062, file_cluster_0: 10.886
- **Magnitude:** 655.56 | **LOC:** 1354 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.4%), Complexity Load (formerly Cognitive Load) (13.7%), Connectivity (formerly Api Exposure) (13.6%)
- **Documentation Coverage:** 98.4496% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chained_callable` **(Generic / Templated Code)** (Impact: 6.6)
  * `chained_call` **(Generic / Templated Code)** (Impact: 6.1)
  * `test_convert_multidict_to_cimultidict_and_back` **(Defensive Guards)** (Impact: 5.5)
  * `test_instantiate__from_generator` **(Defensive Guards)** (Impact: 4.0)
  * `test_preserve_stable_ordering` **(Defensive Guards)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 558`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 173`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 110`
* *Architecture:* Public / Exported Surface `api: 137`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 201`, Documentation Blocks `doc: 13`, Test Assertions `test: 214`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, collections, collections.abc, gc, multidict, operator, platform, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_mutable_multidict.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.13)
- **Top Global Matches:** file_cluster_5: 8.13, file_cluster_12: 9.001, file_cluster_0: 9.505
- **Magnitude:** 447.56 | **LOC:** 918 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.5%), Complexity Load (formerly Cognitive Load) (26.4%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 98.5075% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_keys_type` **(Defensive Guards)** (Impact: 9.2)
  * `test_multidict_shrink_regression` **(Defensive Guards)** (Impact: 8.1)
    * *Intent:* """ Regression test for _md_shrink pointer increment bug in 6.6.0. The bug was introduced in PR #120...
  * `test_large_multidict_resizing` **(Type Conversions)** (Impact: 5.8)
  * `test_sizeof` **(Defensive Guards)** (Impact: 5.8)
  * `test_huge_md` **(Type Conversions)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 185
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 358`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 157`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 169`, Documentation Blocks `doc: 1`, Test Assertions `test: 84`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` multidict, pytest, string, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_views_benchmarks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.048)
- **Top Global Matches:** file_cluster_0: 9.048, file_cluster_16: 9.989, file_cluster_13: 10.387
- **Magnitude:** 215.4 | **LOC:** 280 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.9%), Complexity Load (formerly Cognitive Load) (11.9%), Connectivity (formerly Api Exposure) (5.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_keys_view_equals` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `test_keys_view_not_equals` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `test_keys_view_more` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `test_keys_view_more_or_equal` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `test_keys_view_less` **(Stateful Encapsulated Methods)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 1`, Test Assertions `test: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` multidict, pytest_codspeed, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/multidict/_multilib/htkeys.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.267)
- **Top Global Matches:** file_cluster_15: 6.267, file_cluster_16: 8.183, file_cluster_17: 8.551
- **Magnitude:** 200.76 | **LOC:** 415 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 9.29; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.0%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `htkeys_build_indices` **(Many-Argument Workhorses)** (Impact: 16.9)
    * *Intent:* */
  * `htkeys_set_index` **(Defensive Guards)** (Impact: 15.2)
    * *Intent:* /* write to indices. */
  * `htkeys_new` **(Type Conversions)** (Impact: 13.4)
  * `htkeys_get_index` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* /* lookup indices. returns DKIX_EMPTY, DKIX_DUMMY, or ix >=0 */
  * `_ht_bit_length` **(Compute Cores)** (Impact: 10.1)
    * *Intent:* // Return the index of the most significant 1 bit in 'x'. This is the smallest // integer k such tha...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 36`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.29
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064935
  * `Imports (Out-Degree: 1):` Python.h, pythoncapi_compat.h, stdbool.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/multidict/_multilib/parser.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.868)
- **Top Global Matches:** file_cluster_8: 6.868, file_cluster_6: 17.19, file_cluster_3: 20.21
- **Magnitude:** 162.26 | **LOC:** 149 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 5.308; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.4%), Complexity Load (formerly Cognitive Load) (63.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse2` **(Many-Argument Workhorses)** (Impact: 103.3)
    * *Intent:* */
  * `raise_unexpected_kwarg` **(Parameter Forwarders)** (Impact: 2.2)
  * `raise_missing_posarg` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.308
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/tests/test_version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.646)
- **Top Global Matches:** file_cluster_0: 6.646, file_cluster_15: 9.369, file_cluster_12: 9.805
- **Magnitude:** 162.1 | **LOC:** 319 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.6%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_popone_key_error` **(Defensive Guards)** (Impact: 2.8)
  * `test_pop_key_error` **(Defensive Guards)** (Impact: 2.8)
  * `test_popall_key_error` **(Defensive Guards)** (Impact: 2.8)
  * `test_delitem` **(Defensive Guards)** (Impact: 2.7)
  * `test_delitem_not_found` **(Defensive Guards)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 84`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Test Assertions `test: 27`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` collections.abc, multidict, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_update.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.805)
- **Top Global Matches:** file_cluster_0: 7.805, file_cluster_15: 9.212, file_cluster_13: 9.666
- **Magnitude:** 112.3 | **LOC:** 151 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.8%), Connectivity (formerly Api Exposure) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_compact_after_deletion` **(Type Conversions)** (Impact: 7.7)
    * *Intent:* # multidict is resized when it is filled up to 2/3 of the index table size NUM = 16 * 2 // 3 obj = a...
  * `test_update_istr_ci_md` **(Generic / Templated Code)** (Impact: 2.3)
  * `test_update_md` **(Type Conversions)** (Impact: 1.9)
  * `test_update_ci_md` **(Type Conversions)** (Impact: 1.9)
  * `test_update_replace` **(Type Conversions)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` collections, multidict, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_mypy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.808)
- **Top Global Matches:** file_cluster_11: 6.808, file_cluster_15: 7.642, file_cluster_2: 8.239
- **Magnitude:** 106.06 | **LOC:** 281 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.7%), Guard Balance (formerly Safety Score) (27.5%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iter` **(I/O & Config Routines)** (Impact: 5.8)
  * `test_getitem` **(Defensive Guards)** (Impact: 1.9)
  * `test_get` **(Defensive Guards)** (Impact: 1.9)
  * `test_get_default` **(Defensive Guards)** (Impact: 1.9)
  * `test_getone` **(Defensive Guards)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` multidict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.906)
- **Top Global Matches:** file_cluster_5: 6.906, file_cluster_7: 9.157, file_cluster_12: 10.354
- **Magnitude:** 86.4 | **LOC:** 216 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 6.911; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (74.4%), Connectivity (formerly Api Exposure) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (8.2%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_collection_modifyitems` **(Generic / Templated Code)** (Impact: 9.1)
  * `pytest_generate_tests` **(Type Conversions)** (Impact: 3.1)
  * `tag` **(Annotated & Test Methods)** (Impact: 3.0)
    * *Intent:* """Return a text representation of the pure-python attribute."""
  * `imported_module` **(Annotated & Test Methods)** (Impact: 3.0)
    * *Intent:* """Return a loaded importable containing a multidict variant."""
  * `pytest_addoption` **(Parameter Forwarders)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 20`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.911
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 1):` __future__, argparse, dataclasses, functools, importlib, multidict, pickle, pytest...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/multidict/_multilib/iter.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.888)
- **Top Global Matches:** file_cluster_15: 4.888, file_cluster_17: 7.108, file_cluster_16: 7.321
- **Magnitude:** 75.66 | **LOC:** 267 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.308; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.4%), Guard Balance (formerly Safety Score) (55.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (32.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multidict_iter_init` **(Compute Cores)** (Impact: 8.1)
  * `multidict_items_iter_iternext` **(Compute Cores)** (Impact: 7.0)
  * `multidict_values_iter_iternext` **(Compute Cores)** (Impact: 5.0)
  * `multidict_keys_iter_iternext` **(Compute Cores)** (Impact: 5.0)
  * `multidict_items_iter_new` **(Parameter Forwarders)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.308
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 3):` dict.h, hashtable.h, state.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/multidict/_abc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.892)
- **Top Global Matches:** file_cluster_0: 6.892, file_cluster_13: 10.176, file_cluster_5: 11.893
- **Magnitude:** 70.78 | **LOC:** 74 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 283.491; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (76.4%), Guard Balance (formerly Safety Score) (58.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 61.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getall` **(Generic / Templated Code)** (Impact: 2.0)
  * `getall` **(Generic / Templated Code)** (Impact: 2.0)
    * *Intent:* """Return all values for key."""
  * `getone` **(Generic / Templated Code)** (Impact: 2.0)
  * `getone` **(Generic / Templated Code)** (Impact: 2.0)
    * *Intent:* """Return first value for key."""
  * `add` **(Annotated & Test Methods)** (Impact: 2.0)
    * *Intent:* """Add value to list."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 283.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.227668
  * `Imports (Out-Degree: 1):` ._multidict_py, abc, collections.abc, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/multidict/_multilib/istr.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.104)
- **Top Global Matches:** file_cluster_15: 6.104, file_cluster_12: 7.414, file_cluster_16: 7.67
- **Magnitude:** 64.56 | **LOC:** 156 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 6.658; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Guard Balance (formerly Safety Score) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (26.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `istr_new` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `IStr_New` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `istr_init` **(Compute Cores)** (Impact: 5.9)
  * `istr_reduce` **(Compute Cores)** (Impact: 5.3)
  * `istr_dealloc` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.048485
  * `Imports (Out-Degree: 1):` state.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/multidict/_multilib/state.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.424)
- **Top Global Matches:** file_cluster_15: 5.424, file_cluster_16: 7.429, file_cluster_17: 7.657
- **Magnitude:** 62.94 | **LOC:** 138 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 17.58; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.5%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (45.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyType_GetModuleByDef` **(Defensive Guards)** (Impact: 21.5)
  * `get_mod_state_by_def_checked` **(Compute Cores)** (Impact: 6.0)
  * `get_mod_state` **(Defensive Guards)** (Impact: 1.8)
  * `get_mod_state_by_cls` **(Defensive Guards)** (Impact: 1.8)
  * `get_mod_state_by_def` **(Defensive Guards)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.58
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.109091
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `multidict-6.7.1/tests/isolated/multidict_pop.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.391)
- **Top Global Matches:** file_cluster_11: 6.391, file_cluster_16: 6.438, file_cluster_15: 7.402
- **Magnitude:** 61.46 | **LOC:** 95 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.1%), Connectivity (formerly Api Exposure) (2.0%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_pop` **(Encapsulated Accessors)** (Impact: 4.3)
  * `_test_popall` **(Encapsulated Accessors)** (Impact: 4.3)
  * `_test_popone` **(Encapsulated Accessors)** (Impact: 4.3)
  * `_test_del` **(Encapsulated Accessors)** (Impact: 4.3)
  * `_test_pop_with_default` **(Encapsulated Accessors)** (Impact: 2.4)
    * *Intent:* # SEE: https://github.com/aio-libs/multidict/issues/1273 # XXX: mypy wants an annotation so the only...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 13`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` gc, multidict, os, psutil
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.778)
- **Top Global Matches:** file_cluster_15: 6.778, file_cluster_11: 7.77, file_cluster_2: 7.966
- **Magnitude:** 50.06 | **LOC:** 111 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (29.0%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_generic_alias` **(Defensive Guards)** (Impact: 2.1)
  * `test_create_ci_multidict_proxy_from_multidict` **(Parameter Forwarders)** (Impact: 2.0)
  * `test_create_cimultidict_proxy_from_nonmultidict` **(Parameter Forwarders)** (Impact: 1.9)
  * `test_create_multidict_proxy_from_multidict_proxy_from_mdict` **(Defensive Guards)** (Impact: 1.8)
  * `test_create_cimultidict_proxy_from_cimultidict_proxy_from_ci` **(Defensive Guards)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pytest, types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_istr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.13)
- **Top Global Matches:** file_cluster_0: 7.13, file_cluster_13: 10.669, file_cluster_16: 11.215
- **Magnitude:** 42.24 | **LOC:** 77 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.85; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.7%), Complexity Load (formerly Cognitive Load) (24.7%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_leak` **(Defensive Guards)** (Impact: 5.7)
  * `create_istrs` **(Encapsulated Accessors)** (Impact: 1.9)
    * *Intent:* """Make a callable populating memory with a few ``istr`` objects."""
  * `test_ctor_istr` **(Defensive Guards)** (Impact: 1.7)
  * `test_str` **(Type Conversions)** (Impact: 1.7)
  * `test_ctor` **(Generic / Templated Code)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` gc, pytest, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_pickle.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.301)
- **Top Global Matches:** file_cluster_0: 7.301, file_cluster_15: 9.771, file_cluster_13: 9.821
- **Magnitude:** 41.7 | **LOC:** 85 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (21.1%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_load_from_file` **(Defensive Guards)** (Impact: 3.0)
  * `test_load_istr_from_file` **(Defensive Guards)** (Impact: 3.0)
  * `test_pickle` **(Defensive Guards)** (Impact: 2.1)
  * `test_pickle_proxy` **(Generic / Templated Code)** (Impact: 2.1)
  * `test_pickle_istr` **(Defensive Guards)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` conftest, multidict, pathlib, pickle, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.871)
- **Top Global Matches:** file_cluster_2: 5.871, file_cluster_17: 7.577, file_cluster_15: 7.687
- **Magnitude:** 35.74 | **LOC:** 183 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (13.9%), Connectivity (formerly Api Exposure) (4.2%), Complexity Load (formerly Cognitive Load) (3.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `latex` **(I/O & Config Routines)** (Impact: 1.3)
  * `texinfo` **(I/O & Config Routines)** (Impact: 1.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Function Declarations `func_start: 25`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `multidict-6.7.1/tests/test_circular_imports.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.183)
- **Top Global Matches:** file_cluster_13: 7.183, file_cluster_0: 8.101, file_cluster_16: 8.336
- **Magnitude:** 34.54 | **LOC:** 114 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 4.85; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 12.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_discover_path_importables` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `_find_all_importables` **(Stateful Encapsulated Methods)** (Impact: 3.4)
    * *Intent:* """Find all importables in the project. Return them in order. """
  * `import_path` **(Annotated & Test Methods)** (Impact: 3.2)
    * *Intent:* """Return an importable from the multidict package."""
  * `test_no_warnings` **(I/O & Config Routines)** (Impact: 2.3)
    * *Intent:* """Verify that importing modules and packages doesn't explode. This is seeking for any import errors...
  * `test_c_extension_preferred_by_default` **(Annotated & Test Methods)** (Impact: 2.3)
    * *Intent:* """Verify that the C-extension is exposed by default."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 6`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.85
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, itertools, multidict, os, pathlib, pkgutil, pytest, subprocess...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `multidict-6.7.1/tests/isolated/multidict_pop.py` (PYTHON) | Magnitude: 61.46 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 16), State Mutation (state_mutation: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `multidict-6.7.1/tests/test_incorrect_args.py` (PYTHON) | Magnitude: 33.24 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Test Assertions (test: 18), Calls & Signatures With Arguments (args: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `multidict-6.7.1/multidict/__init__.py` -> **Severity: 1.317** (Bridge: 0.0158 * Flux: 83.2018%)
- `multidict-6.7.1/multidict/_multidict_py.py` -> **Severity: 0.202** (Bridge: 0.002 * Flux: 100.0%)
- `multidict-6.7.1/multidict/_multilib/hashtable.h` -> **Severity: 0.118** (Bridge: 0.0012 * Flux: 99.975%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `multidict-6.7.1/multidict/_multidict_py.py` -> **Severity: 23.169** (Embedded: 0.2992 * Error Risk: 77.4327%)
- `multidict-6.7.1/multidict/__init__.py` -> **Severity: 20.398** (Embedded: 0.3818 * Error Risk: 53.4232%)
- `multidict-6.7.1/multidict/_abc.py` -> **Severity: 13.253** (Embedded: 0.2277 * Error Risk: 58.2107%)
- `multidict-6.7.1/multidict/_compat.py` -> **Severity: 11.029** (Embedded: 0.1956 * Error Risk: 56.3934%)
- `multidict-6.7.1/multidict/_multilib/state.h` -> **Severity: 5.773** (Embedded: 0.1091 * Error Risk: 52.9164%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `multidict-6.7.1/multidict/_multidict_py.py` -> **Severity: 24290.678** (Blast Radius: 296.886 * Doc Risk: 81.8182%)
- `multidict-6.7.1/multidict/_abc.py` -> **Severity: 17324.447** (Blast Radius: 283.491 * Doc Risk: 61.1111%)
- `multidict-6.7.1/multidict/_multilib/pythoncapi_compat.h` -> **Severity: 1831.4** (Blast Radius: 18.314 * Doc Risk: 100.0%)
- `multidict-6.7.1/multidict/_multilib/state.h` -> **Severity: 1758.0** (Blast Radius: 17.58 * Doc Risk: 100.0%)
- `multidict-6.7.1/multidict/_multilib/htkeys.h` -> **Severity: 929.0** (Blast Radius: 9.29 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3138 call pairs -- scoped 28.9%, unique 0.0%, ambiguous 20.0%, external 51.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1692 | 23.9% | 0.0% | 37.1% | 39.0% |
| cpp | 1183 | 32.6% | 0.0% | 0.1% | 67.3% |
| c | 263 | 44.1% | 0.0% | 0.0% | 55.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 28 source files by call graph, 9 headers by include count, 19 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `multidict-6.7.1/multidict/_multidict_py.py` | 19 | 179 | 122 |

| Header | Files that include it |
|---|---|
| `multidict-6.7.1/multidict/_multilib/state.h` | 6 |
| `multidict-6.7.1/multidict/_multilib/dict.h` | 4 |
| `multidict-6.7.1/multidict/_multilib/pythoncapi_compat.h` | 4 |
| `multidict-6.7.1/multidict/_multilib/hashtable.h` | 3 |
| `multidict-6.7.1/multidict/_multilib/htkeys.h` | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| objgraph | 4 | 4 | 0 |
| pytest_codspeed | 2 | 2 | 0 |
| psutil | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |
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
