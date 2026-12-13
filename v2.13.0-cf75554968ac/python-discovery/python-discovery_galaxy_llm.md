# ARCHITECTURAL_BRIEF: python-discovery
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
- **Scope:** 37 analyzed artifact(s), 4588 LOC.
- **Load-bearing artifact:** `python_discovery-1.2.1/src/python_discovery/_py_info.py` -- 13 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `python_discovery-1.2.1/src/python_discovery/_py_info.py` -- pulls in 22 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `python_discovery-1.2.1/src/python_discovery/_py_info.py` at magnitude 886.9 (structural weight, not risk).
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
| Total Artifacts | 52 |
| Analyzed Artifacts (Scanned) | 37 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 15 |
| Total LOC | 4588 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 71.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.298 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.018 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9385 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 27 | 4467 | 73.0% |
| YAML | 5 | 117 | 13.5% |
| MARKDOWN | 3 | 0 | 8.1% |
| CSS | 1 | 4 | 2.7% |
| XML | 1 | 0 | 2.7% |

## 4.1 SOURCE ENCODINGS
All 37 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 27%, Large Core Modules (2) 24%, Declarative / Non-Code 14%, Encapsulated Accessors Files 8%, Large Core Modules (3) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 34 | 91.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 8.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 15*

**Composition by Extension & Reason:**
- `.rst`: 6x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 64.4 | 21.9 | 19.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.2 | 46.6 | 50.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 9.9 | 0.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 2.5 | 0.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 73.6 | 15.2 | 10.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 65.2 | 2.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 30.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 212 | 18 | 16 | `python_discovery-1.2.1/tests/test_discovery.py` |
| cleanup | 65 | 17 | 5 | `python_discovery-1.2.1/tests/test_discovery.py` |
| guards | 624 | 25 | 45 | `python_discovery-1.2.1/tests/test_py_info_extra.py` |
| danger | 131 | 18 | 5 | `python_discovery-1.2.1/src/python_discovery/_windows/_pep514.py` |
| concurrency | 65 | 11 | 4 | `python_discovery-1.2.1/src/python_discovery/_discovery.py` |
| connectivity | 390 | 27 | 28 | `python_discovery-1.2.1/tests/test_py_info_extra.py` |
| io | 80 | 14 | 5 | `python_discovery-1.2.1/tests/test_cache.py` |
| crypto | 2 | 2 | 0 | `python_discovery-1.2.1/src/python_discovery/_cache.py` |
| ipc | 9 | 3 | 0 | `python_discovery-1.2.1/src/python_discovery/_cached_py_info.py` |
| time | 3 | 1 | 0 | `python_discovery-1.2.1/docs/conf.py` |
| serialization | 8 | 4 | 0 | `python_discovery-1.2.1/src/python_discovery/_cache.py` |
| regex | 20 | 6 | 2 | `python_discovery-1.2.1/src/python_discovery/_windows/_pep514.py` |
| events | 3 | 2 | 0 | `python_discovery-1.2.1/.github/workflows/check.yaml` |
| tests | 584 | 14 | 62 | `python_discovery-1.2.1/tests/test_py_info_extra.py` |
| docs | 86 | 15 | 8 | `python_discovery-1.2.1/src/python_discovery/_py_info.py` |
| debt | 1 | 1 | 0 | `python_discovery-1.2.1/src/python_discovery/_windows/_pep514.py` |
| mutation | 2200 | 29 | 132 | `python_discovery-1.2.1/src/python_discovery/_py_info.py` |
| dead_code | 270 | 14 | 24 | `python_discovery-1.2.1/tests/test_py_info_extra.py` |
| credential | 1 | 1 | 0 | `python_discovery-1.2.1/tests/windows/test_windows_pep514.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.8333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `python_discovery-1.2.1/tests/test_cache.py` (Hits: 16)
- `python_discovery-1.2.1/tests/test_discovery.py` (Hits: 15)
- `python_discovery-1.2.1/tests/test_discovery_extra.py` (Hits: 11)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_py_info.py** (`python_discovery-1.2.1/src/python_discovery/_py_info.py`) — 13 inbound connections
2. **__init__.py** (`python_discovery-1.2.1/src/python_discovery/__init__.py`) — 11 inbound connections
3. **_py_spec.py** (`python_discovery-1.2.1/src/python_discovery/_py_spec.py`) — 10 inbound connections
4. **_cache.py** (`python_discovery-1.2.1/src/python_discovery/_cache.py`) — 8 inbound connections
5. **_discovery.py** (`python_discovery-1.2.1/src/python_discovery/_discovery.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_py_info.py** (`python_discovery-1.2.1/src/python_discovery/_py_info.py`) — 22 outbound dependencies
2. **_cached_py_info.py** (`python_discovery-1.2.1/src/python_discovery/_cached_py_info.py`) — 18 outbound dependencies
3. **test_py_info.py** (`python_discovery-1.2.1/tests/py_info/test_py_info.py`) — 16 outbound dependencies
4. **_discovery.py** (`python_discovery-1.2.1/src/python_discovery/_discovery.py`) — 14 outbound dependencies
5. **test_discovery.py** (`python_discovery-1.2.1/tests/test_discovery.py`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_get_via_file_cache` **(Many-Argument Workhorses)** (@ `python_discovery-1.2.1/src/python_discovery/_cached_py_info.py`) -> Impact: **36.9** | LOC: 52
- `test_discovery_via_path` **(Many-Argument Workhorses)** (@ `python_discovery-1.2.1/tests/test_discovery.py`) -> Impact: **36.4** | LOC: 40
- `satisfies` **(Compute Cores)** (@ `python_discovery-1.2.1/src/python_discovery/_py_spec.py`) -> Impact: **34.2** | LOC: 26
  * *Intent:* """ Check if this spec is compatible with the given *spec* (e.g. PEP-514 on Windows). :param spec: the requirement to check against. """
- `satisfies` **(Compute Cores)** (@ `python_discovery-1.2.1/src/python_discovery/_py_info.py`) -> Impact: **33.1** | LOC: 23
  * *Intent:* """ Check if a given specification can be satisfied by this python interpreter instance. :param spec: the specification to check against. :param impl_...
- `_mock_pyinfo` **(Stateful Encapsulated Methods)** (@ `python_discovery-1.2.1/tests/windows/conftest.py`) -> Impact: **30.7** | LOC: 26
- `_check_exe` **(Many-Argument Workhorses)** (@ `python_discovery-1.2.1/src/python_discovery/_py_info.py`) -> Impact: **29.8** | LOC: 30
- `discover_exe` **(Many-Argument Workhorses)** (@ `python_discovery-1.2.1/src/python_discovery/_py_info.py`) -> Impact: **24.0** | LOC: 39
- `_find_interpreter` **(Stateful Encapsulated Methods)** (@ `python_discovery-1.2.1/src/python_discovery/_discovery.py`) -> Impact: **20.8** | LOC: 25
- `_satisfies_version_specifier` **(Stateful Encapsulated Methods)** (@ `python_discovery-1.2.1/src/python_discovery/_py_info.py`) -> Impact: **20.2** | LOC: 22
- `_init_sysconfig` **(Stateful Encapsulated Methods)** (@ `python_discovery-1.2.1/src/python_discovery/_py_info.py`) -> Impact: **19.9** | LOC: 31

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `python_discovery-1.2.1/src/python_discovery` | 8 | 2116.82 | 30.07% | 0.0% |
| `python_discovery-1.2.1/tests` | 9 | 1453.96 | 30.92% | 0.0% |
| `python_discovery-1.2.1/tests/py_info` | 2 | 389.84 | 30.25% | 0.0% |
| `python_discovery-1.2.1/tests/windows` | 4 | 254.8 | 10.14% | 0.0% |
| `python_discovery-1.2.1/src/python_discovery/_windows` | 3 | 245.96 | 38.68% | 3.3% |
| `python_discovery-1.2.1/.github` | 4 | 38.28 | 0.0% | 0.0% |
| `python_discovery-1.2.1/docs` | 1 | 37.76 | 0.0% | 0.0% |
| `python_discovery-1.2.1/.github/workflows` | 2 | 14.66 | 3.73% | 0.0% |
| `python_discovery-1.2.1/docs/_static` | 2 | 11.12 | 0.0% | 0.0% |
| `python_discovery-1.2.1` | 2 | 2.22 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `python_discovery-1.2.1/src/python_discovery/_windows/_pep514.py` -> **9.907%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `python_discovery-1.2.1/docs/conf.py` -> **100.0%** Exposure
- `python_discovery-1.2.1/src/python_discovery/_cached_py_info.py` -> **100.0%** Exposure
- `python_discovery-1.2.1/src/python_discovery/_discovery.py` -> **100.0%** Exposure
- `python_discovery-1.2.1/src/python_discovery/_py_info.py` -> **100.0%** Exposure
- `python_discovery-1.2.1/src/python_discovery/_py_spec.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `python_discovery-1.2.1/tests/test_py_info_extra.py` -> **59** Orphaned Functions | **0** Duplicates
- `python_discovery-1.2.1/tests/test_specifier.py` -> **39** Orphaned Functions | **0** Duplicates
- `python_discovery-1.2.1/tests/py_info/test_py_info.py` -> **29** Orphaned Functions | **0** Duplicates
- `python_discovery-1.2.1/tests/test_discovery_extra.py` -> **28** Orphaned Functions | **0** Duplicates
- `python_discovery-1.2.1/tests/test_discovery.py` -> **24** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `221` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `python_discovery-1.2.1/src/python_discovery/_py_info.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.609)
- **Top Global Matches:** file_cluster_12: 7.609, file_cluster_5: 7.885, file_cluster_7: 10.129
- **Magnitude:** 886.9 | **LOC:** 814 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **22**; blast radius 118.237; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (45.6%)
- **Documentation Coverage:** 50.5155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `satisfies` **(Compute Cores)** (Impact: 33.1)
    * *Intent:* """ Check if a given specification can be satisfied by this python interpreter instance. :param spec...
  * `_check_exe` **(Many-Argument Workhorses)** (Impact: 29.8)
  * `discover_exe` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `_satisfies_version_specifier` **(Stateful Encapsulated Methods)** (Impact: 20.2)
  * `_init_sysconfig` **(Stateful Encapsulated Methods)** (Impact: 19.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 138 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 454
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 178`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 31`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 118.237
  * `Betweenness (structural):` 0.028042 | `Closeness (structural):` 0.391304
  * `Imports (Out-Degree: 4):` ._cache, ._cached_py_info, ._compat, ._py_spec, __future__, collections, collections.abc, distutils...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/tests/test_py_info_extra.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.937)
- **Top Global Matches:** file_cluster_12: 7.937, file_cluster_15: 8.447, file_cluster_13: 9.028
- **Magnitude:** 380.42 | **LOC:** 517 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.2%), Complexity Load (formerly Cognitive Load) (41.1%), Connectivity (formerly Api Exposure) (13.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_possible_base_case_sensitive` **(Defensive Guards)** (Impact: 7.6)
  * `test_resolve_to_system_single_prefix_self_link` **(Defensive Guards)** (Impact: 4.3)
  * `test_from_exe_resolve_error` **(Defensive Guards)** (Impact: 4.1)
  * `test_check_exe_mismatch_not_exact` **(Type Conversions)** (Impact: 4.0)
  * `test_check_exe_mismatch_exact` **(Type Conversions)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 18 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 59`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 168`, Unreferenced Definitions `unreferenced_by_name: 59`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 85`, Test Assertions `test: 106`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, copy, logging, os, pathlib, pytest, pytest_mock, python_discovery...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/src/python_discovery/_discovery.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.185)
- **Top Global Matches:** file_cluster_0: 9.185, file_cluster_5: 9.292, file_cluster_12: 9.874
- **Magnitude:** 364.74 | **LOC:** 336 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 36.719; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.1%)
- **Documentation Coverage:** 72.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_find_interpreter` **(Stateful Encapsulated Methods)** (Impact: 20.8)
  * `_read_python_version_file` **(Stateful Encapsulated Methods)** (Impact: 18.1)
    * *Intent:* """Read a ``.python-version`` file, optionally searching parent directories."""
  * `propose_interpreters` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `_propose_explicit` **(Stateful Encapsulated Methods)** (Impact: 15.5)
  * `_propose_from_path` **(Stateful Encapsulated Methods)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 56`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 10`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.719
  * `Betweenness (structural):` 0.032143 | `Closeness (structural):` 0.210526
  * `Imports (Out-Degree: 5):` ._cache, ._compat, ._py_info, ._py_spec, ._windows, __future__, collections.abc, contextlib...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/tests/test_discovery.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.569)
