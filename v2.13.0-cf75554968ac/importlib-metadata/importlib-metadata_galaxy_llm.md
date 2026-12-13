# ARCHITECTURAL_BRIEF: importlib-metadata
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
- **Scope:** 37 analyzed artifact(s), 1981 LOC.
- **Load-bearing artifact:** `importlib_metadata-9.0.0/importlib_metadata/__init__.py` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `importlib_metadata-9.0.0/importlib_metadata/__init__.py` -- pulls in 31 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `importlib_metadata-9.0.0/importlib_metadata/__init__.py` at magnitude 548.66 (structural weight, not risk).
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
| Total Artifacts | 63 |
| Analyzed Artifacts (Scanned) | 37 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 26 |
| Total LOC | 1981 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 58.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3272 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5407 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7791 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 30 | 1871 | 81.1% |
| PLAINTEXT | 4 | 0 | 10.8% |
| YAML | 2 | 110 | 5.4% |
| MARKDOWN | 1 | 0 | 2.7% |

## 4.1 SOURCE ENCODINGS
All 37 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 41%, Parameter Forwarders Files 24%, Large Core Modules (3) 11%, Declarative / Non-Code 8%, Interface Declarations Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 32 | 86.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 13.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 26*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.rst`: 6x Excluded (Unsupported Extension: '.rst')
- `.toml`: 4x Excluded (Unsupported Extension: '.toml')
- `.ini`: 3x Excluded (Unsupported Extension: '.ini')
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.whl`: 2x Excluded (Unsupported Extension: '.whl')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.egg`: 1x Excluded (Unsupported Extension: '.egg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 48.9 | 9.5 | 0.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 64.4 | 35.8 | 50.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 10.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 73.8 | 21.2 | 9.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.7 | 3.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.6 | 50.4 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 44 | 12 | 3 | `importlib_metadata-9.0.0/tests/test_main.py` |
| cleanup | 43 | 9 | 4 | `importlib_metadata-9.0.0/tests/test_main.py` |
| guards | 162 | 16 | 7 | `importlib_metadata-9.0.0/tests/test_api.py` |
| danger | 27 | 10 | 1 | `importlib_metadata-9.0.0/importlib_metadata/__init__.py` |
| concurrency | 16 | 6 | 2 | `importlib_metadata-9.0.0/importlib_metadata/_itertools.py` |
| connectivity | 331 | 23 | 17 | `importlib_metadata-9.0.0/importlib_metadata/__init__.py` |
| io | 35 | 8 | 2 | `importlib_metadata-9.0.0/importlib_metadata/__init__.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 1 | 0 | `importlib_metadata-9.0.0/tests/test_zip.py` |
| time | 0 | 0 | 0 | - |
| serialization | 5 | 3 | 0 | `importlib_metadata-9.0.0/importlib_metadata/__init__.py` |
| regex | 11 | 6 | 1 | `importlib_metadata-9.0.0/importlib_metadata/__init__.py` |
| events | 1 | 1 | 0 | `importlib_metadata-9.0.0/tests/test_zip.py` |
| tests | 148 | 4 | 0 | `importlib_metadata-9.0.0/tests/test_main.py` |
| docs | 134 | 19 | 4 | `importlib_metadata-9.0.0/importlib_metadata/__init__.py` |
| debt | 10 | 4 | 0 | `importlib_metadata-9.0.0/.github/workflows/main.yml` |
| mutation | 519 | 23 | 39 | `importlib_metadata-9.0.0/importlib_metadata/__init__.py` |
| dead_code | 105 | 9 | 5 | `importlib_metadata-9.0.0/tests/test_main.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `importlib_metadata-9.0.0/importlib_metadata/__init__.py` (Hits: 18)
- `importlib_metadata-9.0.0/tests/_path.py` (Hits: 6)
- `importlib_metadata-9.0.0/.github/workflows/main.yml` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`importlib_metadata-9.0.0/importlib_metadata/__init__.py`) — 6 inbound connections
2. **fixtures.py** (`importlib_metadata-9.0.0/tests/fixtures.py`) — 4 inbound connections
3. **_compat.py** (`importlib_metadata-9.0.0/importlib_metadata/_compat.py`) — 2 inbound connections
4. **_functools.py** (`importlib_metadata-9.0.0/importlib_metadata/_functools.py`) — 2 inbound connections
5. **_meta.py** (`importlib_metadata-9.0.0/importlib_metadata/_meta.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`importlib_metadata-9.0.0/importlib_metadata/__init__.py`) — 31 outbound dependencies
2. **fixtures.py** (`importlib_metadata-9.0.0/tests/fixtures.py`) — 12 outbound dependencies
3. **test_main.py** (`importlib_metadata-9.0.0/tests/test_main.py`) — 10 outbound dependencies
4. **_path.py** (`importlib_metadata-9.0.0/tests/_path.py`) — 6 outbound dependencies
5. **test_api.py** (`importlib_metadata-9.0.0/tests/test_api.py`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_get_values` **(Stateful Encapsulated Methods)** (@ `importlib_metadata-9.0.0/importlib_metadata/_itertools.py`) -> Impact: **13.4** | LOC: 25
  * *Intent:* """ Helper to yield items from the parent iterator that match *value*. Items that don't match are stored in the local cache as they are encountered. "...
- `_convert_egg_info_reqs_to_simple_reqs` **(Stateful Encapsulated Methods)** (@ `importlib_metadata-9.0.0/importlib_metadata/__init__.py`) -> Impact: **11.5** | LOC: 33
  * *Intent:* """ Historically, setuptools would solicit and store 'extra' requirements, including those with environment markers, in separate sections. More modern...
- `unique_everseen` **(Compute Cores)** (@ `importlib_metadata-9.0.0/importlib_metadata/_itertools.py`) -> Impact: **11.2** | LOC: 16
- `discover` **(Compute Cores)** (@ `importlib_metadata-9.0.0/importlib_metadata/__init__.py`) -> Impact: **10.9** | LOC: 18
- `test_package_discovery` **(Defensive Guards)** (@ `importlib_metadata-9.0.0/tests/test_main.py`) -> Impact: **10.3** | LOC: 8
- `__init__` **(Compute Cores)** (@ `importlib_metadata-9.0.0/importlib_metadata/__init__.py`) -> Impact: **10.1** | LOC: 28
  * *Intent:* """ Calculate all of the children representing metadata. From the children in the path, calculate early all of the children that appear to represent m...
- `always_iterable` **(Defensive Guards)** (@ `importlib_metadata-9.0.0/importlib_metadata/_itertools.py`) -> Impact: **9.5** | LOC: 51
  * *Intent:* # copied from more_itertools 8.8 """If *obj* is iterable, return an iterator over its items:: >>> obj = (1, 2, 3) >>> list(always_iterable(obj)) [1, 2...
- `files` **(Type Conversions)** (@ `importlib_metadata-9.0.0/importlib_metadata/__init__.py`) -> Impact: **9.1** | LOC: 41
  * *Intent:* """Files in this distribution. :return: List of PackagePath for this distribution or None Result is `None` if the metadata file that enumerates files ...
- `_test_files` **(Stateful Encapsulated Methods)** (@ `importlib_metadata-9.0.0/tests/test_api.py`) -> Impact: **9.0** | LOC: 11
- `_repair_headers` **(Stateful Encapsulated Methods)** (@ `importlib_metadata-9.0.0/importlib_metadata/_adapters.py`) -> Impact: **7.7** | LOC: 13

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Stateful Encapsulated Methods**: n/a
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `importlib_metadata-9.0.0/importlib_metadata` | 10 | 918.82 | 18.39% | 8.31% |
| `importlib_metadata-9.0.0/tests` | 8 | 685.52 | 12.12% | 0.0% |
| `importlib_metadata-9.0.0/docs` | 2 | 42.9 | 0.0% | 0.0% |
| `importlib_metadata-9.0.0` | 3 | 27.26 | 3.07% | 45.9% |
| `importlib_metadata-9.0.0/importlib_metadata/compat` | 2 | 19.6 | 3.21% | 0.0% |
| `importlib_metadata-9.0.0/.github/workflows` | 1 | 14.28 | 8.54% | 98.76% |
| `importlib_metadata-9.0.0/tests/compat` | 2 | 14.12 | 0.0% | 0.0% |
| `importlib_metadata-9.0.0/.github` | 1 | 10.52 | 0.0% | 0.0% |
| `importlib_metadata-9.0.0/importlib_metadata.egg-info` | 4 | 4.22 | 0.0% | 0.0% |
| `importlib_metadata-9.0.0/tests/data/sources/example` | 1 | 0.02 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `importlib_metadata-9.0.0/exercises.py` -> **99.9447%** Exposure
- `importlib_metadata-9.0.0/.github/workflows/main.yml` -> **98.7639%** Exposure
- `importlib_metadata-9.0.0/importlib_metadata/__init__.py` -> **83.1117%** Exposure
- `importlib_metadata-9.0.0/conftest.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `importlib_metadata-9.0.0/importlib_metadata/_itertools.py` -> **100.0%** Exposure
- `importlib_metadata-9.0.0/importlib_metadata/_adapters.py` -> **99.9997%** Exposure
- `importlib_metadata-9.0.0/importlib_metadata/__init__.py` -> **99.9969%** Exposure
- `importlib_metadata-9.0.0/docs/conf.py` -> **99.8968%** Exposure
- `importlib_metadata-9.0.0/importlib_metadata/_context.py` -> **99.8341%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `importlib_metadata-9.0.0/tests/test_main.py` -> **38** Orphaned Functions | **0** Duplicates
- `importlib_metadata-9.0.0/tests/test_api.py` -> **34** Orphaned Functions | **2** Duplicates
- `importlib_metadata-9.0.0/importlib_metadata/__init__.py` -> **13** Orphaned Functions | **0** Duplicates
- `importlib_metadata-9.0.0/tests/test_zip.py` -> **8** Orphaned Functions | **0** Duplicates
- `importlib_metadata-9.0.0/exercises.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `101` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `importlib_metadata-9.0.0/importlib_metadata/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.824)
- **Top Global Matches:** file_cluster_12: 7.824, file_cluster_0: 8.686, file_cluster_16: 8.742
- **Magnitude:** 548.66 | **LOC:** 1210 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **31**; blast radius 78.715; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.4%)
- **Documentation Coverage:** 50.8671% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_convert_egg_info_reqs_to_simple_reqs` **(Stateful Encapsulated Methods)** (Impact: 11.5)
    * *Intent:* """ Historically, setuptools would solicit and store 'extra' requirements, including those with envi...
  * `discover` **(Compute Cores)** (Impact: 10.9)
  * `__init__` **(Compute Cores)** (Impact: 10.1)
    * *Intent:* """ Calculate all of the children representing metadata. From the children in the path, calculate ea...
  * `files` **(Type Conversions)** (Impact: 9.1)
    * *Intent:* """Files in this distribution. :return: List of PackagePath for this distribution or None Result is ...
  * `read` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 74`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 73`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 68`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 78.715
  * `Betweenness (structural):` 0.04127 | `Closeness (structural):` 0.166667
  * `Imports (Out-Degree: 8):` ._adapters, ._collections, ._compat, ._context, ._functools, ._itertools, ._meta, .compat...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/tests/test_main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.675)
