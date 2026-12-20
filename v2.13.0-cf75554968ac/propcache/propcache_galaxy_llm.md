# ARCHITECTURAL_BRIEF: propcache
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
- **Scope:** 37 analyzed artifact(s), 1477 LOC.
- **Load-bearing artifact:** `propcache-0.4.1/src/propcache/api.py` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `propcache-0.4.1/packaging/pep517_backend/_backend.py` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `propcache-0.4.1/packaging/pep517_backend/_backend.py` at magnitude 129.62 (structural weight, not risk).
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
| Total Artifacts | 58 |
| Analyzed Artifacts (Scanned) | 37 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 21 |
| Total LOC | 1477 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 63.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4931 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2312 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 19 | 1040 | 51.4% |
| PLAINTEXT | 15 | 0 | 40.5% |
| MAKEFILE | 1 | 194 | 2.7% |
| BATCH | 1 | 243 | 2.7% |
| MARKDOWN | 1 | 0 | 2.7% |

## 4.1 SOURCE ENCODINGS
All 37 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 54%, Encapsulated Accessors Files 11%, Generic / Templated Code Files 11%, Declarative / Non-Code 8%, Compute Cores Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 21 | 56.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 16 | 43.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 21*

**Composition by Extension & Reason:**
- `.rst`: 8x Excluded (Unsupported Extension: '.rst'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 458 LOC)
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 57.9 | 15.5 | 14.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 49.6 | 57.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 12.1 | 0.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 34.1 | 13.2 | 9.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 40.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 28.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3 | 3 | 0 | `propcache-0.4.1/packaging/pep517_backend/_transformers.py` |
| cleanup | 34 | 10 | 1 | `propcache-0.4.1/packaging/pep517_backend/_backend.py` |
| guards | 107 | 14 | 6 | `propcache-0.4.1/tests/test_under_cached_property.py` |
| danger | 72 | 15 | 4 | `propcache-0.4.1/tests/test_under_cached_property.py` |
| concurrency | 21 | 4 | 0 | `propcache-0.4.1/packaging/pep517_backend/_backend.py` |
| connectivity | 127 | 17 | 9 | `propcache-0.4.1/docs/Makefile` |
| io | 1 | 1 | 0 | `propcache-0.4.1/packaging/pep517_backend/_cython_configuration.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 1 | 1 | 0 | `propcache-0.4.1/packaging/pep517_backend/_transformers.py` |
| events | 0 | 0 | 0 | - |
| tests | 62 | 6 | 7 | `propcache-0.4.1/tests/test_cached_property.py` |
| docs | 99 | 17 | 9 | `propcache-0.4.1/tests/test_cached_property.py` |
| debt | 106 | 4 | 0 | `propcache-0.4.1/docs/Makefile` |
| mutation | 426 | 17 | 24 | `propcache-0.4.1/packaging/pep517_backend/_backend.py` |
| dead_code | 34 | 7 | 4 | `propcache-0.4.1/tests/test_cached_property.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `propcache-0.4.1/packaging/pep517_backend/_cython_configuration.py` (Hits: 1)
- `propcache-0.4.1/MANIFEST.in` (Hits: 0)
- `propcache-0.4.1/NOTICE` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **api.py** (`propcache-0.4.1/src/propcache/api.py`) — 4 inbound connections
2. **__init__.py** (`propcache-0.4.1/src/propcache/__init__.py`) — 3 inbound connections
3. **_helpers.py** (`propcache-0.4.1/src/propcache/_helpers.py`) — 3 inbound connections
4. **_compat.py** (`propcache-0.4.1/packaging/pep517_backend/_compat.py`) — 2 inbound connections
5. **_cython_configuration.py** (`propcache-0.4.1/packaging/pep517_backend/_cython_configuration.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_backend.py** (`propcache-0.4.1/packaging/pep517_backend/_backend.py`) — 19 outbound dependencies
2. **_cython_configuration.py** (`propcache-0.4.1/packaging/pep517_backend/_cython_configuration.py`) — 10 outbound dependencies
3. **cli.py** (`propcache-0.4.1/packaging/pep517_backend/cli.py`) — 8 outbound dependencies
4. **_compat.py** (`propcache-0.4.1/packaging/pep517_backend/_compat.py`) — 7 outbound dependencies
5. **test_cached_property.py** (`propcache-0.4.1/tests/test_cached_property.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `maybe_prebuild_c_extensions` **(Many-Argument Workhorses)** (@ `propcache-0.4.1/packaging/pep517_backend/_backend.py`) -> Impact: **13.1** | LOC: 62
- `_exclude_dir_path` **(Stateful Encapsulated Methods)** (@ `propcache-0.4.1/packaging/pep517_backend/_backend.py`) -> Impact: **9.1** | LOC: 21
- `pytest_collection_modifyitems` **(Generic / Templated Code)** (@ `propcache-0.4.1/tests/conftest.py`) -> Impact: **9.1** | LOC: 22
- `__get__` **(Compute Cores)** (@ `propcache-0.4.1/src/propcache/_helpers_c.pyx`) -> Impact: **8.7** | LOC: 14
- `get_requires_for_build_wheel` **(Compute Cores)** (@ `propcache-0.4.1/packaging/pep517_backend/_backend.py`) -> Impact: **8.4** | LOC: 27
- `test_under_cached_property_no_refcount_leak` **(Defensive Guards)** (@ `propcache-0.4.1/tests/test_under_cached_property.py`) -> Impact: **8.1** | LOC: 78
  * *Intent:* """Test that under_cached_property does not leak references."""
- `test_cached_property_no_refcount_leak` **(Defensive Guards)** (@ `propcache-0.4.1/tests/test_cached_property.py`) -> Impact: **8.0** | LOC: 75
  * *Intent:* """Test that cached_property does not leak references."""
- `_get_setting_value` **(Stateful Encapsulated Methods)** (@ `propcache-0.4.1/packaging/pep517_backend/_backend.py`) -> Impact: **7.7** | LOC: 19
- `__get__` **(Compute Cores)** (@ `propcache-0.4.1/src/propcache/_helpers_c.pyx`) -> Impact: **6.5** | LOC: 10
- `__set_name__` **(Compute Cores)** (@ `propcache-0.4.1/src/propcache/_helpers_c.pyx`) -> Impact: **6.4** | LOC: 8

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `propcache-0.4.1/tests` | 6 | 385.5 | 9.95% | 0.0% |
| `propcache-0.4.1/packaging/pep517_backend` | 8 | 294.0 | 13.16% | 0.0% |
| `propcache-0.4.1/src/propcache` | 5 | 156.92 | 32.27% | 0.0% |
| `propcache-0.4.1/docs` | 3 | 92.62 | 0.0% | 4.03% |
| `propcache-0.4.1/requirements` | 8 | 8.0 | 0.0% | 0.0% |
| `propcache-0.4.1/src/propcache.egg-info` | 3 | 3.14 | 0.0% | 0.0% |
| `propcache-0.4.1` | 2 | 2.0 | 0.0% | 0.0% |
| `propcache-0.4.1/docs/_static` | 1 | 1.0 | 0.0% | 0.0% |
| `propcache-0.4.1/packaging` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `propcache-0.4.1/docs/Makefile` -> **12.0836%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `propcache-0.4.1/packaging/pep517_backend/_cython_configuration.py` -> **100.0%** Exposure
- `propcache-0.4.1/packaging/pep517_backend/_transformers.py` -> **100.0%** Exposure
- `propcache-0.4.1/src/propcache/_helpers.py` -> **100.0%** Exposure
- `propcache-0.4.1/src/propcache/_helpers_py.py` -> **99.9997%** Exposure
- `propcache-0.4.1/src/propcache/_helpers_c.pyx` -> **99.8921%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `propcache-0.4.1/tests/test_under_cached_property.py` -> **9** Orphaned Functions | **18** Duplicates
- `propcache-0.4.1/tests/test_cached_property.py` -> **9** Orphaned Functions | **13** Duplicates
- `propcache-0.4.1/tests/test_benchmarks.py` -> **4** Orphaned Functions | **8** Duplicates
- `propcache-0.4.1/tests/conftest.py` -> **5** Orphaned Functions | **0** Duplicates
- `propcache-0.4.1/tests/test_init.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `79` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `propcache-0.4.1/packaging/pep517_backend/_backend.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.894)
- **Top Global Matches:** file_cluster_5: 6.894, file_cluster_12: 7.32, file_cluster_7: 8.305
- **Magnitude:** 129.62 | **LOC:** 392 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 27.033; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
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
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.033
  * `Betweenness (structural):` 0.002381 | `Closeness (structural):` 0.027778
  * `Imports (Out-Degree: 3):` ._compat, ._cython_configuration, ._transformers, Cython.Build.Cythonize, __future__, collections.abc, contextlib, distutils.command.install...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/tests/test_under_cached_property.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.999)
