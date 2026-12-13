# ARCHITECTURAL_BRIEF: pyarrow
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
- **Scope:** 279 analyzed artifact(s), 89302 LOC.
- **Load-bearing artifact:** `pyarrow-23.0.1/pyarrow/__init__.py` -- 79 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pyarrow-23.0.1/pyarrow/src/arrow/python/arrow_to_pandas.cc` -- pulls in 37 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pyarrow-23.0.1/pyarrow/tests/test_pandas.py` at magnitude 3230.32 (structural weight, not risk).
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
| Total Artifacts | 301 |
| Analyzed Artifacts (Scanned) | 279 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 89302 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5231 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.223 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 11.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.005 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 21 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 175 | 77861 | 62.7% |
| CPP | 59 | 11441 | 21.1% |
| PLAINTEXT | 43 | 0 | 15.4% |
| MARKDOWN | 2 | 0 | 0.7% |

## 4.1 SOURCE ENCODINGS
All 279 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 23%, Large Core Modules (3) 19%, Large Core Modules (2) 19%, Declarative / Non-Code 11%, Parameter Forwarders Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 233 | 83.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 46 | 16.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.patch`: 4x Excluded (Unsupported Extension: '.patch')
- `.gz`: 4x Excluded (Explicitly Denied Extension: '.gz')
- `.orc`: 4x Excluded (Unsupported Extension: '.orc')
- `.parquet`: 4x Excluded (Unsupported Extension: '.parquet')
- `no_extension`: 3x Unsupported Format (.undeterminable)
- `.feather`: 1x Excluded (Unsupported Extension: '.feather')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.8 | 22.5 | 19.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.3 | 40.9 | 51.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 20.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 18.1 | 9.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.5 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.8 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.6 | 95.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 85.6 | 0.4 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1610 | 113 | 15 | `pyarrow-23.0.1/pyarrow/tests/test_dataset.py` |
| cleanup | 2411 | 107 | 21 | `pyarrow-23.0.1/pyarrow/tests/test_io.py` |
| guards | 10565 | 169 | 87 | `pyarrow-23.0.1/pyarrow/tests/test_dataset.py` |
| danger | 1396 | 126 | 15 | `pyarrow-23.0.1/pyarrow/table.pxi` |
| concurrency | 251 | 57 | 2 | `pyarrow-23.0.1/pyarrow/tests/test_flight.py` |
| connectivity | 5275 | 163 | 54 | `pyarrow-23.0.1/pyarrow/tests/test_pandas.py` |
| io | 670 | 41 | 2 | `pyarrow-23.0.1/pyarrow/tests/test_io.py` |
| crypto | 1 | 1 | 0 | `pyarrow-23.0.1/pyarrow/_fs.pyx` |
| ipc | 61 | 13 | 0 | `pyarrow-23.0.1/pyarrow/tests/test_gdb.py` |
| time | 445 | 29 | 1 | `pyarrow-23.0.1/pyarrow/tests/test_convert_builtin.py` |
| serialization | 36 | 10 | 0 | `pyarrow-23.0.1/pyarrow/_flight.pyx` |
| regex | 19 | 9 | 0 | `pyarrow-23.0.1/pyarrow/tests/test_gdb.py` |
| events | 34 | 10 | 0 | `pyarrow-23.0.1/pyarrow/src/arrow/python/flight.cc` |
| tests | 5350 | 63 | 48 | `pyarrow-23.0.1/pyarrow/tests/test_array.py` |
| docs | 2394 | 118 | 17 | `pyarrow-23.0.1/pyarrow/types.pxi` |
| debt | 502 | 94 | 5 | `pyarrow-23.0.1/pyarrow/tensor.pxi` |
| mutation | 41206 | 180 | 379 | `pyarrow-23.0.1/pyarrow/tests/test_dataset.py` |
| dead_code | 2654 | 102 | 23 | `pyarrow-23.0.1/pyarrow/tests/test_pandas.py` |
| credential | 5 | 2 | 0 | `pyarrow-23.0.1/pyarrow/tests/test_fs.py` |
| threat | 19 | 6 | 0 | `pyarrow-23.0.1/pyarrow/tests/test_dataset.py` |
| ml_ai | 136 | 46 | 2 | `pyarrow-23.0.1/pyarrow/tests/test_table.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pyarrow-23.0.1/pyarrow/tests/test_io.py` (Hits: 191)
- `pyarrow-23.0.1/pyarrow/tests/test_csv.py` (Hits: 108)
- `pyarrow-23.0.1/pyarrow/tests/test_dataset.py` (Hits: 60)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pyarrow-23.0.1/pyarrow/__init__.py`) — 79 inbound connections
2. **table.pxi** (`pyarrow-23.0.1/pyarrow/table.pxi`) — 37 inbound connections
3. **common.h** (`pyarrow-23.0.1/pyarrow/src/arrow/python/common.h`) — 34 inbound connections
4. **visibility.h** (`pyarrow-23.0.1/pyarrow/src/arrow/python/visibility.h`) — 22 inbound connections
5. **io.pxi** (`pyarrow-23.0.1/pyarrow/io.pxi`) — 21 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **arrow_to_pandas.cc** (`pyarrow-23.0.1/pyarrow/src/arrow/python/arrow_to_pandas.cc`) — 37 outbound dependencies
2. **numpy_to_arrow.cc** (`pyarrow-23.0.1/pyarrow/src/arrow/python/numpy_to_arrow.cc`) — 37 outbound dependencies
3. **python_to_arrow.cc** (`pyarrow-23.0.1/pyarrow/src/arrow/python/python_to_arrow.cc`) — 37 outbound dependencies
4. **test_dataset.py** (`pyarrow-23.0.1/pyarrow/tests/test_dataset.py`) — 29 outbound dependencies
5. **test_csv.py** (`pyarrow-23.0.1/pyarrow/tests/test_csv.py`) — 23 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `GetPandasWriterType` **(Many-Argument Workhorses)** (@ `pyarrow-23.0.1/pyarrow/src/arrow/python/arrow_to_pandas.cc`) -> Impact: **218.5** | LOC: 170
- `__init__` **(Many-Argument Workhorses)** (@ `pyarrow-23.0.1/pyarrow/_s3fs.pyx`) -> Impact: **192.1** | LOC: 142
- `_perform_join` **(Many-Argument Workhorses)** (@ `pyarrow-23.0.1/pyarrow/acero.py`) -> Impact: **178.7** | LOC: 179
- `array` **(Many-Argument Workhorses)** (@ `pyarrow-23.0.1/pyarrow/array.pxi`) -> Impact: **162.5** | LOC: 251
- `write_dataset` **(Many-Argument Workhorses)** (@ `pyarrow-23.0.1/pyarrow/dataset.py`) -> Impact: **121.6** | LOC: 195
- `arrays` **(Many-Argument Workhorses)** (@ `pyarrow-23.0.1/pyarrow/tests/strategies.py`) -> Impact: **90.7** | LOC: 114
- `VisitSequenceGeneric` **(Many-Argument Workhorses)** (@ `pyarrow-23.0.1/pyarrow/src/arrow/python/iterators.h`) -> Impact: **87.8** | LOC: 156
  * *Intent:* // Visit the Python sequence, calling the given callable on each element. If // the callable returns a non-OK status, iteration stops and the status i...