- **Top Global Matches:** file_cluster_12: 7.675, file_cluster_15: 8.158, file_cluster_13: 9.016
- **Magnitude:** 209.16 | **LOC:** 492 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 19.802; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.8%), Connectivity (formerly Api Exposure) (13.3%), Complexity Load (formerly Cognitive Load) (6.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_package_discovery` **(Defensive Guards)** (Impact: 10.3)
  * `test_packages_distributions_all_module_types` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* """ Test top-level modules detected on a package without 'top-level.txt'. """
  * `test_packages_distributions_on_eggs` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """ Test old-style egg packages with a variation of 'top_level.txt', 'SOURCES.txt', and 'installed-f...
  * `import_names_from_package` **(Compute Cores)** (Impact: 4.5)
  * `test_packages_distributions_symlinked_top_level` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* """ Distribution is resolvable from a simple top-level symlink in RECORD. See #452. """
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 60`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 23`, Test Assertions `test: 68`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ._path, .fixtures, does_not_exist, importlib, importlib_metadata, pickle, pyfakefs.fake_filesystem_unittest, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/tests/test_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.121)
- **Top Global Matches:** file_cluster_15: 7.121, file_cluster_12: 8.106, file_cluster_13: 8.767
- **Magnitude:** 208.84 | **LOC:** 320 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 19.802; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.5%), Complexity Load (formerly Cognitive Load) (25.7%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 86.3014% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_files` **(Stateful Encapsulated Methods)** (Impact: 9.0)
  * `test_read_text` **(Compute Cores)** (Impact: 6.2)
  * `test_entry_points_unique_packages_normalized` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """ Entry points should only be exposed for the first package on sys.path with a given name (even wh...
  * `test_file_hash_repr` **(Compute Cores)** (Impact: 4.4)
  * `test_for_top_level` **(Compute Cores)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 45`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 40`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 6`, Test Assertions `test: 55`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .fixtures, importlib, importlib_metadata, re, textwrap, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/tests/fixtures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.054)
- **Top Global Matches:** file_cluster_15: 6.054, file_cluster_13: 6.691, file_cluster_16: 6.98
- **Magnitude:** 95.0 | **LOC:** 386 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 45.051; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (73.8%), Guard Balance (formerly Safety Score) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.4%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parameterize` **(Encapsulated Accessors)** (Impact: 3.5)
    * *Intent:* """Run test method with a series of parameters."""
  * `wrapper` **(Encapsulated Accessors)** (Impact: 3.2)
  * `setUp` **(Parameter Forwarders)** (Impact: 3.1)
  * `unicode_filename` **(Parameter Forwarders)** (Impact: 3.0)
  * `_inner` **(Encapsulated Accessors)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 33`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.051
  * `Betweenness (structural):` 0.005556 | `Closeness (structural):` 0.111111
  * `Imports (Out-Degree: 2):` ._path, .compat.py312, contextlib, copy, functools, importlib, json, pathlib...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/importlib_metadata/_itertools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.605)
- **Top Global Matches:** file_cluster_16: 6.605, file_cluster_15: 6.817, file_cluster_9: 8.889
- **Magnitude:** 91.24 | **LOC:** 172 | **CtrlFlow:** 29.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 28.166; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_values` **(Stateful Encapsulated Methods)** (Impact: 13.4)
    * *Intent:* """ Helper to yield items from the parent iterator that match *value*. Items that don't match are st...
  * `unique_everseen` **(Compute Cores)** (Impact: 11.2)
  * `always_iterable` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* # copied from more_itertools 8.8 """If *obj* is iterable, return an iterator over its items:: >>> ob...
  * `__contains__` **(Defensive Guards)** (Impact: 5.8)
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.104701
  * `Imports (Out-Degree: 0):` collections, itertools
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/importlib_metadata/_adapters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.64)
- **Top Global Matches:** file_cluster_15: 6.64, file_cluster_16: 7.133, file_cluster_10: 8.06
- **Magnitude:** 73.58 | **LOC:** 137 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 28.166; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.9%)
- **Documentation Coverage:** 84.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_repair_headers` **(Stateful Encapsulated Methods)** (Impact: 7.7)
  * `json` **(Type Conversions)** (Impact: 4.9)
    * *Intent:* """ Convert PackageMetadata to a JSON-compatible format per PEP 0566. """
  * `redent` **(Compute Cores)** (Impact: 4.5)
  * `transform` **(Compute Cores)** (Impact: 4.5)
  * `__getitem__` **(Compute Cores)** (Impact: 4.2)
    * *Intent:* """ Override parent behavior to typical dict behavior. ``email.message.Message`` will emit None valu...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.166
  * `Betweenness (structural):` 0.005556 | `Closeness (structural):` 0.104701
  * `Imports (Out-Degree: 1):` ._text, email.message, email.policy, re, textwrap
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/tests/test_zip.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.009)
- **Top Global Matches:** file_cluster_15: 8.009, file_cluster_13: 8.187, file_cluster_11: 8.957
- **Magnitude:** 67.52 | **LOC:** 98 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 19.802; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.2%), Guard Balance (formerly Safety Score) (41.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_files` **(Type Conversions)** (Impact: 3.0)
  * `test_files` **(Type Conversions)** (Impact: 3.0)
  * `test_fastpath_cache_cleared_in_forked_child` **(Annotated & Test Methods)** (Impact: 2.7)
  * `child` **(Defensive Guards)** (Impact: 2.1)
  * `test_zip_entry_points` **(Annotated & Test Methods)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .fixtures, importlib_metadata, multiprocessing, os, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/tests/_path.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.153)
