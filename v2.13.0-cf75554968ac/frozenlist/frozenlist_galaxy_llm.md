# ARCHITECTURAL_BRIEF: frozenlist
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
- **Scope:** 29 analyzed artifact(s), 1347 LOC.
- **Load-bearing artifact:** `frozenlist-1.8.0/packaging/pep517_backend/_compat.py` -- 2 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `frozenlist-1.8.0/packaging/pep517_backend/_backend.py` -- pulls in 18 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `frozenlist-1.8.0/tests/test_frozenlist.py` at magnitude 248.22 (structural weight, not risk).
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
| Total Artifacts | 45 |
| Analyzed Artifacts (Scanned) | 29 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 16 |
| Total LOC | 1347 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 64.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.415 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.527 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5556 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 13 | 950 | 44.8% |
| PLAINTEXT | 12 | 0 | 41.4% |
| YAML | 1 | 38 | 3.4% |
| MAKEFILE | 1 | 147 | 3.4% |
| BATCH | 1 | 212 | 3.4% |
| MARKDOWN | 1 | 0 | 3.4% |

## 4.1 SOURCE ENCODINGS
All 29 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 59%, Generic / Templated Code Files 10%, Parameter Forwarders Files 10%, Declarative / Non-Code 7%, Compute Cores Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 16 | 55.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 13 | 44.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 16*