- **Top Global Matches:** file_cluster_5: 7.999, file_cluster_7: 9.552, file_cluster_12: 10.364
- **Magnitude:** 129.4 | **LOC:** 253 | **CtrlFlow:** 6.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 14.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (11.0%), Connectivity (formerly Api Exposure) (8.5%)
- **Documentation Coverage:** 49.0566% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_under_cached_property_no_refcount_leak` **(Defensive Guards)** (Impact: 8.1)
    * *Intent:* """Test that under_cached_property does not leak references."""
  * `test_under_cached_property_typeddict` **(C Struct Operations)** (Impact: 5.5)
    * *Intent:* """Test static typing passes with TypedDict."""
  * `test_under_cached_property` **(Stateful Encapsulated Methods)** (Impact: 5.2)
  * `test_under_cached_property_class_docstring` **(Defensive Guards)** (Impact: 5.1)
  * `count_sentinels` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* """Count the number of UnderCachedPropertySentinel instances in gc."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 24`, Duplicated Logic `duplicate_logic: 18`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 17`, Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` collections.abc, gc, propcache.api, pytest, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/tests/test_cached_property.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.87)
- **Top Global Matches:** file_cluster_12: 7.87, file_cluster_5: 8.567, file_cluster_7: 8.671
- **Magnitude:** 113.5 | **LOC:** 227 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 14.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.5%), Complexity Load (formerly Cognitive Load) (15.7%), Connectivity (formerly Api Exposure) (10.9%)
- **Documentation Coverage:** 32.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cached_property_no_refcount_leak` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* """Test that cached_property does not leak references."""
  * `test_cached_property_class_docstring` **(Defensive Guards)** (Impact: 4.9)
  * `test_cached_property` **(Annotated & Test Methods)** (Impact: 3.5)
  * `count_sentinels` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* """Count the number of CachedPropertySentinel instances in gc."""
  * `test_cached_property_without_cache` **(Annotated & Test Methods)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 27`, Duplicated Logic `duplicate_logic: 13`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 20`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` collections.abc, gc, operator, propcache.api, pytest, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/tests/test_benchmarks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.434)