- **Top Global Matches:** file_cluster_10: 8.569, file_cluster_13: 8.585, file_cluster_15: 8.628
- **Magnitude:** 360.98 | **LOC:** 447 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.1%), Connectivity (formerly Api Exposure) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_discovery_via_path` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `test_shim_resolved_to_real_binary` **(Type Conversions)** (Impact: 12.3)
  * `test_uv_python` **(Type Conversions)** (Impact: 6.9)
  * `test_discovery_absolute_path_with_try_first` **(Type Conversions)** (Impact: 6.3)
  * `_create_versioned_binary` **(Stateful Encapsulated Methods)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 50 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 28`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 97`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 26`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Test Assertions `test: 67`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, logging, os, pathlib, pytest, pytest_mock, python_discovery, python_discovery._discovery...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/tests/py_info/test_py_info.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.009)
- **Top Global Matches:** file_cluster_12: 7.009, file_cluster_13: 8.937, file_cluster_15: 9.099
- **Magnitude:** 310.1 | **LOC:** 455 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%), Complexity Load (formerly Cognitive Load) (28.9%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_system_executable_no_exact_match` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `test_bad_exe_py_info_no_raise` **(Defensive Guards)** (Impact: 7.7)
  * `test_select_most_likely_prefers_machine_match` **(Defensive Guards)** (Impact: 6.6)
  * `_generate_not_match_current_interpreter_version` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `test_py_info_ignores_distutils_config` **(Defensive Guards)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 88`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 31`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Test Assertions `test: 69`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, copy, itertools, json, logging, os, pathlib, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/src/python_discovery/_cached_py_info.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.776)
- **Top Global Matches:** file_cluster_12: 7.776, file_cluster_5: 7.783, file_cluster_0: 9.629
- **Magnitude:** 272.28 | **LOC:** 265 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **18**; blast radius 50.029; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.4%), Complexity Load (formerly Cognitive Load) (61.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_via_file_cache` **(Many-Argument Workhorses)** (Impact: 36.9)
  * `_run_subprocess` **(Many-Argument Workhorses)** (Impact: 18.8)
  * `_get_from_cache` **(Stateful Encapsulated Methods)** (Impact: 13.1)
  * `from_exe` **(Many-Argument Workhorses)** (Impact: 11.4)
  * `_extract_between_cookies` **(Stateful Encapsulated Methods)** (Impact: 10.7)
    * *Intent:* """Extract payload between reversed cookie markers, forwarding any surrounding output to stdout."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 64`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 7`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 50.029
  * `Betweenness (structural):` 0.000661 | `Closeness (structural):` 0.243243
  * `Imports (Out-Degree: 2):` ._cache, ._py_info, __future__, collections, collections.abc, contextlib, hashlib, json...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/src/python_discovery/_py_spec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.204)
- **Top Global Matches:** file_cluster_4: 7.204, file_cluster_12: 11.029, file_cluster_6: 11.343
- **Magnitude:** 250.4 | **LOC:** 263 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **7**; blast radius 79.659; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (26.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `satisfies` **(Compute Cores)** (Impact: 34.2)
    * *Intent:* """ Check if this spec is compatible with the given *spec* (e.g. PEP-514 on Windows). :param spec: t...
  * `_check_version_specifier` **(Stateful Encapsulated Methods)** (Impact: 18.4)
    * *Intent:* """Check if version specifier is satisfied."""
  * `generate_re` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* """ Generate a regular expression for matching interpreter filenames. :param windows: if ``True``, r...
  * `_parse_version_parts` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `_parse_spec_pattern` **(Stateful Encapsulated Methods)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 50`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 79.659
  * `Betweenness (structural):` 0.008466 | `Closeness (structural):` 0.346154
  * `Imports (Out-Degree: 2):` ._py_info, ._specifier, __future__, contextlib, pathlib, re, typing
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/src/python_discovery/_specifier.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.682)
- **Top Global Matches:** file_cluster_12: 6.682, file_cluster_15: 8.163, file_cluster_5: 8.275
- **Magnitude:** 212.22 | **LOC:** 312 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **8**; blast radius 75.343; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (42.7%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__lt__` **(Defensive Guards)** (Impact: 18.0)
  * `from_string` **(Type Conversions)** (Impact: 9.8)
    * *Intent:* """ Parse a PEP 440 version string (e.g. ``3.12.1``). :param version_str: the version string to pars...
  * `_check_standard` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `_check_compatible_release` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `contains` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* """ Check if a version string satisfies this specifier. :param version_str: the version string to te...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 75.343
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.292398
  * `Imports (Out-Degree: 0):` __future__, collections.abc, contextlib, dataclasses, operator, re, sys, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/tests/windows/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.588)
- **Top Global Matches:** file_cluster_5: 7.588, file_cluster_7: 10.108, file_cluster_12: 10.141
- **Magnitude:** 196.86 | **LOC:** 176 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (77.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.2%), Connectivity (formerly Api Exposure) (0.2%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mock_pyinfo` **(Stateful Encapsulated Methods)** (Impact: 30.7)
  * `satisfies` **(Compute Cores)** (Impact: 17.8)
  * `_make_open_key_ex` **(Stateful Encapsulated Methods)** (Impact: 13.0)
  * `_open_key_ex` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `_mock_registry` **(Stateful Encapsulated Methods)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, collections.abc, contextlib, os, pathlib, pytest, python_discovery._cached_py_info, python_discovery._py_info...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/src/python_discovery/_windows/_pep514.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.149)
- **Top Global Matches:** file_cluster_5: 9.149, file_cluster_14: 9.602, file_cluster_7: 10.294
- **Magnitude:** 188.42 | **LOC:** 223 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 39.394; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.0%), Complexity Load (formerly Cognitive Load) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_exe` **(Defensive Guards)** (Impact: 14.4)
  * `load_threaded` **(Defensive Guards)** (Impact: 11.7)
  * `process_tag` **(Many-Argument Workhorses)** (Impact: 10.5)
  * `parse_version` **(Type Conversions)** (Impact: 10.5)
  * `process_set` **(Defensive Guards)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 39.394
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.1513
  * `Imports (Out-Degree: 0):` __future__, collections.abc, logging, os, re, sys, typing, winreg
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/tests/test_discovery_extra.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.515)
- **Top Global Matches:** file_cluster_12: 7.515, file_cluster_7: 9.761, file_cluster_15: 10.038
- **Magnitude:** 179.18 | **LOC:** 242 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.4%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_propose_interpreters_try_first_with_duplicate` **(Type Conversions)** (Impact: 6.1)
  * `test_propose_interpreters_relative_path` **(Type Conversions)** (Impact: 4.7)
  * `test_propose_interpreters_relative_spec_is_abs` **(Type Conversions)** (Impact: 3.8)
  * `test_propose_interpreters_try_first_with_missing` **(Type Conversions)** (Impact: 3.3)
  * `test_active_versions_global_version_file` **(Type Conversions)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 61`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 28`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Test Assertions `test: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, os, pathlib, pytest, pytest_mock, python_discovery, python_discovery._discovery, python_discovery._py_spec...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/tests/test_py_spec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.898)
- **Top Global Matches:** file_cluster_13: 7.898, file_cluster_0: 8.738, file_cluster_15: 9.003
- **Magnitude:** 134.56 | **LOC:** 238 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (65.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.8%), Guard Balance (formerly Safety Score) (33.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_version_satisfies_pairs` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `_version_not_satisfies_pairs` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `test_bad_py_spec` **(Defensive Guards)** (Impact: 2.5)
  * `test_spec_parse_arch_and_machine_together` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_spec_satisfies_machine` **(Annotated & Test Methods)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 35`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, pathlib, pytest, python_discovery, python_discovery._py_info, python_discovery._specifier, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/tests/test_cached_py_info.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.692)
- **Top Global Matches:** file_cluster_15: 8.692, file_cluster_13: 9.053, file_cluster_11: 9.232
- **Magnitude:** 129.08 | **LOC:** 241 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.2%), Guard Balance (formerly Safety Score) (30.3%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_from_exe_retry_on_first_failure` **(Defensive Guards)** (Impact: 4.7)
  * `test_run_subprocess_with_cookies` **(Defensive Guards)** (Impact: 2.3)
  * `test_get_via_file_cache_stale_hash` **(Defensive Guards)** (Impact: 2.2)
  * `test_get_via_file_cache_py_info_none` **(Defensive Guards)** (Impact: 2.1)
  * `test_get_via_file_cache_hash_oserror` **(Type Conversions)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 64`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 22`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Test Assertions `test: 41`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, json, logging, os, pathlib, pytest, pytest_mock, python_discovery...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/tests/test_specifier.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.341)
- **Top Global Matches:** file_cluster_12: 7.341, file_cluster_7: 9.116, file_cluster_5: 9.679
- **Magnitude:** 113.72 | **LOC:** 300 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (22.0%), Connectivity (formerly Api Exposure) (12.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_version_parse` **(Defensive Guards)** (Impact: 2.7)
  * `test_version_lt` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_specifier_contains` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_specifier_set_contains` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_specifier_contains_version_none` **(Interface Declarations)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Test Assertions `test: 92`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, pytest, python_discovery._specifier
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/src/python_discovery/_cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.865)
- **Top Global Matches:** file_cluster_5: 6.865, file_cluster_12: 7.821, file_cluster_7: 8.905
- **Magnitude:** 97.38 | **LOC:** 186 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 99.016; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.0%), Connectivity (formerly Api Exposure) (73.6%), Guard Balance (formerly Safety Score) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.8696% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `py_info_clear` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* """Remove all cached interpreter information."""
  * `read` **(Defensive Guards)** (Impact: 5.0)
  * `write` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """ Persist *content* to the store. :param content: interpreter metadata to cache. """
  * `py_info` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """ Return the content store for the interpreter at *path*. :param path: absolute path to a Python e...
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 28`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 99.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.347222
  * `Imports (Out-Degree: 0):` __future__, collections.abc, contextlib, filelock, hashlib, json, logging, pathlib...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/tests/py_info/test_py_info_exe_based_of.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.308)
- **Top Global Matches:** file_cluster_12: 8.308, file_cluster_5: 9.397, file_cluster_13: 9.837
- **Magnitude:** 79.74 | **LOC:** 83 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.6%), Connectivity (formerly Api Exposure) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_discover_ok` **(Many-Argument Workhorses)** (Impact: 16.9)
  * `_discover_base_folders` **(Encapsulated Accessors)** (Impact: 3.5)
  * `test_discover_empty_folder` **(Type Conversions)** (Impact: 1.9)
  * `_fs_supports_symlink` **(Encapsulated Accessors)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, logging, pathlib, pytest, python_discovery, python_discovery._compat, python_discovery._discovery, python_discovery._py_info
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/tests/test_py_spec_extra.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.363)
- **Top Global Matches:** file_cluster_12: 7.363, file_cluster_11: 8.069, file_cluster_15: 8.658
- **Magnitude:** 72.08 | **LOC:** 131 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.9%), Guard Balance (formerly Safety Score) (34.9%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_specifier_with_invalid_inner` **(Defensive Guards)** (Impact: 3.1)
  * `test_get_required_precision_none` **(Interface Declarations)** (Impact: 1.6)
  * `test_get_required_precision_attribute_error` **(Interface Declarations)** (Impact: 1.6)
  * `test_specifier_parse_failure_fallback` **(Defensive Guards)** (Impact: 1.2)
  * `test_version_specifier_satisfies_micro` **(Defensive Guards)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Test Assertions `test: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, python_discovery, python_discovery._specifier, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/tests/test_cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.59)