**Composition by Extension & Reason:**
- `.rst`: 6x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 3x Unsupported Format (.undeterminable), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 401 LOC)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 86.3 | 19.4 | 4.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 72.6 | 40.9 | 54.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 13.9 | 0.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.8 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 72.9 | 21.8 | 11.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.5 | 15.5 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 40.3 | 14.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 24 | 5 | 1 | `frozenlist-1.8.0/frozenlist/_frozenlist.pyx` |
| cleanup | 40 | 9 | 1 | `frozenlist-1.8.0/tests/test_frozenlist.py` |
| guards | 125 | 9 | 4 | `frozenlist-1.8.0/tests/test_frozenlist.py` |
| danger | 40 | 10 | 3 | `frozenlist-1.8.0/packaging/pep517_backend/_backend.py` |
| concurrency | 24 | 5 | 3 | `frozenlist-1.8.0/packaging/pep517_backend/_backend.py` |
| connectivity | 132 | 10 | 16 | `frozenlist-1.8.0/tests/test_frozenlist.py` |
| io | 2 | 2 | 0 | `frozenlist-1.8.0/docs/Makefile` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `frozenlist-1.8.0/docs/Makefile` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 1 | 1 | 0 | `frozenlist-1.8.0/packaging/pep517_backend/_transformers.py` |
| events | 0 | 0 | 0 | - |
| tests | 68 | 2 | 0 | `frozenlist-1.8.0/tests/test_frozenlist.py` |
| docs | 30 | 8 | 3 | `frozenlist-1.8.0/packaging/pep517_backend/_backend.py` |
| debt | 62 | 2 | 0 | `frozenlist-1.8.0/docs/Makefile` |
| mutation | 428 | 12 | 24 | `frozenlist-1.8.0/tests/test_frozenlist.py` |
| dead_code | 53 | 2 | 0 | `frozenlist-1.8.0/tests/test_frozenlist.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `frozenlist-1.8.0/docs/Makefile` (Hits: 1)
- `frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py` (Hits: 1)
- `frozenlist-1.8.0/.github/actions/cache-keys/action.yml` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_compat.py** (`frozenlist-1.8.0/packaging/pep517_backend/_compat.py`) — 2 inbound connections
2. **_cython_configuration.py** (`frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py`) — 2 inbound connections
3. **_transformers.py** (`frozenlist-1.8.0/packaging/pep517_backend/_transformers.py`) — 2 inbound connections
4. **__init__.py** (`frozenlist-1.8.0/frozenlist/__init__.py`) — 1 inbound connections
5. **_frozenlist.pyx** (`frozenlist-1.8.0/frozenlist/_frozenlist.pyx`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_backend.py** (`frozenlist-1.8.0/packaging/pep517_backend/_backend.py`) — 18 outbound dependencies
2. **_cython_configuration.py** (`frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py`) — 9 outbound dependencies
3. **_compat.py** (`frozenlist-1.8.0/packaging/pep517_backend/_compat.py`) — 7 outbound dependencies
4. **cli.py** (`frozenlist-1.8.0/packaging/pep517_backend/cli.py`) — 7 outbound dependencies
5. **__init__.py** (`frozenlist-1.8.0/frozenlist/__init__.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__richcmp__` **(Type Conversions)** (@ `frozenlist-1.8.0/frozenlist/_frozenlist.pyx`) -> Impact: **14.7** | LOC: 13
- `maybe_prebuild_c_extensions` **(Many-Argument Workhorses)** (@ `frozenlist-1.8.0/packaging/pep517_backend/_backend.py`) -> Impact: **13.1** | LOC: 62
- `_exclude_dir_path` **(Stateful Encapsulated Methods)** (@ `frozenlist-1.8.0/packaging/pep517_backend/_backend.py`) -> Impact: **9.1** | LOC: 21
- `get_requires_for_build_wheel` **(Compute Cores)** (@ `frozenlist-1.8.0/packaging/pep517_backend/_backend.py`) -> Impact: **8.4** | LOC: 27
- `__deepcopy__` **(Compute Cores)** (@ `frozenlist-1.8.0/frozenlist/_frozenlist.pyx`) -> Impact: **7.9** | LOC: 20
- `_get_setting_value` **(Stateful Encapsulated Methods)** (@ `frozenlist-1.8.0/packaging/pep517_backend/_backend.py`) -> Impact: **7.7** | LOC: 19
- `patched_env` **(Generic / Templated Code)** (@ `frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py`) -> Impact: **6.3** | LOC: 22
  * *Intent:* """Temporary set given env vars. :param env: tmp env vars to set :type env: dict :yields: None """
- `_emit_opt_pairs` **(Stateful Encapsulated Methods)** (@ `frozenlist-1.8.0/packaging/pep517_backend/_transformers.py`) -> Impact: **6.1** | LOC: 9
- `test_iface` **(Defensive Guards)** (@ `frozenlist-1.8.0/tests/test_frozenlist.py`) -> Impact: **5.9** | LOC: 5
- `run_main_program` **(Compute Cores)** (@ `frozenlist-1.8.0/packaging/pep517_backend/cli.py`) -> Impact: **5.7** | LOC: 29
  * *Intent:* """Invoke ``translate-cython`` or fail."""

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `frozenlist-1.8.0/packaging/pep517_backend` | 8 | 291.92 | 13.19% | 0.0% |
| `frozenlist-1.8.0/frozenlist` | 3 | 270.18 | 53.66% | 0.0% |
| `frozenlist-1.8.0/tests` | 2 | 258.74 | 18.69% | 0.0% |
| `frozenlist-1.8.0/docs` | 3 | 61.62 | 1.29% | 4.65% |
| `frozenlist-1.8.0/.github/actions/cache-keys` | 1 | 45.76 | 2.76% | 0.0% |
| `frozenlist-1.8.0/requirements` | 6 | 6.0 | 0.0% | 0.0% |
| `frozenlist-1.8.0/frozenlist.egg-info` | 3 | 3.0 | 0.0% | 0.0% |
| `frozenlist-1.8.0` | 2 | 2.0 | 0.0% | 0.0% |
| `frozenlist-1.8.0/packaging` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `frozenlist-1.8.0/docs/Makefile` -> **13.9467%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `frozenlist-1.8.0/frozenlist/__init__.py` -> **100.0%** Exposure
- `frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py` -> **100.0%** Exposure
- `frozenlist-1.8.0/packaging/pep517_backend/_transformers.py` -> **100.0%** Exposure
- `frozenlist-1.8.0/frozenlist/_frozenlist.pyx` -> **99.9893%** Exposure
- `frozenlist-1.8.0/packaging/pep517_backend/_backend.py` -> **99.683%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `frozenlist-1.8.0/tests/test_frozenlist.py` -> **52** Orphaned Functions | **0** Duplicates
- `frozenlist-1.8.0/docs/Makefile` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `53` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `frozenlist-1.8.0/tests/test_frozenlist.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.974)
- **Top Global Matches:** file_cluster_12: 7.974, file_cluster_15: 8.629, file_cluster_11: 9.631
- **Magnitude:** 248.22 | **LOC:** 382 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 26.79; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.4%), Guard Balance (formerly Safety Score) (26.8%), Connectivity (formerly Api Exposure) (13.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iface` **(Defensive Guards)** (Impact: 5.9)
  * `test_deepcopy_nested_circular` **(Defensive Guards)** (Impact: 2.9)
    * *Intent:* # Create a complex nested structure with circular references inner1 = self.FrozenList([1, 2]) inner2...
  * `test_deepcopy_circular` **(Defensive Guards)** (Impact: 2.4)
  * `test_deepcopy_circular_frozen` **(Defensive Guards)** (Impact: 2.3)
  * `test_deepcopy_multiple_references` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* # Test that multiple references to the same object are preserved shared = self.FrozenList([1, 2]) or...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 94`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 52`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Test Assertions `test: 67`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` collections.abc, copy, frozenlist, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/packaging/pep517_backend/_backend.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.892)