- `Visit` **(Compute Cores)** (@ `pyarrow-23.0.1/pyarrow/src/arrow/python/inference.cc`) -> Impact: **86.6** | LOC: 69
  * *Intent:* /// \param[in] obj a Python object in the sequence /// \param[out] keep_going if sufficient information has been gathered to /// attempt to begin conv...
- `__init__` **(Many-Argument Workhorses)** (@ `pyarrow-23.0.1/pyarrow/parquet/core.py`) -> Impact: **85.0** | LOC: 91
- `GetType` **(Compute Cores)** (@ `pyarrow-23.0.1/pyarrow/src/arrow/python/inference.cc`) -> Impact: **78.4** | LOC: 97

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pyarrow-23.0.1/pyarrow/tests` | 58 | 28081.86 | 25.35% | 0.0% |
| `pyarrow-23.0.1/pyarrow` | 76 | 25642.64 | 29.96% | 29.7% |
| `pyarrow-23.0.1/pyarrow/src/arrow/python` | 61 | 6512.82 | 14.09% | 29.85% |
| `pyarrow-23.0.1/pyarrow/tests/parquet` | 14 | 3697.56 | 25.45% | 0.0% |
| `pyarrow-23.0.1/pyarrow/parquet` | 3 | 1056.76 | 19.25% | 6.39% |
| `pyarrow-23.0.1/pyarrow/interchange` | 5 | 746.62 | 27.29% | 5.69% |
| `pyarrow-23.0.1/pyarrow/tests/interchange` | 3 | 432.12 | 18.35% | 0.0% |
| `pyarrow-23.0.1/pyarrow/includes` | 15 | 431.72 | 0.43% | 41.44% |
| `pyarrow-23.0.1` | 6 | 342.08 | 6.92% | 8.88% |
| `pyarrow-23.0.1/cmake_modules` | 34 | 190.36 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pyarrow-23.0.1/pyarrow/_fs.pxd` -> **100.0%** Exposure
- `pyarrow-23.0.1/pyarrow/builder.pxi` -> **100.0%** Exposure
- `pyarrow-23.0.1/pyarrow/memory.pxi` -> **100.0%** Exposure
- `pyarrow-23.0.1/pyarrow/tensor.pxi` -> **100.0%** Exposure
- `pyarrow-23.0.1/pyarrow/src/arrow/python/flight.cc` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pyarrow-23.0.1/pyarrow/_azurefs.pyx` -> **100.0%** Exposure
- `pyarrow-23.0.1/pyarrow/_gcsfs.pyx` -> **100.0%** Exposure
- `pyarrow-23.0.1/pyarrow/_substrait.pyx` -> **100.0%** Exposure
- `pyarrow-23.0.1/pyarrow/acero.py` -> **100.0%** Exposure
- `pyarrow-23.0.1/pyarrow/compute.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pyarrow-23.0.1/pyarrow/tests/test_pandas.py` -> **279** Orphaned Functions | **2** Duplicates
- `pyarrow-23.0.1/pyarrow/tests/test_array.py` -> **186** Orphaned Functions | **5** Duplicates
- `pyarrow-23.0.1/pyarrow/tests/test_dataset.py` -> **179** Orphaned Functions | **0** Duplicates
- `pyarrow-23.0.1/pyarrow/tests/test_compute.py` -> **150** Orphaned Functions | **6** Duplicates
- `pyarrow-23.0.1/pyarrow/tests/test_table.py` -> **149** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `pyarrow-23.0.1/pyarrow/tests/test_fs.py` -> **85.6275%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1458` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pyarrow-23.0.1/pyarrow/tests/test_pandas.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.716)
- **Top Global Matches:** file_cluster_15: 7.716, file_cluster_12: 7.773, file_cluster_16: 8.763
- **Magnitude:** 3230.32 | **LOC:** 5320 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.9%), Concurrency Surface (formerly Concurrency) (13.5%)
- **Documentation Coverage:** 99.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_pandas_roundtrip` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `_check_array_roundtrip` **(Stateful Encapsulated Methods)** (Impact: 16.8)
  * `check` **(Defensive Guards)** (Impact: 14.9)
  * `test_from_numpy_large` **(Defensive Guards)** (Impact: 14.0)
    * *Intent:* # Exercise rechunking + nulls target_size = 3 * 1024**3 # 4GB dt = np.dtype([('x', np.float64), ('y'...
  * `test_dictionary_with_pandas` **(I/O & Config Routines)** (Impact: 13.5)
    * *Intent:* # ---------------------------------------------------------------------- # DictionaryArray tests
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 258 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 1907
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 994`, Calls & Signatures With Arguments `args: 311`, Function Declarations `func_start: 311`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 1391`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 279`
* *Architecture:* Public / Exported Surface `api: 299`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 381`, Documentation Blocks `doc: 11`, Test Assertions `test: 394`, Resource Cleanup (close/free/dispose) `cleanup: 71`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` .pandas_examples, collections, datetime, decimal, gc, hypothesis, hypothesis.strategies, json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/tests/test_dataset.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.812)
- **Top Global Matches:** file_cluster_12: 8.812, file_cluster_15: 9.039, file_cluster_16: 9.423
- **Magnitude:** 3186.22 | **LOC:** 5942 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.2%), Concurrency Surface (formerly Concurrency) (17.3%)
- **Documentation Coverage:** 97.5391% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_partition_discovery` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `test_partitioning` **(Defensive Guards)** (Impact: 14.5)
  * `test_make_fragment_with_size` **(Compute Cores)** (Impact: 14.0)
    * *Intent:* """ Test passing file_size to make_fragment. Not all FS implementations make use of the file size (b...
  * `test_dataset_filter` **(Defensive Guards)** (Impact: 12.5)
  * `multisourcefs` **(Compute Cores)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 280 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 1922
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 1196`, Calls & Signatures With Arguments `args: 248`, Function Declarations `func_start: 236`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 1362`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 179`
* *Architecture:* File & Network I/O `io: 60`, Public / Exported Surface `api: 212`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 685`, Documentation Blocks `doc: 6`, Test Assertions `test: 453`, Resource Cleanup (close/free/dispose) `cleanup: 142`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 22):` .test_fs, contextlib, datetime, itertools, numpy, os, pandas, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/tests/test_compute.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.751)
- **Top Global Matches:** file_cluster_15: 7.751, file_cluster_12: 7.964, file_cluster_13: 8.594
- **Magnitude:** 2496.6 | **LOC:** 4102 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.3%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 96.5616% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_partition_nth` **(Defensive Guards)** (Impact: 39.0)
  * `test_list_slice_output_fixed` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `test_cumulative_max` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* # Exact tests (e.g., integral types) start_int = int(start) starts = [None, start_int, pa.scalar(sta...
  * `test_cumulative_min` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* # Exact tests (e.g., integral types) start_int = int(start) starts = [None, start_int, pa.scalar(sta...
  * `test_cumulative_sum` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* # Exact tests (e.g., integral types) start_int = int(start) starts = [None, start_int, pa.scalar(sta...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 275 instances
* *State Mutation (weighted view):* 1558
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 1076`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 171`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 1008`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 150`
* *Architecture:* Public / Exported Surface `api: 168`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 581`, Documentation Blocks `doc: 6`, Test Assertions `test: 312`, Resource Cleanup (close/free/dispose) `cleanup: 84`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` collections, datetime, decimal, functools, inspect, itertools, math, numpy...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/table.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.037)
- **Top Global Matches:** file_cluster_12: 7.037, file_cluster_15: 8.047, file_cluster_16: 8.168
- **Magnitude:** 2021.4 | **LOC:** 6628 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **4**; blast radius 24.064; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%), Debt Markers (formerly Tech Debt) (54.6%)
- **Documentation Coverage:** 20.5387% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `table` **(Many-Argument Workhorses)** (Impact: 59.4)
    * *Intent:* """ Create a pyarrow.Table from a Python data structure or sequence of arrays. Parameters ----------...
  * `record_batch` **(Many-Argument Workhorses)** (Impact: 49.0)
    * *Intent:* """ Create a pyarrow.RecordBatch from another Python data structure or sequence of arrays. Parameter...
  * `_schema_from_arrays` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `_from_pylist` **(Many-Argument Workhorses)** (Impact: 28.7)
    * *Intent:* """ Construct a Table/RecordBatch from list of rows / dictionaries. Parameters ---------- cls : Clas...
  * `aggregate` **(Many-Argument Workhorses)** (Impact: 26.6)
    * *Intent:* """ Perform an aggregation over the grouped columns of the table. Parameters ---------- aggregations...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 209 instances
* *State Mutation (weighted view):* 711
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 257`, Structural Keywords (return/def/void/export) `structural_boundaries: 465`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 178`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 293`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 118`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 137`, Resource Cleanup (close/free/dispose) `cleanup: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.064
  * `Betweenness (structural):` 0.012203 | `Closeness (structural):` 0.170181
  * `Imports (Out-Degree: 5):` cython, pyarrow.interchange.dataframe, pyarrow.pandas_compat, warnings
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/array.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.277)
- **Top Global Matches:** file_cluster_15: 8.277, file_cluster_16: 8.799, file_cluster_12: 9.165
- **Magnitude:** 2005.62 | **LOC:** 5033 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **5**; blast radius 10.773; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (88.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.7%)
- **Documentation Coverage:** 27.5093% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `array` **(Many-Argument Workhorses)** (Impact: 162.5)
  * `from_arrays` **(Many-Argument Workhorses)** (Impact: 70.6)
  * `from_arrays` **(Many-Argument Workhorses)** (Impact: 34.7)
  * `_array_like_to_pandas` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `from_buffers` **(Many-Argument Workhorses)** (Impact: 24.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 223 instances
* *State Mutation (weighted view):* 737
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 273`, Structural Keywords (return/def/void/export) `structural_boundaries: 625`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 159`, Class / Struct Declarations `class_start: 54`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 291`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 111`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 173`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.773
  * `Betweenness (structural):` 0.00066 | `Closeness (structural):` 0.104687
  * `Imports (Out-Degree: 3):` collections.abc, cython, os, pyarrow.pandas_compat, warnings
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/tests/test_array.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.222)
- **Top Global Matches:** file_cluster_15: 9.222, file_cluster_13: 9.36, file_cluster_12: 9.379
- **Magnitude:** 1950.64 | **LOC:** 4401 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.4%), Complexity Load (formerly Cognitive Load) (37.9%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_numpy_binary_overflow_to_chunked` **(Defensive Guards)** (Impact: 20.7)
    * *Intent:* # ARROW-3762, ARROW-5966, GH-35289 # 2^31 + 1 bytes values = [b'x'] unicode_values = ['x'] # Make 10...
  * `_check_cast_case` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `test_array_pickle_protocol5` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* # Test zero-copy pickling with protocol 5 (PEP 574) array = pa.array(data, type=typ) addresses = [bu...
  * `test_map_from_arrays` **(I/O & Config Routines)** (Impact: 7.9)
  * `test_array_from_scalar` **(I/O & Config Routines)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 103 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 1339`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 932`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 186`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 197`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 573`, Test Assertions `test: 462`, Resource Cleanup (close/free/dispose) `cleanup: 164`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections.abc, datetime, dateutil.relativedelta, decimal, gc, hypothesis, hypothesis.strategies, itertools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/_dataset.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.588)