- **Top Global Matches:** file_cluster_11: 7.59, file_cluster_15: 7.982, file_cluster_10: 9.301
- **Magnitude:** 70.34 | **LOC:** 116 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.6%), Complexity Load (formerly Cognitive Load) (32.2%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_disk_cache_py_info_clear_skips_non_json` **(Defensive Guards)** (Impact: 3.3)
  * `test_disk_cache_py_info_clear` **(Defensive Guards)** (Impact: 1.8)
  * `test_disk_content_store_read_valid_json` **(Defensive Guards)** (Impact: 1.7)
  * `test_disk_content_store_read_invalid_json` **(Defensive Guards)** (Impact: 1.7)
  * `test_disk_content_store_remove` **(Defensive Guards)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 18`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, pathlib, python_discovery._cache
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/src/python_discovery/_windows/_propose.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.05)
- **Top Global Matches:** file_cluster_9: 8.05, file_cluster_0: 13.45, file_cluster_16: 13.615
- **Magnitude:** 40.86 | **LOC:** 54 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 23.052; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.4%), Complexity Load (formerly Cognitive Load) (51.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `propose_interpreters` **(Many-Argument Workhorses)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.052
  * `Betweenness (structural):` 0.004762 | `Closeness (structural):` 0.120988
  * `Imports (Out-Degree: 4):` ._pep514, __future__, collections.abc, python_discovery._cache, python_discovery._py_info, python_discovery._py_spec, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.403)