- **Top Global Matches:** file_cluster_12: 8.434, file_cluster_13: 9.112, file_cluster_5: 9.436
- **Magnitude:** 74.52 | **LOC:** 93 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 14.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.3%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 30.7692% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_under_cached_property_cache_miss` **(Encapsulated Accessors)** (Impact: 3.8)
    * *Intent:* """Benchmark for under_cached_property cache miss."""
  * `test_under_cached_property_cache_hit` **(Encapsulated Accessors)** (Impact: 3.7)
    * *Intent:* """Benchmark for under_cached_property cache hit."""
  * `test_cached_property_cache_hit` **(C Struct Operations)** (Impact: 3.7)
    * *Intent:* """Benchmark for cached_property cache hit."""
  * `test_cached_property_cache_miss` **(C Struct Operations)** (Impact: 3.7)
    * *Intent:* """Benchmark for cached_property cache miss."""
  * `_run` **(Encapsulated Accessors)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 9`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` propcache, pytest, pytest_codspeed
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.649)
- **Top Global Matches:** file_cluster_2: 5.649, file_cluster_17: 7.416, file_cluster_15: 7.665
- **Magnitude:** 71.68 | **LOC:** 231 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.5%), Debt Markers (formerly Tech Debt) (12.1%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `htmlhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `applehelp` **(I/O & Config Routines)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Function Declarations `func_start: 29`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 29`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/packaging/pep517_backend/_transformers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.969)
- **Top Global Matches:** file_cluster_0: 5.969, file_cluster_16: 9.029, file_cluster_2: 9.032
- **Magnitude:** 55.9 | **LOC:** 112 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 41.502; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.2%)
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
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 41.502
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.07716
  * `Imports (Out-Degree: 0):` collections.abc, itertools, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.928)
- **Top Global Matches:** file_cluster_5: 6.928, file_cluster_12: 8.141, file_cluster_7: 8.573
- **Magnitude:** 52.7 | **LOC:** 116 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 14.612; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.7%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_collection_modifyitems` **(Generic / Templated Code)** (Impact: 9.1)
  * `tag` **(Annotated & Test Methods)** (Impact: 3.0)
    * *Intent:* """Return a text representation of the pure-python attribute."""
  * `imported_module` **(Annotated & Test Methods)** (Impact: 3.0)
    * *Intent:* """Return a loaded importable containing a propcache variant."""
  * `pytest_addoption` **(Parameter Forwarders)** (Impact: 2.6)
  * `propcache_module` **(Annotated & Test Methods)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 10`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` argparse, dataclasses, functools, importlib, pytest, types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/src/propcache/_helpers_c.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.636)