- **Top Global Matches:** file_cluster_5: 6.892, file_cluster_12: 7.329, file_cluster_7: 8.305
- **Magnitude:** 129.6 | **LOC:** 391 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 49.562; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 73.913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe_prebuild_c_extensions` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `_exclude_dir_path` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `get_requires_for_build_wheel` **(Compute Cores)** (Impact: 8.4)
  * `_get_setting_value` **(Stateful Encapsulated Methods)** (Impact: 7.7)
  * `build_wheel` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 49.562
  * `Betweenness (structural):` 0.003968 | `Closeness (structural):` 0.035714
  * `Imports (Out-Degree: 3):` ._compat, ._cython_configuration, ._transformers, Cython.Build.Cythonize, __future__, contextlib, distutils.command.install, distutils.core...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `frozenlist-1.8.0/frozenlist/_frozenlist.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.582)
- **Top Global Matches:** file_cluster_15: 6.582, file_cluster_12: 6.681, file_cluster_16: 8.27
- **Magnitude:** 128.28 | **LOC:** 149 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 38.176; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (74.7%), Connectivity (formerly Api Exposure) (70.2%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__richcmp__` **(Type Conversions)** (Impact: 14.7)
  * `__deepcopy__` **(Compute Cores)** (Impact: 7.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 5.5)
  * `__hash__` **(Type Conversions)** (Impact: 4.5)
  * `_check_frozen` **(State Mutators)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.176
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035714
  * `Imports (Out-Degree: 0):` collections.abc, copy, types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `frozenlist-1.8.0/frozenlist/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.385)
- **Top Global Matches:** file_cluster_7: 7.385, file_cluster_12: 7.99, file_cluster_5: 9.093
- **Magnitude:** 85.74 | **LOC:** 87 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 38.176; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.3%), Guard Balance (formerly Safety Score) (72.6%), Connectivity (formerly Api Exposure) (60.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Encapsulated Accessors)** (Impact: 5.5)
  * `__hash__` **(Type Conversions)** (Impact: 4.5)
  * `__setitem__` **(Parameter Forwarders)** (Impact: 4.2)
  * `insert` **(Parameter Forwarders)** (Impact: 4.2)
  * `__delitem__` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.176
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035714
  * `Imports (Out-Degree: 0):` ._frozenlist, collections.abc, functools, os, types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `frozenlist-1.8.0/frozenlist/__init__.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.575)
- **Top Global Matches:** file_cluster_0: 6.575, file_cluster_13: 8.946, file_cluster_15: 10.274
- **Magnitude:** 56.16 | **LOC:** 48 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 26.79; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.9%), Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__setitem__` **(Annotated & Test Methods)** (Impact: 2.0)
  * `__setitem__` **(Generic / Templated Code)** (Impact: 2.0)
  * `insert` **(Parameter Forwarders)** (Impact: 2.0)
  * `__init__` **(Generic / Templated Code)** (Impact: 1.8)
  * `__getitem__` **(Annotated & Test Methods)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/packaging/pep517_backend/_transformers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.976)