- **Top Global Matches:** file_cluster_12: 7.153, file_cluster_5: 8.593, file_cluster_13: 8.987
- **Magnitude:** 61.1 | **LOC:** 118 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 44.559; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (62.5%), Guard Balance (formerly Safety Score) (58.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Compute Cores)** (Impact: 5.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 4.2)
  * `_ensure_tree_maker` **(Encapsulated Accessors)** (Impact: 2.9)
  * `write_text` **(Type Conversions)** (Impact: 2.1)
  * `write_text` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 13`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.559
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.086806
  * `Imports (Out-Degree: 0):` __future__, collections.abc, functools, pathlib, typing, typing_extensions
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/importlib_metadata/_context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.704)
- **Top Global Matches:** file_cluster_13: 6.704, file_cluster_15: 7.156, file_cluster_11: 8.319
- **Magnitude:** 45.4 | **LOC:** 119 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 28.166; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Connectivity (formerly Api Exposure) (59.1%), Guard Balance (formerly Safety Score) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__exit__` **(Defensive Guards)** (Impact: 5.5)
  * `raises` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* """ Wrap func and replace the result with the truth value of the trap (True if an exception occurred...
  * `passes` **(Parameter Forwarders)** (Impact: 2.7)
    * *Intent:* """ Wrap func and replace the result with the truth value of the trap (True if no exception). First,...
  * `wrapper` **(Annotated & Test Methods)** (Impact: 1.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.104701
  * `Imports (Out-Degree: 0):` __future__, functools, operator
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/importlib_metadata/_meta.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.793)
- **Top Global Matches:** file_cluster_5: 6.793, file_cluster_7: 9.115, file_cluster_12: 10.153
- **Magnitude:** 45.22 | **LOC:** 72 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 33.776; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.4%), Guard Balance (formerly Safety Score) (60.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Annotated & Test Methods)** (Impact: 2.1)
  * `get_all` **(Generic / Templated Code)** (Impact: 2.1)
    * *Intent:* # overload per python/importlib_metadata#435
  * `get` **(Annotated & Test Methods)** (Impact: 2.0)
    * *Intent:* # overload per python/importlib_metadata#435 @overload def get_all( self, name: str, failobj: None =...
  * `get_all` **(Generic / Templated Code)** (Impact: 2.0)
    * *Intent:* """ Return all values associated with a possibly multi-valued key. """
  * `joinpath` **(Parameter Forwarders)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.776
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.113426
  * `Imports (Out-Degree: 0):` __future__, collections.abc, os, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/importlib_metadata/_functools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.859)