- **Top Global Matches:** file_cluster_7: 4.403, file_cluster_12: 6.742, file_cluster_5: 8.416
- **Magnitude:** 37.76 | **LOC:** 49 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 22`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, datetime, python_discovery
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/tests/windows/test_windows_pep514.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.384)
- **Top Global Matches:** file_cluster_13: 6.384, file_cluster_2: 7.708, file_cluster_15: 7.938
- **Magnitude:** 29.98 | **LOC:** 157 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 13.462; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.7%), Connectivity (formerly Api Exposure) (6.4%), Complexity Load (formerly Cognitive Load) (6.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pep514` **(I/O & Config Routines)** (Impact: 3.5)
  * `test_pep514_run` **(Defensive Guards)** (Impact: 3.5)
  * `test_pep514_discovers_interpreters` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_pep514_parse_functions` **(Annotated & Test Methods)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, pytest, python_discovery._windows, python_discovery._windows._pep514, sys, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/tests/windows/winreg_mock_values.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.574)
- **Top Global Matches:** file_cluster_2: 1.574, file_cluster_17: 4.62, file_cluster_13: 5.886
- **Magnitude:** 22.38 | **LOC:** 171 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 13.462; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.462
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python_discovery-1.2.1/src/python_discovery/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.327)
- **Top Global Matches:** file_cluster_2: 5.327, file_cluster_17: 5.807, file_cluster_13: 6.287
- **Magnitude:** 18.42 | **LOC:** 28 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **7**; blast radius 58.28; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%), Connectivity (formerly Api Exposure) (26.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 58.28
  * `Betweenness (structural):` 0.038624 | `Closeness (structural):` 0.305556
  * `Imports (Out-Degree: 5):` ._cache, ._discovery, ._py_info, ._py_spec, ._specifier, __future__, importlib.metadata
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/src/python_discovery/_windows/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.726)
- **Top Global Matches:** file_cluster_2: 3.726, file_cluster_17: 4.794, file_cluster_13: 5.362
- **Magnitude:** 16.68 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 22.565; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (22.5%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.565
  * `Betweenness (structural):` 0.020635 | `Closeness (structural):` 0.151434
  * `Imports (Out-Degree: 2):` ._pep514, ._propose, __future__
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `python_discovery-1.2.1/src/python_discovery/_compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.986)
- **Top Global Matches:** file_cluster_13: 7.986, file_cluster_0: 8.162, file_cluster_15: 8.574
- **Magnitude:** 14.48 | **LOC:** 30 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 47.689; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.2%), Guard Balance (formerly Safety Score) (54.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (33.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fs_path_id` **(Parameter Forwarders)** (Impact: 2.9)
  * `fs_is_case_sensitive` **(Annotated & Test Methods)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 47.689
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.263889
  * `Imports (Out-Degree: 0):` __future__, functools, logging, pathlib, tempfile, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `python_discovery-1.2.1/src/python_discovery/_discovery.py` (PYTHON) | Magnitude: 364.74 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 210), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Branches & Conditionals (branch: 65), State Mutation (state_mutation: 56)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `python_discovery-1.2.1/tests/test_discovery.py` (PYTHON) | Magnitude: 360.98 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 300), Structural Keywords (return/def/void/export) (structural_boundaries: 122), Variable Declarations (core_var_decl: 107), snake_case Names (design_snake_case: 106)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `python_discovery-1.2.1/src/python_discovery/_cached_py_info.py` (PYTHON) | Magnitude: 272.28 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 188), Structural Keywords (return/def/void/export) (structural_boundaries: 67), State Mutation (state_mutation: 64), Variable Declarations (core_var_decl: 62)
- `python_discovery-1.2.1/tests/windows/test_windows.py` (PYTHON) | Magnitude: 5.58 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 6), Imports & Includes (import: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `python_discovery-1.2.1/src/python_discovery/_discovery.py` -> **Severity: 3.214** (Bridge: 0.0321 * Flux: 100.0%)
- `python_discovery-1.2.1/src/python_discovery/_py_info.py` -> **Severity: 2.804** (Bridge: 0.028 * Flux: 100.0%)
- `python_discovery-1.2.1/src/python_discovery/__init__.py` -> **Severity: 1.197** (Bridge: 0.0386 * Flux: 31.0026%)
- `python_discovery-1.2.1/src/python_discovery/_py_spec.py` -> **Severity: 0.847** (Bridge: 0.0085 * Flux: 100.0%)
- `python_discovery-1.2.1/src/python_discovery/_windows/_propose.py` -> **Severity: 0.476** (Bridge: 0.0048 * Flux: 99.9994%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `python_discovery-1.2.1/src/python_discovery/_py_info.py` -> **Severity: 32.148** (Embedded: 0.3913 * Error Risk: 82.1573%)
- `python_discovery-1.2.1/src/python_discovery/_py_spec.py` -> **Severity: 26.39** (Embedded: 0.3462 * Error Risk: 76.2369%)
- `python_discovery-1.2.1/src/python_discovery/_cache.py` -> **Severity: 20.398** (Embedded: 0.3472 * Error Risk: 58.7463%)
- `python_discovery-1.2.1/src/python_discovery/_specifier.py` -> **Severity: 18.485** (Embedded: 0.2924 * Error Risk: 63.2183%)
- `python_discovery-1.2.1/src/python_discovery/_cached_py_info.py` -> **Severity: 18.089** (Embedded: 0.2432 * Error Risk: 74.3656%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `python_discovery-1.2.1/src/python_discovery/_cache.py` -> **Severity: 6027.064** (Blast Radius: 99.016 * Doc Risk: 60.8696%)
- `python_discovery-1.2.1/src/python_discovery/_py_info.py` -> **Severity: 5972.801** (Blast Radius: 118.237 * Doc Risk: 50.5155%)
- `python_discovery-1.2.1/src/python_discovery/_specifier.py` -> **Severity: 5381.645** (Blast Radius: 75.343 * Doc Risk: 71.4286%)
- `python_discovery-1.2.1/src/python_discovery/_compat.py` -> **Severity: 4768.9** (Blast Radius: 47.689 * Doc Risk: 100.0%)
- `python_discovery-1.2.1/src/python_discovery/_cached_py_info.py` -> **Severity: 4690.219** (Blast Radius: 50.029 * Doc Risk: 93.75%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1546 call pairs -- scoped 33.4%, unique 0.0%, ambiguous 4.9%, external 61.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1546 | 33.4% | 0.0% | 4.9% | 61.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 25 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `python_discovery-1.2.1/src/python_discovery/_cache.py` | 10 | 45 | 50 |
| `python_discovery-1.2.1/src/python_discovery/_py_info.py` | 10 (+1 possible) | 61 | 60 |
| `python_discovery-1.2.1/src/python_discovery/_py_spec.py` | 8 | 66 | 63 |
| `python_discovery-1.2.1/src/python_discovery/_specifier.py` | 5 | 45 | 39 |
| `python_discovery-1.2.1/src/python_discovery/_compat.py` | 3 | 4 | 8 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 12 | 12 | 0 |
| pytest_mock | 5 | 5 | 0 |
| filelock | 1 | 1 | 0 |
| platformdirs | 1 | 1 | 0 |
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