- **Top Global Matches:** file_cluster_0: 5.976, file_cluster_2: 9.063, file_cluster_16: 9.069
- **Magnitude:** 53.86 | **LOC:** 109 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 76.089; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.4%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_emit_opt_pairs` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `sanitize_rst_roles` **(I/O & Config Routines)** (Impact: 5.3)
    * *Intent:* """Replace RST roles with inline highlighting."""
  * `get_enabled_cli_flags_from_config` **(Generic / Templated Code)** (Impact: 4.4)
    * *Intent:* """Make a list of enabled boolean flags from config."""
  * `get_cli_kwargs_from_config` **(Generic / Templated Code)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 76.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.099206
  * `Imports (Out-Degree: 0):` itertools, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.294)
- **Top Global Matches:** file_cluster_5: 7.294, file_cluster_0: 8.613, file_cluster_12: 9.464
- **Magnitude:** 46.92 | **LOC:** 127 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 82.96; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (32.4%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `patched_env` **(Generic / Templated Code)** (Impact: 6.3)
    * *Intent:* """Temporary set given env vars. :param env: tmp env vars to set :type env: dict :yields: None """
  * `_configure_cython_line_tracing` **(Stateful Encapsulated Methods)** (Impact: 3.9)
    * *Intent:* """Configure Cython line tracing directives if requested."""
  * `get_local_cython_config` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* """Grab optional build dependencies from pyproject.toml config. :returns: config section from ``pypr...
  * `make_cythonize_cli_args_from_config` **(Generic / Templated Code)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 82.96
  * `Betweenness (structural):` 0.005291 | `Closeness (structural):` 0.095238
  * `Imports (Out-Degree: 2):` ._compat, ._transformers, __future__, contextlib, expandvars, os, pathlib, sys...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `frozenlist-1.8.0/.github/actions/cache-keys/action.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.821)
- **Top Global Matches:** file_cluster_2: 1.821, file_cluster_17: 4.694, file_cluster_13: 5.588
- **Magnitude:** 45.76 | **LOC:** 47 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (2.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/docs/Makefile` (MAKEFILE | Tier 2)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/docs/make.bat` (BATCH | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.098)
- **Top Global Matches:** file_cluster_2: 2.098, file_cluster_17: 4.951, file_cluster_13: 6.27
- **Magnitude:** 19.24 | **LOC:** 243 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/packaging/pep517_backend/cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.114)
- **Top Global Matches:** file_cluster_12: 7.114, file_cluster_5: 8.485, file_cluster_7: 8.675
- **Magnitude:** 17.48 | **LOC:** 55 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 49.562; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (19.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_main_program` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* """Invoke ``translate-cython`` or fail."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 49.562
  * `Betweenness (structural):` 0.003968 | `Closeness (structural):` 0.035714
  * `Imports (Out-Degree: 1):` ._cython_configuration, Cython.Compiler.Main, __future__, itertools, pathlib, sys, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `frozenlist-1.8.0/packaging/pep517_backend/hooks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 4.677)