- **Top Global Matches:** file_cluster_5: 6.859, file_cluster_12: 8.66, file_cluster_7: 9.511
- **Magnitude:** 38.24 | **LOC:** 137 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 65.348; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (45.0%)
- **Documentation Coverage:** 43.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `method_cache` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* # from jaraco.functools 3.3 """ Wrap lru_cache to support storing the cache data in the object insta...
  * `wrapper` **(Annotated & Test Methods)** (Impact: 4.2)
  * `pass_none` **(Annotated & Test Methods)** (Impact: 3.6)
    * *Intent:* # From jaraco.functools 3.3 """ Wrap func so it's not called if its first param is None >>> print_te...
  * `wrapper` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* # it's the first call, replace the method with a cached, bound method bound_method = types.MethodTyp...
  * `passthrough` **(Generic / Templated Code)** (Impact: 2.2)
    * *Intent:* # From jaraco.functools 4.4 """ Wrap the function to always return the first parameter. >>> passthro...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 65.348
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.140625
  * `Imports (Out-Degree: 0):` collections.abc, functools, types, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.837)
- **Top Global Matches:** file_cluster_2: 5.837, file_cluster_12: 6.316, file_cluster_17: 7.264
- **Magnitude:** 32.38 | **LOC:** 91 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 19.802; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (60.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 16`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/importlib_metadata/_text.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.009)
- **Top Global Matches:** file_cluster_13: 6.009, file_cluster_15: 6.047, file_cluster_11: 7.085
- **Magnitude:** 30.32 | **LOC:** 100 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 43.743; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.3%), Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `split` **(Parameter Forwarders)** (Impact: 2.1)
  * `in_` **(Parameter Forwarders)** (Impact: 1.9)
  * `__lt__` **(Parameter Forwarders)** (Impact: 1.8)
  * `__gt__` **(Parameter Forwarders)** (Impact: 1.8)
  * `__eq__` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.743
  * `Betweenness (structural):` 0.000794 | `Closeness (structural):` 0.084656
  * `Imports (Out-Degree: 1):` ._functools, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/importlib_metadata/_compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.972)
- **Top Global Matches:** file_cluster_15: 6.972, file_cluster_13: 7.1, file_cluster_11: 8.125
- **Magnitude:** 22.82 | **LOC:** 57 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 33.776; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (58.3%), Guard Balance (formerly Safety Score) (50.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 41.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `disable_stdlib_finder` **(Defensive Guards)** (Impact: 3.8)
    * *Intent:* """ Give the backport primacy for discovering path-based distributions by monkey-patching the stdlib...
  * `matches` **(Defensive Guards)** (Impact: 3.0)
  * `install` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* """ Class decorator for installation on sys.meta_path. Adds the backport DistributionFinder to sys.m...
  * `find_spec` **(Annotated & Test Methods)** (Impact: 1.8)
  * `pypy_partial` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """ Adjust for variable stacklevel on partial under PyPy. Workaround for #327. """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.776
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.113426
  * `Imports (Out-Degree: 0):` platform, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/tests/test_integration.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.452)
- **Top Global Matches:** file_cluster_15: 6.452, file_cluster_11: 7.734, file_cluster_13: 8.191
- **Magnitude:** 21.34 | **LOC:** 56 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 19.802; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.5%), Connectivity (formerly Api Exposure) (10.3%), Complexity Load (formerly Cognitive Load) (1.5%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__getattribute__` **(Parameter Forwarders)** (Impact: 3.7)
  * `test_finder_without_module` **(Parameter Forwarders)** (Impact: 3.6)
  * `test_package_spec_installed` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* """ Illustrate the recommended procedure to determine if a specified version of a package is install...
  * `find_module` **(Parameter Forwarders)** (Impact: 1.8)
  * `is_installed` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .fixtures, importlib_metadata, packaging.requirements, packaging.version, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/.github/workflows/main.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.576)
- **Top Global Matches:** file_cluster_11: 5.576, file_cluster_2: 6.02, file_cluster_15: 6.816
- **Magnitude:** 14.28 | **LOC:** 132 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 19.802; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.8%), Guard Balance (formerly Safety Score) (53.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (15.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Install build dependencies` **(I/O & Config Routines)** (Impact: 3.4)
  * `Run` **(Interface Declarations)** (Impact: 1.2)
  * `Install tox` **(I/O & Config Routines)** (Impact: 1.1)
  * `Run` **(I/O & Config Routines)** (Impact: 1.1)
  * `Install tox` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4, setup-python@v5, v1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.548)
- **Top Global Matches:** file_cluster_11: 6.548, file_cluster_15: 7.756, file_cluster_2: 7.87
- **Magnitude:** 13.2 | **LOC:** 30 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 19.802; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remove_importlib_metadata` **(I/O & Config Routines)** (Impact: 5.8)
    * *Intent:* """ Ensure importlib_metadata is not imported yet. Because pytest or other modules might import impo...
  * `pytest_configure` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/exercises.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.738)