- **Top Global Matches:** file_cluster_15: 5.636, file_cluster_13: 6.737, file_cluster_11: 7.675
- **Magnitude:** 47.8 | **LOC:** 104 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 14.612; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (57.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__get__` **(Compute Cores)** (Impact: 8.7)
  * `__get__` **(Compute Cores)** (Impact: 6.5)
  * `__set_name__` **(Compute Cores)** (Impact: 6.4)
  * `__set__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/packaging/pep517_backend/_cython_configuration.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.479)
- **Top Global Matches:** file_cluster_5: 6.479, file_cluster_12: 9.721, file_cluster_7: 10.413
- **Magnitude:** 46.94 | **LOC:** 128 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 45.249; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (32.3%)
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
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.249
  * `Betweenness (structural):` 0.003175 | `Closeness (structural):` 0.074074
  * `Imports (Out-Degree: 2):` ._compat, ._transformers, __future__, collections.abc, contextlib, expandvars, os, pathlib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/src/propcache/_helpers.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.317)
- **Top Global Matches:** file_cluster_7: 5.317, file_cluster_14: 7.094, file_cluster_5: 9.558
- **Magnitude:** 41.56 | **LOC:** 40 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 129.688; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.0%), Complexity Load (formerly Cognitive Load) (57.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 129.688
  * `Betweenness (structural):` 0.00873 | `Closeness (structural):` 0.113426
  * `Imports (Out-Degree: 2):` ._helpers_c, ._helpers_py, os, sys, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/src/propcache/_helpers_py.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.438)
- **Top Global Matches:** file_cluster_5: 9.438, file_cluster_14: 10.542, file_cluster_7: 11.552
- **Magnitude:** 36.34 | **LOC:** 63 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 69.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__get__` **(Generic / Templated Code)** (Impact: 4.5)
  * `__get__` **(Generic / Templated Code)** (Impact: 2.1)
  * `__set__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__get__` **(Generic / Templated Code)** (Impact: 2.0)
  * `__init__` **(Generic / Templated Code)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 69.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.088889
  * `Imports (Out-Degree: 0):` collections.abc, functools, sys, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/docs/make.bat` (BATCH | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.128)