- **Top Global Matches:** file_cluster_14: 4.677, file_cluster_7: 7.695, file_cluster_5: 11.833
- **Magnitude:** 15.28 | **LOC:** 22 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 26.79; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ._backend, contextlib, setuptools.build_meta
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/packaging/pep517_backend/__main__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.795)
- **Top Global Matches:** file_cluster_2: 6.795, file_cluster_17: 7.427, file_cluster_13: 7.895
- **Magnitude:** 12.08 | **LOC:** 7 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 26.79; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .cli, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/packaging/pep517_backend/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/docs/spelling_wordlist.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 6.64 | **LOC:** 332 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/packaging/pep517_backend/_compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.457)
- **Top Global Matches:** file_cluster_5: 7.457, file_cluster_7: 7.954, file_cluster_14: 9.988
- **Magnitude:** 6.18 | **LOC:** 27 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 76.089; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.1%), Mutation Surface (formerly State Flux) (31.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chdir_cm` **(Generic / Templated Code)** (Impact: 1.8)
    * *Intent:* """Temporarily change the current directory, recovering on exit."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 76.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.099206
  * `Imports (Out-Degree: 0):` contextlib, os, pathlib, sys, tomli, tomllib, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `frozenlist-1.8.0/CONTRIBUTORS.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 24 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/frozenlist.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 44 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/frozenlist.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/frozenlist.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/requirements/cython.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/requirements/dev.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 5 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frozenlist-1.8.0/requirements/doc.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.79
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `frozenlist-1.8.0/frozenlist/_frozenlist.pyx` (PYTHON) | Magnitude: 128.28 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Calls & Signatures With Arguments (args: 26), Function Declarations (func_start: 26)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py` -> **Severity: 0.529** (Bridge: 0.0053 * Flux: 100.0%)
- `frozenlist-1.8.0/packaging/pep517_backend/_backend.py` -> **Severity: 0.396** (Bridge: 0.004 * Flux: 99.683%)
- `frozenlist-1.8.0/packaging/pep517_backend/cli.py` -> **Severity: 0.395** (Bridge: 0.004 * Flux: 99.6316%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `frozenlist-1.8.0/packaging/pep517_backend/_transformers.py` -> **Severity: 6.548** (Embedded: 0.0992 * Error Risk: 66.0077%)
- `frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py` -> **Severity: 6.297** (Embedded: 0.0952 * Error Risk: 66.1183%)
- `frozenlist-1.8.0/packaging/pep517_backend/_compat.py` -> **Severity: 5.356** (Embedded: 0.0992 * Error Risk: 53.9915%)
- `frozenlist-1.8.0/frozenlist/__init__.py` -> **Severity: 2.594** (Embedded: 0.0357 * Error Risk: 72.6236%)
- `frozenlist-1.8.0/packaging/pep517_backend/cli.py` -> **Severity: 2.301** (Embedded: 0.0357 * Error Risk: 64.4348%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `frozenlist-1.8.0/frozenlist/__init__.py` -> **Severity: 3817.6** (Blast Radius: 38.176 * Doc Risk: 100.0%)
- `frozenlist-1.8.0/frozenlist/_frozenlist.pyx` -> **Severity: 3817.6** (Blast Radius: 38.176 * Doc Risk: 100.0%)
- `frozenlist-1.8.0/packaging/pep517_backend/_backend.py` -> **Severity: 3663.276** (Blast Radius: 49.562 * Doc Risk: 73.913%)
- `frozenlist-1.8.0/packaging/pep517_backend/_transformers.py` -> **Severity: 3260.954** (Blast Radius: 76.089 * Doc Risk: 42.8571%)
- `frozenlist-1.8.0/docs/Makefile` -> **Severity: 2679.0** (Blast Radius: 26.79 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 265 call pairs -- scoped 27.5%, unique 0.0%, ambiguous 1.9%, external 70.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 265 | 27.5% | 0.0% | 1.9% | 70.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 10 source files by call graph, 0 headers by include count, 19 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `frozenlist-1.8.0/frozenlist/_frozenlist.pyx` | 2 | 23 | 23 |
| `frozenlist-1.8.0/packaging/pep517_backend/_cython_configuration.py` | 2 | 2 | 4 |
| `frozenlist-1.8.0/packaging/pep517_backend/_transformers.py` | 2 | 2 | 2 |
| `frozenlist-1.8.0/packaging/pep517_backend/_compat.py` | 1 | 1 | 1 |
| `frozenlist-1.8.0/packaging/pep517_backend/cli.py` | 1 | 0 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| setuptools | 2 | 2 | 0 |
| expandvars | 1 | 1 | 0 |
| pytest | 1 | 1 | 0 |
| tomli | 1 | 1 | 0 |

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