- **Top Global Matches:** file_cluster_15: 6.588, file_cluster_16: 7.533, file_cluster_13: 7.686
- **Magnitude:** 1746.68 | **LOC:** 4229 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 3.468; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (66.5%), Guard Balance (formerly Safety Score) (64.4%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 69.3498% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_populate_builder` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `from_batches` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `_filesystemdataset_write` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `__init__` **(Defensive Guards)** (Impact: 25.9)
  * `discover` **(Many-Argument Workhorses)** (Impact: 25.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 176 instances
* *State Mutation (weighted view):* 660
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 413`, Calls & Signatures With Arguments `args: 208`, Function Declarations `func_start: 208`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 308`, Duplicated Logic `duplicate_logic: 24`
* *Architecture:* Public / Exported Surface `api: 103`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 97`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.001611 | `Closeness (structural):` 0.048633
  * `Imports (Out-Degree: 9):` codecs, collections, pyarrow, pyarrow._compute, pyarrow._dataset_orc, pyarrow._dataset_parquet, pyarrow.lib, pyarrow.substrait...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/src/arrow/python/arrow_to_pandas.cc` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.503)
- **Top Global Matches:** file_cluster_15: 8.503, file_cluster_4: 9.163, file_cluster_16: 9.931
- **Magnitude:** 1693.82 | **LOC:** 2660 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **37**; blast radius 1.589; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Complexity Load (formerly Cognitive Load) (80.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.0%)
- **Documentation Coverage:** 98.6395% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GetPandasWriterType` **(Many-Argument Workhorses)** (Impact: 218.5)
  * `ListTypeSupported` **(Compute Cores)** (Impact: 57.7)
  * `MakeWriter` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `ConvertListsLike` **(Many-Argument Workhorses)** (Impact: 31.9)
  * `ConvertChunkedArrayToPandas` **(Many-Argument Workhorses)** (Impact: 30.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 162 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 532
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 389`, Structural Keywords (return/def/void/export) `structural_boundaries: 509`, Calls & Signatures With Arguments `args: 323`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 208`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Documentation Blocks `doc: 7`, Locks & Synchronization `sync_locks: 18`, Immutability (const/readonly/final) `immutability_locks: 213`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.589
  * `Betweenness (structural):` 8.9e-05 | `Closeness (structural):` 0.003597
  * `Imports (Out-Degree: 18):` array.h, buffer.h, api.h, datum.h, arrow_to_pandas.h, arrow_to_python_internal.h, common.h, datetime.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/types.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.708)
- **Top Global Matches:** file_cluster_12: 6.708, file_cluster_15: 7.077, file_cluster_16: 8.354
- **Magnitude:** 1642.4 | **LOC:** 6104 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 14.611; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (98.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.1%)
- **Documentation Coverage:** 31.4928% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `field` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* # ----------------------------------------------------------- # Type factory functions """ Create a ...
  * `union` **(Many-Argument Workhorses)** (Impact: 19.9)
    * *Intent:* """ Create UnionType from child fields. A union is a nested type where each logical value is taken f...
  * `fixed_shape_tensor` **(Many-Argument Workhorses)** (Impact: 18.4)
    * *Intent:* """ Create instance of fixed shape tensor extension type with shape and optional names of tensor dim...
  * `schema` **(Many-Argument Workhorses)** (Impact: 18.4)
    * *Intent:* """ Construct pyarrow.Schema from collection of fields. Parameters ---------- fields : iterable of F...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 101 instances
* *State Mutation (weighted view):* 403
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 771`, Calls & Signatures With Arguments `args: 315`, Function Declarations `func_start: 315`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 201`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 30`
* *Architecture:* Public / Exported Surface `api: 156`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 217`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.611
  * `Betweenness (structural):` 0.000822 | `Closeness (structural):` 0.125169
  * `Imports (Out-Degree: 2):` atexit, collections.abc, cython, json, pickle, pyarrow.pandas_compat, re, sys...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/tests/test_table.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.41)
- **Top Global Matches:** file_cluster_12: 8.41, file_cluster_15: 8.578, file_cluster_11: 8.585
- **Magnitude:** 1581.78 | **LOC:** 4067 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.0%), Complexity Load (formerly Cognitive Load) (31.9%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 98.8338% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_table_non_cpu` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `test_recordbatch_non_cpu` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `test_table_group_by` **(I/O & Config Routines)** (Impact: 13.7)
  * `test_chunked_array_equals` **(Defensive Guards)** (Impact: 11.3)
  * `test_table_basics` **(Defensive Guards)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 874
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 1098`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 746`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 149`
* *Architecture:* Public / Exported Surface `api: 171`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 496`, Documentation Blocks `doc: 2`, Test Assertions `test: 403`, Resource Cleanup (close/free/dispose) `cleanup: 181`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` collections, collections.abc, numpy, pandas, pandas.testing, pyarrow, pyarrow.compute, pyarrow.interchange...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/tests/test_flight.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.463)
- **Top Global Matches:** file_cluster_15: 7.463, file_cluster_12: 7.475, file_cluster_11: 8.196
- **Magnitude:** 1567.84 | **LOC:** 2790 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (70.9%), Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (19.5%)
- **Documentation Coverage:** 62.9243% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exchange_echo` **(Defensive Guards)** (Impact: 21.0)
    * *Intent:* """Run a simple echo server."""
  * `do_exchange` **(Defensive Guards)** (Impact: 17.9)
  * `do_put` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `start_call` **(Compute Cores)** (Impact: 15.2)
  * `do_action` **(Compute Cores)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 100 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 604
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 878`, Calls & Signatures With Arguments `args: 225`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 51`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 404`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 82`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 230`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 214`, Documentation Blocks `doc: 115`, Test Assertions `test: 166`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 173`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` ast, base64, datetime, itertools, json, numpy, os, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/_flight.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.797)
- **Top Global Matches:** file_cluster_15: 6.797, file_cluster_12: 7.938, file_cluster_13: 8.222
- **Magnitude:** 1528.02 | **LOC:** 3296 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 2.719; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (71.4%), Connectivity (formerly Api Exposure) (65.1%), Guard Balance (formerly Safety Score) (57.4%)
- **Documentation Coverage:** 42.4479% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 48.6)
  * `init` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.2)
    * *Intent:* """Create a FlightEndpoint from a ticket and list of locations. Parameters ---------- ticket : Ticke...
  * `_data_stream_next` **(Defensive Guards)** (Impact: 32.1)
    * *Intent:* """Callback for implementing FlightDataStream in Python."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 114 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 460
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 562`, Calls & Signatures With Arguments `args: 226`, Function Declarations `func_start: 226`, Class / Struct Declarations `class_start: 55`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 232`, TODO / Stub Markers `planned_debt: 10`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* Public / Exported Surface `api: 134`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 90`, Documentation Blocks `doc: 190`, Locks & Synchronization `sync_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 49`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.719
  * `Betweenness (structural):` 0.000214 | `Closeness (structural):` 0.010791
  * `Imports (Out-Degree: 1):` asyncio, collections, enum, pyarrow.ipc, pyarrow.lib, re, time, warnings...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/io.pxi` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.545)
- **Top Global Matches:** file_cluster_15: 6.545, file_cluster_12: 7.531, file_cluster_16: 7.621
- **Magnitude:** 1425.58 | **LOC:** 2913 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **10**; blast radius 21.737; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (80.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 51.145% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__cinit__` **(Defensive Guards)** (Impact: 34.5)
  * `download` **(Many-Argument Workhorses)** (Impact: 32.9)
    * *Intent:* """ Read this file completely to a local path or destination stream. This method first seeks to the ...
  * `output_stream` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* """ Create an Arrow output stream. Parameters ---------- source : str, Path, buffer, file-like objec...
  * `input_stream` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* """ Create an Arrow input stream. Parameters ---------- source : str, Path, buffer, or file-like obj...
  * `upload` **(Many-Argument Workhorses)** (Impact: 24.9)
    * *Intent:* """ Write from a source stream to this file. Parameters ---------- stream : file-like object Source ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 154 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 568
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 347`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 155`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 260`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 107`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 87`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.737
  * `Betweenness (structural):` 0.001337 | `Closeness (structural):` 0.184468
  * `Imports (Out-Degree: 2):` codecs, io, pickle, pyarrow.util, queue, re, sys, threading...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/pandas_compat.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.674)
- **Top Global Matches:** file_cluster_4: 9.674, file_cluster_6: 11.004, file_cluster_12: 13.278
- **Magnitude:** 1371.14 | **LOC:** 1296 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **17**; blast radius 18.647; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.5%)
- **Documentation Coverage:** 74.1379% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dataframe_to_arrays` **(Many-Argument Workhorses)** (Impact: 73.7)
  * `_get_extension_dtypes` **(Many-Argument Workhorses)** (Impact: 70.2)
    * *Intent:* """ Based on the stored column pandas metadata and the extension types in the arrow schema, infer wh...
  * `construct_metadata` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `_reconstruct_columns_from_metadata` **(Many-Argument Workhorses)** (Impact: 37.2)
    * *Intent:* """Construct a pandas MultiIndex from `columns` and column index metadata in `column_indexes`. Param...
  * `_add_any_metadata` **(Many-Argument Workhorses)** (Impact: 34.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 239 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 746
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 268`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.647
  * `Betweenness (structural):` 0.002186 | `Closeness (structural):` 0.125625
  * `Imports (Out-Degree: 4):` ast, collections.abc, concurrent, concurrent.futures.thread, copy, decimal, itertools, json...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/_compute.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.762)
- **Top Global Matches:** file_cluster_16: 6.762, file_cluster_15: 6.877, file_cluster_12: 7.859
- **Magnitude:** 1294.18 | **LOC:** 3480 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 4.967; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (48.8%)
- **Documentation Coverage:** 77.7439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_register_user_defined_function` **(Many-Argument Workhorses)** (Impact: 35.6)
  * `_set_options` **(Stateful Encapsulated Methods)** (Impact: 22.0)
  * `_pack_compute_args` **(Defensive Guards)** (Impact: 19.0)
  * `unwrap_round_temporal_unit` **(Compute Cores)** (Impact: 18.2)
  * `cast` **(Many-Argument Workhorses)** (Impact: 17.3)
    * *Intent:* """ Explicitly set or change the expression's data type. This creates a new expression equivalent to...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 90 instances
* *State Mutation (weighted view):* 339
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 506`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 244`, Class / Struct Declarations `class_start: 129`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 159`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 123`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 97`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.967
  * `Betweenness (structural):` 0.00325 | `Closeness (structural):` 0.073504
  * `Imports (Out-Degree: 4):` collections, inspect, numpy, pyarrow.lib, pyarrow.substrait, pyarrow.util, sys, warnings
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/tests/test_convert_builtin.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.381)
- **Top Global Matches:** file_cluster_13: 8.381, file_cluster_12: 8.539, file_cluster_15: 8.548
- **Magnitude:** 1229.2 | **LOC:** 2624 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.4%), Complexity Load (formerly Cognitive Load) (36.6%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 99.3151% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sequence_timestamp_with_timezone` **(Defensive Guards)** (Impact: 18.8)
  * `test_sequence_numpy_double` **(Defensive Guards)** (Impact: 16.7)
  * `test_sequence_time_with_timezone` **(Defensive Guards)** (Impact: 12.8)
  * `expected_datetime_value` **(Compute Cores)** (Impact: 9.3)
  * `test_pyarrow_ignore_timezone_environment_variable` **(Defensive Guards)** (Impact: 8.3)
    * *Intent:* # note that any non-empty value will evaluate to true pytest.importorskip("pytz") import pytz monkey...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 655
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 983`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 149`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 499`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 132`
* *Architecture:* Public / Exported Surface `api: 145`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 456`, Documentation Blocks `doc: 1`, Test Assertions `test: 284`, Resource Cleanup (close/free/dispose) `cleanup: 59`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` collections, datetime, decimal, gc, hypothesis, itertools, math, numpy...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/tests/test_csv.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.037)
- **Top Global Matches:** file_cluster_15: 7.037, file_cluster_11: 7.938, file_cluster_12: 8.066
- **Magnitude:** 1132.26 | **LOC:** 2068 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.0%), Concurrency Surface (formerly Concurrency) (29.3%)
- **Documentation Coverage:** 93.2039% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cancellation` **(Defensive Guards)** (Impact: 13.1)
  * `make_random_csv` **(Many-Argument Workhorses)** (Impact: 12.0)
  * `test_skip_rows_after_names` **(Defensive Guards)** (Impact: 10.9)
  * `check_options_class` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* """ Check setting and getting attributes of an *Options class. """
  * `test_row_number_offset_in_errors` **(I/O & Config Routines)** (Impact: 9.4)
    * *Intent:* # Row numbers are only correctly counted in serial reads def format_msg(msg_format, row, *args): if ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 66 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 642
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 446`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 510`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* File & Network I/O `io: 108`, Public / Exported Surface `api: 110`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 216`, Documentation Blocks `doc: 6`, Test Assertions `test: 131`, Resource Cleanup (close/free/dispose) `cleanup: 65`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` abc, bz2, datetime, decimal, gc, gzip, io, itertools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/tests/test_io.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.954)
- **Top Global Matches:** file_cluster_15: 8.954, file_cluster_13: 9.161, file_cluster_11: 9.332
- **Magnitude:** 1085.14 | **LOC:** 2213 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 1.698; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.0%), Guard Balance (formerly Safety Score) (34.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_compression_level` **(Defensive Guards)** (Impact: 13.7)
  * `test_python_file_get_stream` **(Defensive Guards)** (Impact: 8.9)
  * `check_large_seeks` **(Defensive Guards)** (Impact: 8.0)
  * `check_transcoding` **(Defensive Guards)** (Impact: 7.4)
  * `test_memory_map_writer` **(Defensive Guards)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 567
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 840`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 411`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 191`, Public / Exported Surface `api: 139`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 423`, Test Assertions `test: 229`, Resource Cleanup (close/free/dispose) `cleanup: 186`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.698
  * `Betweenness (structural):` 0.000242 | `Closeness (structural):` 0.004796
  * `Imports (Out-Degree: 7):` bz2, contextlib, gc, gzip, io, itertools, math, numpy...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/_parquet.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.24)