- **Top Global Matches:** file_cluster_2: 2.128, file_cluster_17: 4.964, file_cluster_13: 6.281
- **Magnitude:** 19.86 | **LOC:** 282 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/packaging/pep517_backend/cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.564)
- **Top Global Matches:** file_cluster_7: 7.564, file_cluster_12: 7.792, file_cluster_5: 8.016
- **Magnitude:** 17.48 | **LOC:** 55 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 27.033; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (19.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_main_program` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* """Invoke ``translate-cython`` or fail."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.033
  * `Betweenness (structural):` 0.002381 | `Closeness (structural):` 0.027778
  * `Imports (Out-Degree: 1):` ._cython_configuration, Cython.Compiler.CmdLine, Cython.Compiler.Main, __future__, collections.abc, itertools, pathlib, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/src/propcache/__init__.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.087)
- **Top Global Matches:** file_cluster_14: 9.087, file_cluster_7: 9.732, file_cluster_5: 9.938
- **Magnitude:** 16.62 | **LOC:** 33 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 88.361; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (63.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_import_facade` **(Encapsulated Accessors)** (Impact: 3.2)
    * *Intent:* """Import the public API from the `api` module."""
  * `_dir_facade` **(Encapsulated Accessors)** (Impact: 1.1)
    * *Intent:* """Include the public API in the module's dir() output."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 88.361
  * `Betweenness (structural):` 0.003968 | `Closeness (structural):` 0.104701
  * `Imports (Out-Degree: 1):` .api, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/packaging/pep517_backend/hooks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 4.677)
- **Top Global Matches:** file_cluster_14: 4.677, file_cluster_7: 7.695, file_cluster_5: 11.833
- **Magnitude:** 15.28 | **LOC:** 22 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 14.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ._backend, contextlib, setuptools.build_meta
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/src/propcache/api.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.251)
- **Top Global Matches:** file_cluster_2: 3.251, file_cluster_17: 4.696, file_cluster_13: 5.335
- **Magnitude:** 14.6 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 120.764; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (22.5%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 120.764
  * `Betweenness (structural):` 0.007937 | `Closeness (structural):` 0.136111
  * `Imports (Out-Degree: 1):` ._helpers
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/tests/test_init.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.592)
- **Top Global Matches:** file_cluster_12: 8.592, file_cluster_7: 8.67, file_cluster_5: 10.175
- **Magnitude:** 12.96 | **LOC:** 44 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 14.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.3%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_public_api_is_discoverable_in_dir` **(Annotated & Test Methods)** (Impact: 1.6)
    * *Intent:* """Verify the public API is discoverable programmatically."""
  * `test_api_at_top_level` **(Defensive Guards)** (Impact: 1.3)
    * *Intent:* """Verify the public API is accessible at top-level."""
  * `test_import_error_invalid_attr` **(Interface Declarations)** (Impact: 1.3)
    * *Intent:* """Verify importing an invalid attribute raises an ImportError."""
  * `test_importing_invalid_attr_raises` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* """Verify importing an invalid attribute raises an AttributeError."""
  * `test_no_wildcard_imports` **(Defensive Guards)** (Impact: 1.1)
    * *Intent:* """Verify wildcard imports are prohibited."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 6`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` propcache, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/packaging/pep517_backend/__main__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.795)
- **Top Global Matches:** file_cluster_2: 6.795, file_cluster_17: 7.427, file_cluster_13: 7.895
- **Magnitude:** 12.08 | **LOC:** 7 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 14.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .cli, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/packaging/pep517_backend/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/packaging/pep517_backend/_compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.657)
- **Top Global Matches:** file_cluster_5: 6.657, file_cluster_7: 7.975, file_cluster_12: 8.808
- **Magnitude:** 6.18 | **LOC:** 29 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 41.502; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.1%), Mutation Surface (formerly State Flux) (31.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chdir_cm` **(Generic / Templated Code)** (Impact: 1.8)
    * *Intent:* """Temporarily change the current directory, recovering on exit."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 41.502
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.07716
  * `Imports (Out-Degree: 0):` collections.abc, contextlib, os, pathlib, sys, tomli, tomllib
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `propcache-0.4.1/tests/test_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.261)
- **Top Global Matches:** file_cluster_15: 8.261, file_cluster_11: 8.301, file_cluster_13: 8.382
- **Magnitude:** 2.42 | **LOC:** 12 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 14.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_api` **(Defensive Guards)** (Impact: 1.3)
    * *Intent:* """Verify the public API is accessible."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` propcache
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/src/propcache.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.14 | **LOC:** 57 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/docs/spelling_wordlist.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.08 | **LOC:** 54 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 22 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `propcache-0.4.1/NOTICE` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 14.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `propcache-0.4.1/tests/test_init.py` (PYTHON) | Magnitude: 12.96 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 13), Test Assertions (test: 9), Defensive Checks (assert/try/guards) (safety: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `propcache-0.4.1/tests/test_api.py` (PYTHON) | Magnitude: 2.42 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 4), Space Indentation (indent_spaces: 4), Documentation Blocks (doc: 2)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `propcache-0.4.1/src/propcache/_helpers.py` -> **Severity: 0.873** (Bridge: 0.0087 * Flux: 100.0%)
- `propcache-0.4.1/src/propcache/__init__.py` -> **Severity: 0.396** (Bridge: 0.004 * Flux: 99.8341%)
- `propcache-0.4.1/packaging/pep517_backend/_cython_configuration.py` -> **Severity: 0.318** (Bridge: 0.0032 * Flux: 100.0%)
- `propcache-0.4.1/packaging/pep517_backend/_backend.py` -> **Severity: 0.237** (Bridge: 0.0024 * Flux: 99.6732%)
- `propcache-0.4.1/packaging/pep517_backend/cli.py` -> **Severity: 0.237** (Bridge: 0.0024 * Flux: 99.6316%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `propcache-0.4.1/src/propcache/_helpers.py` -> **Severity: 8.163** (Embedded: 0.1134 * Error Risk: 71.9676%)
- `propcache-0.4.1/src/propcache/_helpers_py.py` -> **Severity: 7.111** (Embedded: 0.0889 * Error Risk: 80.0%)
- `propcache-0.4.1/src/propcache/api.py` -> **Severity: 6.883** (Embedded: 0.1361 * Error Risk: 50.5714%)
- `propcache-0.4.1/src/propcache/__init__.py` -> **Severity: 6.65** (Embedded: 0.1047 * Error Risk: 63.5129%)
- `propcache-0.4.1/packaging/pep517_backend/_transformers.py` -> **Severity: 5.144** (Embedded: 0.0772 * Error Risk: 66.6708%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `propcache-0.4.1/src/propcache/_helpers_py.py` -> **Severity: 6973.0** (Blast Radius: 69.73 * Doc Risk: 100.0%)
- `propcache-0.4.1/packaging/pep517_backend/_backend.py` -> **Severity: 1998.09** (Blast Radius: 27.033 * Doc Risk: 73.913%)
- `propcache-0.4.1/packaging/pep517_backend/_transformers.py` -> **Severity: 1778.655** (Blast Radius: 41.502 * Doc Risk: 42.8571%)
- `propcache-0.4.1/docs/Makefile` -> **Severity: 1461.2** (Blast Radius: 14.612 * Doc Risk: 100.0%)
- `propcache-0.4.1/src/propcache/_helpers_c.pyx` -> **Severity: 1461.2** (Blast Radius: 14.612 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 181 call pairs -- scoped 28.2%, unique 0.0%, ambiguous 0.6%, external 71.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 181 | 28.2% | 0.0% | 0.6% | 71.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 15 source files by call graph, 0 headers by include count, 22 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `propcache-0.4.1/packaging/pep517_backend/_cython_configuration.py` | 2 | 2 | 4 |
| `propcache-0.4.1/packaging/pep517_backend/_transformers.py` | 2 | 2 | 2 |
| `propcache-0.4.1/packaging/pep517_backend/_compat.py` | 1 | 1 | 1 |
| `propcache-0.4.1/packaging/pep517_backend/cli.py` | 1 | 0 | 0 |
| `propcache-0.4.1/src/propcache/_helpers_c.pyx` | 1 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 5 | 5 | 0 |
| setuptools | 2 | 2 | 0 |
| expandvars | 1 | 1 | 0 |
| pytest_codspeed | 1 | 1 | 0 |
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