- **Top Global Matches:** file_cluster_13: 5.738, file_cluster_11: 6.276, file_cluster_2: 7.933
- **Magnitude:** 13.06 | **LOC:** 48 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 19.802; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `uncached_distribution_perf` **(Annotated & Test Methods)** (Impact: 1.4)
  * `entrypoint_regexp_perf` **(Interface Declarations)** (Impact: 1.4)
  * `cached_distribution_perf` **(Annotated & Test Methods)** (Impact: 1.3)
  * `discovery_perf` **(Annotated & Test Methods)** (Impact: 1.2)
  * `entry_points_perf` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` importlib, importlib_metadata, pytest_perf.deco, re
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/tests/_context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.709)
- **Top Global Matches:** file_cluster_2: 4.709, file_cluster_17: 5.38, file_cluster_13: 5.884
- **Magnitude:** 12.04 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 19.802; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` contextlib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/importlib_metadata/diagnose.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.158)
- **Top Global Matches:** file_cluster_11: 7.158, file_cluster_15: 8.175, file_cluster_2: 8.466
- **Magnitude:** 11.98 | **LOC:** 22 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 19.802; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inspect` **(Type Conversions)** (Impact: 4.6)
  * `run` **(Interface Declarations)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .Distribution, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/importlib_metadata/_collections.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.782)
- **Top Global Matches:** file_cluster_13: 7.782, file_cluster_10: 8.496, file_cluster_15: 8.985
- **Magnitude:** 11.36 | **LOC:** 35 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 28.166; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (43.2%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__missing__` **(Parameter Forwarders)** (Impact: 1.8)
  * `parse` **(Annotated & Test Methods)** (Impact: 1.8)
  * `freeze` **(Encapsulated Accessors)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.104701
  * `Imports (Out-Degree: 0):` collections, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/.github/FUNDING.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 10.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/docs/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `importlib_metadata-9.0.0/importlib_metadata/compat/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 28.166; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.104701
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `importlib_metadata-9.0.0/tests/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.802
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `importlib_metadata-9.0.0/importlib_metadata/_text.py` (PYTHON) | Magnitude: 30.32 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Space Indentation (indent_spaces: 23), Public / Exported Surface (api: 11), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `importlib_metadata-9.0.0/importlib_metadata/_compat.py` (PYTHON) | Magnitude: 22.82 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `importlib_metadata-9.0.0/importlib_metadata/__init__.py` -> **Severity: 4.127** (Bridge: 0.0413 * Flux: 99.9969%)
- `importlib_metadata-9.0.0/importlib_metadata/_adapters.py` -> **Severity: 0.556** (Bridge: 0.0056 * Flux: 99.9997%)
- `importlib_metadata-9.0.0/importlib_metadata/_text.py` -> **Severity: 0.013** (Bridge: 0.0008 * Flux: 16.7982%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `importlib_metadata-9.0.0/importlib_metadata/__init__.py` -> **Severity: 10.725** (Embedded: 0.1667 * Error Risk: 64.3507%)
- `importlib_metadata-9.0.0/importlib_metadata/_functools.py` -> **Severity: 7.95** (Embedded: 0.1406 * Error Risk: 56.5339%)
- `importlib_metadata-9.0.0/importlib_metadata/_meta.py` -> **Severity: 6.806** (Embedded: 0.1134 * Error Risk: 60.0%)
- `importlib_metadata-9.0.0/importlib_metadata/_adapters.py` -> **Severity: 6.69** (Embedded: 0.1047 * Error Risk: 63.8945%)
- `importlib_metadata-9.0.0/importlib_metadata/_itertools.py` -> **Severity: 6.21** (Embedded: 0.1047 * Error Risk: 59.3152%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `importlib_metadata-9.0.0/tests/_path.py` -> **Severity: 4455.9** (Blast Radius: 44.559 * Doc Risk: 100.0%)
- `importlib_metadata-9.0.0/importlib_metadata/_text.py` -> **Severity: 4374.3** (Blast Radius: 43.743 * Doc Risk: 100.0%)
- `importlib_metadata-9.0.0/importlib_metadata/__init__.py` -> **Severity: 4004.004** (Blast Radius: 78.715 * Doc Risk: 50.8671%)
- `importlib_metadata-9.0.0/tests/fixtures.py` -> **Severity: 3685.992** (Blast Radius: 45.051 * Doc Risk: 81.8182%)
- `importlib_metadata-9.0.0/importlib_metadata/_meta.py` -> **Severity: 2927.254** (Blast Radius: 33.776 * Doc Risk: 86.6667%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 706 call pairs -- scoped 37.8%, unique 0.0%, ambiguous 4.7%, external 57.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 706 | 37.8% | 0.0% | 4.7% | 57.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 23 source files by call graph, 0 headers by include count, 14 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `importlib_metadata-9.0.0/importlib_metadata/__init__.py` | 8 | 89 | 119 |
| `importlib_metadata-9.0.0/importlib_metadata/_text.py` | 4 | 9 | 9 |
| `importlib_metadata-9.0.0/importlib_metadata/_meta.py` | 3 | 9 | 3 |
| `importlib_metadata-9.0.0/importlib_metadata/_adapters.py` | 1 | 1 | 3 |
| `importlib_metadata-9.0.0/importlib_metadata/_collections.py` | 1 | 2 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| test | 3 | 3 | 0 |
| does_not_exist | 1 | 1 | 0 |
| packaging | 1 | 2 | 0 |
| pyfakefs | 1 | 1 | 0 |
| pytest_perf | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |
| typing_extensions | 1 | 1 | 0 |
| zipp | 1 | 1 | 0 |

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