- **Top Global Matches:** file_cluster_15: 7.24, file_cluster_12: 7.995, file_cluster_13: 8.259
- **Magnitude:** 1074.46 | **LOC:** 2422 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 2.993; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (79.2%), Connectivity (formerly Api Exposure) (63.4%)
- **Documentation Coverage:** 33.7748% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Many-Argument Workhorses)** (Impact: 73.3)
  * `from_ordering` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* """ Create a tuple of SortingColumn objects from the same arguments as :class:`pyarrow.compute.SortO...
  * `iter_batches` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `to_ordering` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* """ Convert a tuple of SortingColumn objects to the same format as :class:`pyarrow.compute.SortOptio...
  * `__cinit__` **(Many-Argument Workhorses)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 274
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 217`, Structural Keywords (return/def/void/export) `structural_boundaries: 422`, Calls & Signatures With Arguments `args: 179`, Function Declarations `func_start: 179`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 120`, Duplicated Logic `duplicate_logic: 22`
* *Architecture:* Public / Exported Surface `api: 115`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 113`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.993
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.037864
  * `Imports (Out-Degree: 0):` collections.abc, pyarrow.lib, textwrap, warnings
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/parquet/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.075)
- **Top Global Matches:** file_cluster_12: 7.075, file_cluster_15: 7.587, file_cluster_16: 7.587
- **Magnitude:** 1033.64 | **LOC:** 2455 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **13**; blast radius 7.603; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.9%), Complexity Load (formerly Cognitive Load) (57.7%)
- **Documentation Coverage:** 57.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 85.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 51.6)
  * `write_to_dataset` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `read` **(Many-Argument Workhorses)** (Impact: 37.5)
    * *Intent:* """ Read (multiple) Parquet files as a single pyarrow.Table. Parameters ---------- columns : List[st...
  * `read_table` **(Many-Argument Workhorses)** (Impact: 36.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 120 instances
* *State Mutation (weighted view):* 396
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 40`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.603
  * `Betweenness (structural):` 0.00281 | `Closeness (structural):` 0.056459
  * `Imports (Out-Degree: 8):` collections, contextlib, functools, inspect, json, operator, os, pyarrow...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/tests/test_extension_type.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.249)
- **Top Global Matches:** file_cluster_15: 8.249, file_cluster_13: 8.881, file_cluster_11: 9.039
- **Magnitude:** 957.62 | **LOC:** 1970 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 1.722; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (67.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.4%), Guard Balance (formerly Safety Score) (37.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ext_scalar_from_array` **(Defensive Guards)** (Impact: 14.8)
  * `test_ext_type_as_py` **(Defensive Guards)** (Impact: 8.5)
  * `test_extension_to_pandas_storage_type` **(Defensive Guards)** (Impact: 8.0)
  * `test_tensor_array_from_numpy` **(Defensive Guards)** (Impact: 7.3)
  * `__eq__` **(Defensive Guards)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 40 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 531
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 747`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 122`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 451`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 15`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 97`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 386`, Documentation Blocks `doc: 1`, Test Assertions `test: 130`, Resource Cleanup (close/free/dispose) `cleanup: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.722
  * `Betweenness (structural):` 0.000182 | `Closeness (structural):` 0.003597
  * `Imports (Out-Degree: 12):` .test_cython, base64, contextlib, extensions, numpy, numpy.lib.stride_tricks, os, pandas...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/tests/test_fs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.172)
- **Top Global Matches:** file_cluster_15: 8.172, file_cluster_12: 8.75, file_cluster_13: 9.051
- **Magnitude:** 894.24 | **LOC:** 2257 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 1.562; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (85.6%), Connectivity (formerly Api Exposure) (68.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_file_info_with_selector` **(Defensive Guards)** (Impact: 23.5)
  * `get_file_info` **(Compute Cores)** (Impact: 12.9)
  * `test_get_file_info` **(Defensive Guards)** (Impact: 11.5)
  * `test_open_output_stream_metadata` **(Defensive Guards)** (Impact: 9.7)
  * `test_open_append_stream` **(Many-Argument Workhorses)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 32 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 381
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 725`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 317`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 113`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 379`, Test Assertions `test: 218`, Resource Cleanup (close/free/dispose) `cleanup: 123`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.562
  * `Betweenness (structural):` 4.1e-05 | `Closeness (structural):` 0.003597
  * `Imports (Out-Degree: 7):` datetime, fsspec.implementations.local, fsspec.implementations.memory, gzip, huggingface_hub, os, pathlib, pyarrow...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyarrow-23.0.1/pyarrow/tests/test_ipc.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.99)
- **Top Global Matches:** file_cluster_15: 7.99, file_cluster_12: 8.249, file_cluster_13: 8.492
- **Magnitude:** 844.02 | **LOC:** 1432 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%), Complexity Load (formerly Cognitive Load) (42.3%), Concurrency Surface (formerly Concurrency) (25.4%)
- **Documentation Coverage:** 98.8506% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dictionary_delta` **(Defensive Guards)** (Impact: 19.2)
  * `write_batches` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `check_ipc_options_repr` **(Defensive Guards)** (Impact: 11.2)
  * `test_batches_with_custom_metadata_roundtrip` **(Defensive Guards)** (Impact: 10.2)
  * `write_batches` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 61 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 459
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 337`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 62`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 89`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 176`, Documentation Blocks `doc: 1`, Test Assertions `test: 129`, Resource Cleanup (close/free/dispose) `cleanup: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` collections, datetime, io, numpy, pandas, pandas.testing, pathlib, pyarrow...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/tests/parquet/test_dataset.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.47)
- **Top Global Matches:** file_cluster_12: 7.47, file_cluster_13: 8.27, file_cluster_15: 8.714
- **Magnitude:** 770.52 | **LOC:** 1336 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.0%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 96.6102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_write_to_dataset_with_partitions` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `_generate_partition_directories` **(Stateful Encapsulated Methods)** (Impact: 13.4)
    * *Intent:* # partition_spec : list of lists, e.g. [['foo', [0, 1, 2], # ['bar', ['a', 'b', 'c']] # part_table :...
  * `_test_write_to_dataset_no_partitions` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `_visit_level` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `test_read_multiple_files` **(Defensive Guards)** (Impact: 8.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 484
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 328`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* File & Network I/O `io: 53`, Public / Exported Surface `api: 52`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 1`, Test Assertions `test: 111`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` datetime, inspect, numpy, os, pandas, pandas.testing, pathlib, pyarrow...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyarrow-23.0.1/pyarrow/_csv.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.898)
- **Top Global Matches:** file_cluster_15: 6.898, file_cluster_13: 6.961, file_cluster_16: 8.131
- **Magnitude:** 764.06 | **LOC:** 1559 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.722; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (80.0%), Connectivity (formerly Api Exposure) (63.4%), Guard Balance (formerly Safety Score) (63.4%)
- **Documentation Coverage:** 62.4309% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 55.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `equals` **(Compute Cores)** (Impact: 23.9)
    * *Intent:* """ Parameters ---------- other : pyarrow.csv.ConvertOptions Returns ------- bool """
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 88`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 74`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 45`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.722
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003597
  * `Imports (Out-Degree: 0):` collections, collections.abc, pyarrow.lib
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `pyarrow-23.0.1/pyarrow/src/arrow/python/parquet_encryption.cc` (CPP) | Magnitude: 23.48 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Immutability (const/readonly/final) (immutability_locks: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Function Declarations (func_start: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pyarrow-23.0.1/pyarrow/src/arrow/python/ipc.cc` (CPP) | Magnitude: 45.64 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Pointers & Addressing (pointers: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Defensive Checks (assert/try/guards) (safety: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pyarrow-23.0.1/pyarrow/tests/test_udf.py` (PYTHON) | Magnitude: 526.42 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 533), Variable Declarations (core_var_decl: 211), snake_case Names (design_snake_case: 211), Structural Keywords (return/def/void/export) (structural_boundaries: 202)
- `pyarrow-23.0.1/pyarrow/tests/test_jvm.py` (PYTHON) | Magnitude: 173.56 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 289), State Mutation (state_mutation: 68), Variable Declarations (core_var_decl: 66), snake_case Names (design_snake_case: 65)
- `pyarrow-23.0.1/pyarrow/tests/parquet/test_data_types.py` (PYTHON) | Magnitude: 430.88 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 344), Variable Declarations (core_var_decl: 200), snake_case Names (design_snake_case: 200), State Mutation (state_mutation: 166)
- `pyarrow-23.0.1/pyarrow/tests/test_table.py` (PYTHON) | Magnitude: 1581.78 | Delta: **0.168** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2647), Structural Keywords (return/def/void/export) (structural_boundaries: 1098), Variable Declarations (core_var_decl: 1029), snake_case Names (design_snake_case: 1024)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pyarrow-23.0.1/pyarrow/tests/test_cffi.py` (PYTHON) | Magnitude: 322.96 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 464), Structural Keywords (return/def/void/export) (structural_boundaries: 231), Variable Declarations (core_var_decl: 172), snake_case Names (design_snake_case: 172)
- `pyarrow-23.0.1/pyarrow/tests/parquet/test_basic.py` (PYTHON) | Magnitude: 409.86 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 546), Variable Declarations (core_var_decl: 337), snake_case Names (design_snake_case: 333), Structural Keywords (return/def/void/export) (structural_boundaries: 185)
- `pyarrow-23.0.1/pyarrow/orc.py` (PYTHON) | Magnitude: 157.98 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Variable Declarations (core_var_decl: 64), snake_case Names (design_snake_case: 64)
- `pyarrow-23.0.1/pyarrow/tests/test_convert_builtin.py` (PYTHON) | Magnitude: 1229.2 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1687), Structural Keywords (return/def/void/export) (structural_boundaries: 983), Variable Declarations (core_var_decl: 600), snake_case Names (design_snake_case: 597)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pyarrow-23.0.1/pyarrow/tests/test_flight.py` (PYTHON) | Magnitude: 1567.84 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1846), Structural Keywords (return/def/void/export) (structural_boundaries: 878), Variable Declarations (core_var_decl: 488), snake_case Names (design_snake_case: 469)
- `pyarrow-23.0.1/pyarrow/_orc.pyx` (PYTHON) | Magnitude: 204.12 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 321), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Variable Declarations (core_var_decl: 62), snake_case Names (design_snake_case: 62)
- `pyarrow-23.0.1/pyarrow/memory.pxi` (PYTHON) | Magnitude: 72.3 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Calls & Signatures With Arguments (args: 24), Function Declarations (func_start: 24)
- `pyarrow-23.0.1/pyarrow/tests/test_builder.py` (PYTHON) | Magnitude: 36.94 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 33), State Mutation (state_mutation: 23), Defensive Checks (assert/try/guards) (safety: 21)
- `pyarrow-23.0.1/pyarrow/src/arrow/python/python_test.cc` (CPP) | Magnitude: 119.42 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 606), Test Assertions (test: 167), Variable Declarations (core_var_decl: 93), snake_case Names (design_snake_case: 93)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pyarrow-23.0.1/pyarrow/_compute.pyx` (PYTHON) | Magnitude: 1294.18 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1292), Structural Keywords (return/def/void/export) (structural_boundaries: 506), Calls & Signatures With Arguments (args: 245), Function Declarations (func_start: 244)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pyarrow-23.0.1/pyarrow/includes/common.pxd` (PYTHON) | Magnitude: 6.94 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Unreferenced Definitions (unreferenced_by_name: 4), Calls & Signatures With Arguments (args: 2)
- `pyarrow-23.0.1/pyarrow/src/arrow/python/python_test.h` (CPP) | Magnitude: 15.36 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 2), Class / Struct Declarations (class_start: 1)
- `pyarrow-23.0.1/pyarrow/includes/libparquet.pxd` (PYTHON) | Magnitude: 31.88 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 486), Bitwise Operations (bitwise_ops: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Unreferenced Definitions (unreferenced_by_name: 15)
- `pyarrow-23.0.1/pyarrow/tests/bound_function_visit_strings.pyx` (PYTHON) | Magnitude: 11.22 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Bitwise Operations (bitwise_ops: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `pyarrow-23.0.1/pyarrow/src/arrow/python/python_to_arrow.cc` (CPP) | Magnitude: 761.96 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 918), Structural Keywords (return/def/void/export) (structural_boundaries: 283), Pointers & Addressing (pointers: 243), Branches & Conditionals (branch: 225)
- `pyarrow-23.0.1/pyarrow/feather.py` (PYTHON) | Magnitude: 182.14 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 33), Variable Declarations (core_var_decl: 30)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pyarrow-23.0.1/pyarrow/__init__.py` -> **Severity: 1.374** (Bridge: 0.0138 * Flux: 99.6878%)
- `pyarrow-23.0.1/pyarrow/table.pxi` -> **Severity: 1.22** (Bridge: 0.0122 * Flux: 100.0%)
- `pyarrow-23.0.1/pyarrow/interchange/dataframe.py` -> **Severity: 0.725** (Bridge: 0.0072 * Flux: 99.9999%)
- `pyarrow-23.0.1/pyarrow/ipc.py` -> **Severity: 0.688** (Bridge: 0.0069 * Flux: 99.9917%)
- `pyarrow-23.0.1/pyarrow/interchange/column.py` -> **Severity: 0.62** (Bridge: 0.0062 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pyarrow-23.0.1/pyarrow/__init__.py` -> **Severity: 16.541** (Embedded: 0.2903 * Error Risk: 56.9768%)
- `pyarrow-23.0.1/pyarrow/util.py` -> **Severity: 12.884** (Embedded: 0.2003 * Error Risk: 64.3272%)
- `pyarrow-23.0.1/pyarrow/io.pxi` -> **Severity: 12.377** (Embedded: 0.1845 * Error Risk: 67.0938%)
- `pyarrow-23.0.1/pyarrow/fs.py` -> **Severity: 12.078** (Embedded: 0.1838 * Error Risk: 65.7257%)
- `pyarrow-23.0.1/pyarrow/table.pxi` -> **Severity: 11.666** (Embedded: 0.1702 * Error Risk: 68.5531%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pyarrow-23.0.1/pyarrow/util.py` -> **Severity: 3883.05** (Blast Radius: 51.774 * Doc Risk: 75.0%)
- `pyarrow-23.0.1/pyarrow/src/arrow/python/datetime.h` -> **Severity: 3837.5** (Blast Radius: 38.375 * Doc Risk: 100.0%)
- `pyarrow-23.0.1/pyarrow/__init__.py` -> **Severity: 3079.785** (Blast Radius: 57.746 * Doc Risk: 53.3333%)
- `pyarrow-23.0.1/pyarrow/src/arrow/python/common.h` -> **Severity: 2354.991** (Blast Radius: 24.768 * Doc Risk: 95.082%)
- `pyarrow-23.0.1/pyarrow/fs.py` -> **Severity: 2112.098** (Blast Radius: 21.601 * Doc Risk: 97.7778%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 14 literal sites + 6 sites through wrappers = 20
- **`panics_and_aborts`:** 873 literal sites + 19 sites through wrappers = 892

- `_raise_invalid_function_option` (function, panics_and_aborts, primitive): 18 call sites in 1 files -- `pyarrow-23.0.1/pyarrow/_compute.pyx`
- `VisitList` (function, memory_alloc, primitive): 2 call sites in 1 files -- `pyarrow-23.0.1/pyarrow/src/arrow/python/inference.cc`
- `CapsulizeArray` (function, memory_alloc, primitive): 1 call sites in 1 files -- `pyarrow-23.0.1/pyarrow/src/arrow/python/arrow_to_pandas.cc`
- `CapsulizeBuffer` (function, memory_alloc, primitive): 1 call sites in 1 files -- `pyarrow-23.0.1/pyarrow/src/arrow/python/arrow_to_pandas.cc`
- `SetBufferBase` (function, memory_alloc, via CapsulizeBuffer): 1 call sites in 1 files -- `pyarrow-23.0.1/pyarrow/src/arrow/python/arrow_to_pandas.cc`
- `VisitSet` (function, memory_alloc, primitive): 1 call sites in 1 files -- `pyarrow-23.0.1/pyarrow/src/arrow/python/inference.cc`
- `_raise_invalid_function_option` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pyarrow-23.0.1/pyarrow/_csv.pyx`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 33591 call pairs -- scoped 22.3%, unique 0.0%, ambiguous 18.7%, external 59.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 29387 | 21.7% | 0.0% | 20.5% | 57.7% |
| cpp | 4204 | 26.5% | 0.0% | 5.4% | 68.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 175 source files by call graph, 35 headers by include count, 69 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pyarrow-23.0.1/pyarrow/array.pxi` | 39 (+5 possible) | 324 | 171 |
| `pyarrow-23.0.1/pyarrow/table.pxi` | 35 (+16 possible) | 224 | 180 |
| `pyarrow-23.0.1/pyarrow/compat.pxi` | 32 | 325 | 296 |
| `pyarrow-23.0.1/pyarrow/types.pxi` | 26 (+3 possible) | 97 | 85 |
| `pyarrow-23.0.1/pyarrow/util.py` | 21 | 54 | 143 |

| Header | Files that include it |
|---|---|
| `pyarrow-23.0.1/pyarrow/src/arrow/python/common.h` | 26 |
| `pyarrow-23.0.1/pyarrow/src/arrow/python/visibility.h` | 22 |
| `pyarrow-23.0.1/pyarrow/src/arrow/python/platform.h` | 17 |
| `pyarrow-23.0.1/pyarrow/src/arrow/python/helpers.h` | 12 |
| `pyarrow-23.0.1/pyarrow/src/arrow/python/numpy_interop.h` | 11 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 61 | 61 | 0 |
| numpy | 36 | 42 | 0 |
| pandas | 30 | 51 | 0 |
| hypothesis | 9 | 18 | 0 |
| fsspec | 3 | 5 | 0 |
| pytz | 3 | 3 | 0 |
| cython | 2 | 2 | 0 |
| dateutil | 2 | 2 | 0 |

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
