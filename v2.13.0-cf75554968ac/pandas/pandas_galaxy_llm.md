# ARCHITECTURAL_BRIEF: pandas
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pandas-dev/pandas.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1913 analyzed artifact(s), 456804 LOC.
- **Load-bearing artifact:** `pandas/__init__.py` -- 1120 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pandas/core/frame.py` -- pulls in 78 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pandas/core/frame.py` at magnitude 6290.04 (structural weight, not risk).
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
| Total Artifacts | 2632 |
| Analyzed Artifacts (Scanned) | 1913 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 719 |
| Total LOC | 456804 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 72.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2639 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3052 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 15.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.2176 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 27 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 1620 | 445642 | 84.7% |
| HTML | 115 | 6298 | 6.0% |
| XML | 45 | 5 | 2.4% |
| YAML | 43 | 2116 | 2.2% |
| MARKDOWN | 36 | 0 | 1.9% |
| CSV | 25 | 1110 | 1.3% |
| JSON | 9 | 250 | 0.5% |
| C | 7 | 622 | 0.4% |
| PLAINTEXT | 6 | 0 | 0.3% |
| CSS | 4 | 529 | 0.2% |
| SHELL | 3 | 232 | 0.2% |

## 4.1 SOURCE ENCODINGS
> 4 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1906 |
| cp1252 | cp1252-fallback | 3 |
| utf-16-le | bom | 2 |
| latin-1 | latin-1-fallback | 1 |
| utf-32-le | bom | 1 |

> 1 guessed file(s) read as double-byte text that decodes strictly as shift_jis / gbk: if that is the estate's code page, rescan with `--source-encoding shift_jis` (or the right one of those). E.g. `pandas/tests/io/parser/data/sauron.SHIFT_JIS.csv`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 24%, Data / Markup / Trivial 23%, Large Core Modules (3) 15%, Parameter Forwarders Files 15%, Many-Argument Workhorses Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1864 | 97.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 42 | 2.2% |
| Static: Minified & Vendor Opaque Mass | 7 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 719*

**Composition by Extension & Reason:**
- `.rst`: 219x Excluded (Unsupported Extension: '.rst')
- `.dta`: 111x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 69x Excluded (Explicitly Denied Extension: '.png')
- `.xlsx`: 36x Excluded (Explicitly Denied Extension: '.xlsx')
- `.ods`: 30x Excluded (Explicitly Denied Extension: '.ods')
- `.sas7bdat`: 30x Excluded (Unsupported Extension: '.sas7bdat')
- `.xls`: 26x Excluded (Explicitly Denied Extension: '.xls')
- `.xlsb`: 25x Excluded (Unsupported Extension: '.xlsb')
- `.xlsm`: 25x Excluded (Unsupported Extension: '.xlsm')
- `no_extension`: 13x Excluded (ignored directory: LICENSES), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: debug)
- `.csv`: 1x Excluded (Massive Static Asset Blob: 5274 LOC), 1x Excluded (Static Asset Blob without Intent: 1037 LOC), 1x Excluded (Static Asset Blob without Intent: 2070 LOC)
- `.c`: 7x Excluded (ignored directory: vendored), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h5`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tpl`: 9x Excluded (Unsupported Extension: '.tpl')
- `.pickle`: 9x Excluded (Unsupported Extension: '.pickle')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 24.1 | 22.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.8 | 45.7 | 53.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 14.8 | 9.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 65.4 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 62.9 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.3 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5809 | 745 | 9 | `pandas/tests/frame/test_subclass.py` |
| cleanup | 8571 | 862 | 13 | `pandas/tests/io/test_sql.py` |
| guards | 28839 | 1176 | 41 | `pandas/tests/dtypes/test_inference.py` |
| danger | 7146 | 606 | 7 | `pandas/core/frame.py` |
| concurrency | 425 | 113 | 0 | `pandas/io/sql.py` |
| connectivity | 31274 | 1508 | 43 | `pandas/tests/extension/test_arrow.py` |
| io | 1147 | 125 | 0 | `pandas/tests/io/data/html/banklist.html` |
| crypto | 1 | 1 | 0 | `pandas/tests/io/pytables/test_store.py` |
| ipc | 52 | 10 | 0 | `pandas/io/clipboard/__init__.py` |
| time | 6132 | 297 | 3 | `pandas/tests/tseries/offsets/test_business_hour.py` |
| serialization | 122 | 33 | 0 | `pandas/tests/io/json/test_ujson.py` |
| regex | 176 | 57 | 0 | `pandas/tests/strings/test_find_replace.py` |
| events | 23 | 8 | 0 | `pandas/tests/io/data/html/banklist.html` |
| tests | 35266 | 1032 | 51 | `pandas/tests/tools/test_to_datetime.py` |
| docs | 5547 | 727 | 5 | `pandas/core/indexes/base.py` |
| debt | 1564 | 426 | 2 | `pandas/_libs/tslibs/offsets.pyx` |
| mutation | 270751 | 1612 | 397 | `pandas/core/frame.py` |
| dead_code | 19705 | 1103 | 28 | `pandas/tests/extension/test_arrow.py` |
| credential | 49 | 12 | 0 | `doc/source/_static/schemas/03_subset_rows.svg` |
| threat | 78 | 13 | 0 | `pandas/io/sas/sas_constants.py` |
| ml_ai | 7908 | 1417 | 9 | `pandas/core/frame.py` |
| ui | 144 | 19 | 0 | `doc/source/whatsnew/whatsnew_0171_html_table.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pandas/tests/io/data/html/banklist.html` (Hits: 154)
- `pandas/io/stata.py` (Hits: 99)
- `web/pandas/index.html` (Hits: 68)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pandas/__init__.py`) — 1120 inbound connections
2. **__init__.py** (`pandas/_testing/__init__.py`) — 826 inbound connections
3. **asserters.py** (`pandas/_testing/asserters.py`) — 782 inbound connections
4. **generic.py** (`pandas/core/generic.py`) — 376 inbound connections
5. **frame.py** (`pandas/core/frame.py`) — 296 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **frame.py** (`pandas/core/frame.py`) — 78 outbound dependencies
2. **generic.py** (`pandas/core/generic.py`) — 60 outbound dependencies
3. **base.py** (`pandas/core/indexes/base.py`) — 56 outbound dependencies
4. **series.py** (`pandas/core/series.py`) — 55 outbound dependencies
5. **array.py** (`pandas/core/arrays/arrow/array.py`) — 49 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `maybe_convert_objects` **(Many-Argument Workhorses)** (@ `pandas/_libs/lib.pyx`) -> Impact: **401.0** | LOC: 384
- `assert_series_equal` **(Many-Argument Workhorses)** (@ `pandas/_testing/asserters.py`) -> Impact: **247.6** | LOC: 285
  * *Intent:* # This could be refactored to use the NDFrame.equals method
- `maybe_convert_numeric` **(Many-Argument Workhorses)** (@ `pandas/_libs/lib.pyx`) -> Impact: **218.4** | LOC: 253
- `__cinit__` **(Many-Argument Workhorses)** (@ `pandas/_libs/parsers.pyx`) -> Impact: **217.7** | LOC: 218
- `__new__` **(Many-Argument Workhorses)** (@ `pandas/_libs/tslibs/timestamps.pyx`) -> Impact: **213.7** | LOC: 168
- `convert_dtypes` **(Many-Argument Workhorses)** (@ `pandas/core/dtypes/cast.py`) -> Impact: **207.2** | LOC: 184
- `to_latex` **(Many-Argument Workhorses)** (@ `pandas/core/generic.py`) -> Impact: **201.3** | LOC: 286
- `__new__` **(Many-Argument Workhorses)** (@ `pandas/_libs/tslibs/period.pyx`) -> Impact: **190.5** | LOC: 138
- `json_normalize` **(Many-Argument Workhorses)** (@ `pandas/io/json/_normalize.py`) -> Impact: **185.3** | LOC: 347
- `tz_localize_to_utc` **(Many-Argument Workhorses)** (@ `pandas/_libs/tslibs/tzconversion.pyx`) -> Impact: **183.8** | LOC: 246

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pandas/core` | 22 | 25211.66 | 42.09% | 10.49% |
| `pandas/_libs` | 64 | 20217.9 | 27.12% | 15.65% |
| `pandas/_libs/tslibs` | 47 | 15794.82 | 17.28% | 9.1% |
| `pandas/tests/frame/methods` | 80 | 14398.78 | 25.02% | 0.0% |
| `pandas/core/arrays` | 20 | 13944.56 | 53.19% | 5.64% |
| `pandas/core/indexes` | 14 | 12765.8 | 41.21% | 9.61% |
| `pandas/io` | 16 | 12665.84 | 40.63% | 4.85% |
| `pandas/tests/groupby` | 24 | 10060.98 | 34.7% | 0.0% |
| `pandas/tests/frame` | 22 | 9883.72 | 29.23% | 0.0% |
| `asv_bench/benchmarks` | 39 | 8715.28 | 72.56% | 84.43% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `asv_bench/benchmarks/categoricals.py` -> **100.0%** Exposure
- `asv_bench/benchmarks/frame_methods.py` -> **100.0%** Exposure
- `asv_bench/benchmarks/io/hdf.py` -> **100.0%** Exposure
- `asv_bench/benchmarks/strftime.py` -> **100.0%** Exposure
- `asv_bench/benchmarks/strings.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `asv_bench/benchmarks/algorithms.py` -> **100.0%** Exposure
- `asv_bench/benchmarks/algos/isin.py` -> **100.0%** Exposure
- `asv_bench/benchmarks/array.py` -> **100.0%** Exposure
- `asv_bench/benchmarks/attrs_caching.py` -> **100.0%** Exposure
- `asv_bench/benchmarks/categoricals.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pandas/tests/extension/test_arrow.py` -> **238** Orphaned Functions | **0** Duplicates
- `pandas/tests/frame/test_constructors.py` -> **222** Orphaned Functions | **0** Duplicates
- `pandas/tests/tools/test_to_datetime.py` -> **217** Orphaned Functions | **0** Duplicates
- `pandas/tests/indexing/test_loc.py` -> **215** Orphaned Functions | **0** Duplicates
- `pandas/tests/plotting/frame/test_frame.py` -> **172** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `17` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `10837` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pandas/core/frame.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.742)
- **Top Global Matches:** file_cluster_4: 7.742, file_cluster_12: 9.856, file_cluster_5: 10.331
- **Magnitude:** 6290.04 | **LOC:** 18736 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 20.7%
- **Blast Radius:** changing it is visible to **296** in-repo importer(s); it depends on **78**; blast radius 9.843; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.9%), Connectivity (formerly Api Exposure) (71.7%)
- **Documentation Coverage:** 81.2268% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_records` **(Many-Argument Workhorses)** (Impact: 141.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 137.1)
    * *Intent:* # ---------------------------------------------------------------------- # Constructors
  * `set_index` **(Many-Argument Workhorses)** (Impact: 91.4)
  * `_align_for_op` **(Many-Argument Workhorses)** (Impact: 85.6)
  * `_reduce` **(Many-Argument Workhorses)** (Impact: 83.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 732 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *State Mutation (weighted view):* 2326
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 738`, Structural Keywords (return/def/void/export) `structural_boundaries: 839`, Calls & Signatures With Arguments `args: 293`, Function Declarations `func_start: 291`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 118`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 862`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 237`, Imports & Includes `import: 95`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 203`, Documentation Blocks `doc: 160`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.843
  * `Betweenness (structural):` 0.015667 | `Closeness (structural):` 0.330278
  * `Imports (Out-Degree: 79):` __future__, collections, collections.abc, datetime, functools, io, itertools, numpy...
  * `Imported By (In-Degree: 296):` (Excluded from Brief to save tokens)

### `pandas/core/generic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.563)
- **Top Global Matches:** file_cluster_4: 7.563, file_cluster_12: 9.649, file_cluster_5: 10.455
- **Magnitude:** 4944.58 | **LOC:** 12805 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 29.2%
- **Blast Radius:** changing it is visible to **376** in-repo importer(s); it depends on **60**; blast radius 12.432; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.0%)
- **Documentation Coverage:** 70.1205% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_latex` **(Many-Argument Workhorses)** (Impact: 201.3)
  * `replace` **(Many-Argument Workhorses)** (Impact: 151.2)
  * `_where` **(Many-Argument Workhorses)** (Impact: 119.7)
  * `fillna` **(Many-Argument Workhorses)** (Impact: 117.3)
  * `reindex` **(Many-Argument Workhorses)** (Impact: 90.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 554 instances
* *State Mutation (weighted view):* 1735
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 605`, Structural Keywords (return/def/void/export) `structural_boundaries: 655`, Calls & Signatures With Arguments `args: 227`, Function Declarations `func_start: 222`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 72`, State Mutation `state_mutation: 627`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 162`, Imports & Includes `import: 69`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 119`, Documentation Blocks `doc: 110`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.432
  * `Betweenness (structural):` 0.019855 | `Closeness (structural):` 0.332115
  * `Imports (Out-Degree: 70):` __future__, collections, collections.abc, copy, datetime, functools, json, numpy...
  * `Imported By (In-Degree: 376):` (Excluded from Brief to save tokens)

### `pandas/io/pytables.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.604)
- **Top Global Matches:** file_cluster_4: 7.604, file_cluster_12: 8.272, file_cluster_5: 9.94
- **Magnitude:** 4934.38 | **LOC:** 5600 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **39**; blast radius 0.737; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Connectivity (formerly Api Exposure) (70.4%)
- **Documentation Coverage:** 56.5891% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_create_axes` **(Many-Argument Workhorses)** (Impact: 105.4)
  * `read` **(Many-Argument Workhorses)** (Impact: 73.6)
  * `_write_to_group` **(Many-Argument Workhorses)** (Impact: 70.1)
  * `_maybe_convert_for_string_atom` **(Many-Argument Workhorses)** (Impact: 66.8)
  * `_create_storer` **(Many-Argument Workhorses)** (Impact: 65.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 696 instances
* *State Mutation (weighted view):* 2270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 618`, Structural Keywords (return/def/void/export) `structural_boundaries: 676`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 239`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, State Mutation `state_mutation: 878`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 200`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 183`, Documentation Blocks `doc: 140`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.737
  * `Betweenness (structural):` 0.00126 | `Closeness (structural):` 0.256967
  * `Imports (Out-Degree: 44):` __future__, collections.abc, contextlib, copy, datetime, itertools, numpy, os...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `pandas/core/indexes/base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.977)
- **Top Global Matches:** file_cluster_4: 7.977, file_cluster_12: 8.419, file_cluster_5: 9.537
- **Magnitude:** 4854.16 | **LOC:** 8145 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 27.8%
- **Blast Radius:** changing it is visible to **149** in-repo importer(s); it depends on **56**; blast radius 9.106; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.1%)
- **Documentation Coverage:** 42.8954% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `join` **(Many-Argument Workhorses)** (Impact: 93.5)
  * `__new__` **(Many-Argument Workhorses)** (Impact: 82.1)
    * *Intent:* # -------------------------------------------------------------------- # Constructors
  * `_join_level` **(Many-Argument Workhorses)** (Impact: 78.3)
  * `get_values_for_csv` **(Many-Argument Workhorses)** (Impact: 66.3)
  * `set_names` **(Many-Argument Workhorses)** (Impact: 58.6)
    * *Intent:* """ Set Index or MultiIndex name. Able to set new names partially and by level. Parameters ---------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 623 instances
* *State Mutation (weighted view):* 1985
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 698`, Structural Keywords (return/def/void/export) `structural_boundaries: 883`, Calls & Signatures With Arguments `args: 235`, Function Declarations `func_start: 235`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, State Mutation `state_mutation: 739`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 25`
* *Architecture:* Public / Exported Surface `api: 132`, Imports & Includes `import: 74`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 237`, Documentation Blocks `doc: 164`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.106
  * `Betweenness (structural):` 0.006192 | `Closeness (structural):` 0.328781
  * `Imports (Out-Degree: 61):` __future__, collections, collections.abc, copy, datetime, functools, itertools, numpy...
  * `Imported By (In-Degree: 149):` (Excluded from Brief to save tokens)

### `pandas/_libs/tslibs/offsets.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.727)
- **Top Global Matches:** file_cluster_16: 7.727, file_cluster_4: 7.894, file_cluster_15: 8.389
- **Magnitude:** 3582.6 | **LOC:** 7801 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 93.1%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **16**; blast radius 0.999; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (78.8%)
- **Documentation Coverage:** 50.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_offset` **(Many-Argument Workhorses)** (Impact: 65.1)
    * *Intent:* """ Return DateOffset object from string or datetime.timedelta object. Parameters ---------- freq : ...
  * `_apply` **(Many-Argument Workhorses)** (Impact: 46.4)
    * *Intent:* # used for detecting edge condition nanosecond = getattr(other, "nanosecond", 0) # reset timezone an...
  * `wrapper` **(Compute Cores)** (Impact: 37.3)
    * *Intent:* # Note: normally we would use `@functools.wraps(func)`, but this does # not play nicely with cython ...
  * `_next_opening_time` **(Many-Argument Workhorses)** (Impact: 37.1)
    * *Intent:* """ If self._n and sign have the same sign, return the earliest opening time later than or equal to ...
  * `apply_wraps` **(Compute Cores)** (Impact: 31.4)
    * *Intent:* # Note: normally we would use `@functools.wraps(func)`, but this does # not play nicely with cython ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 481 instances
* *State Mutation (weighted view):* 1784
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 451`, Structural Keywords (return/def/void/export) `structural_boundaries: 662`, Calls & Signatures With Arguments `args: 243`, Function Declarations `func_start: 243`, Class / Struct Declarations `class_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 822`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 24`
* *Architecture:* Public / Exported Surface `api: 103`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Documentation Blocks `doc: 150`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.999
  * `Betweenness (structural):` 0.000158 | `Closeness (structural):` 0.205896
  * `Imports (Out-Degree: 12):` .timedeltas, .timestamps, dateutil.easter, dateutil.relativedelta, numpy, pandas._libs.properties, pandas._libs.tslibs.ccalendar, pandas.core.dtypes.cast...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `pandas/core/arrays/arrow/array.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.351)
- **Top Global Matches:** file_cluster_4: 6.351, file_cluster_12: 8.966, file_cluster_16: 9.334
- **Magnitude:** 3102.34 | **LOC:** 3440 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 23.1%
- **Blast Radius:** changing it is visible to **44** in-repo importer(s); it depends on **49**; blast radius 3.358; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%), Complexity Load (formerly Cognitive Load) (72.1%)
- **Documentation Coverage:** 83.1579% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_reduce_pyarrow` **(Many-Argument Workhorses)** (Impact: 108.2)
    * *Intent:* """ Return a pyarrow scalar result of performing the reduction operation. Parameters ---------- name...
  * `_box_pa_array` **(Many-Argument Workhorses)** (Impact: 96.9)
  * `to_numpy` **(Many-Argument Workhorses)** (Impact: 64.5)
  * `_evaluate_op_method` **(Many-Argument Workhorses)** (Impact: 55.2)
  * `_cast_pointwise_result` **(Defensive Guards)** (Impact: 54.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 432 instances
* *State Mutation (weighted view):* 1435
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 389`, Structural Keywords (return/def/void/export) `structural_boundaries: 677`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 154`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 571`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 16`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 124`, Imports & Includes `import: 60`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Documentation Blocks `doc: 49`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.358
  * `Betweenness (structural):` 0.002431 | `Closeness (structural):` 0.305622
  * `Imports (Out-Degree: 49):` __future__, collections.abc, datetime, functools, numpy, operator, pandas, pandas._config...
  * `Imported By (In-Degree: 44):` (Excluded from Brief to save tokens)

### `pandas/core/indexes/multi.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.027)
- **Top Global Matches:** file_cluster_4: 8.027, file_cluster_12: 8.594, file_cluster_5: 10.047
- **Magnitude:** 3097.7 | **LOC:** 4847 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **265** in-repo importer(s); it depends on **35**; blast radius 4.72; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (46.5%)
- **Documentation Coverage:** 45.8128% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_loc_level` **(Many-Argument Workhorses)** (Impact: 91.4)
    * *Intent:* """ get_loc_level but with `level` known to be positional, not name-based. """
  * `_get_level_indexer` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `_reorder_indexer` **(Many-Argument Workhorses)** (Impact: 60.4)
    * *Intent:* # --------------------------------------------------------------------
  * `get_locs` **(Many-Argument Workhorses)** (Impact: 57.1)
    * *Intent:* """ Get location for a sequence of labels. This method returns the integer positions in the index th...
  * `_verify_integrity` **(Many-Argument Workhorses)** (Impact: 44.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 458 instances
* *State Mutation (weighted view):* 1471
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 452`, Structural Keywords (return/def/void/export) `structural_boundaries: 429`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 555`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Documentation Blocks `doc: 85`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.72
  * `Betweenness (structural):` 0.002916 | `Closeness (structural):` 0.287206
  * `Imports (Out-Degree: 36):` __future__, collections.abc, copy, functools, itertools, numpy, pandas, pandas._config...
  * `Imported By (In-Degree: 265):` (Excluded from Brief to save tokens)

### `pandas/io/stata.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.126)
- **Top Global Matches:** file_cluster_12: 8.126, file_cluster_4: 8.23, file_cluster_16: 9.148
- **Magnitude:** 3003.56 | **LOC:** 3939 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **28**; blast radius 2.78; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (50.6%)
- **Documentation Coverage:** 59.4771% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Many-Argument Workhorses)** (Impact: 141.7)
  * `_cast_to_stata_types` **(Compute Cores)** (Impact: 61.5)
    * *Intent:* """ Checks the dtypes of the columns of a pandas DataFrame for compatibility with the data types and...
  * `_datetime_to_stata_elapsed_vec` **(Many-Argument Workhorses)** (Impact: 45.6)
    * *Intent:* """ Convert from datetime to SIF. https://www.stata.com/help.cgi?datetime Parameters ---------- date...
  * `_read_old_header` **(Stateful Encapsulated Methods)** (Impact: 44.3)
  * `_do_convert_categoricals` **(Many-Argument Workhorses)** (Impact: 38.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 498 instances
* *State Mutation (weighted view):* 1642
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 443`, Structural Keywords (return/def/void/export) `structural_boundaries: 380`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 646`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 99`, Public / Exported Surface `api: 30`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 64`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.78
  * `Betweenness (structural):` 0.001157 | `Closeness (structural):` 0.309818
  * `Imports (Out-Degree: 18):` __future__, collections, collections.abc, datetime, io, numpy, os, pandas...
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `pandas/tests/extension/test_arrow.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.429)
- **Top Global Matches:** file_cluster_15: 8.429, file_cluster_11: 9.047, file_cluster_13: 9.234
- **Magnitude:** 2940.28 | **LOC:** 3952 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 28.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.2%), Complexity Load (formerly Cognitive Load) (44.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.9%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 97.7186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_cast_pointwise_result` **(Many-Argument Workhorses)** (Impact: 90.3)
    * *Intent:* # TODO: use EA._cast_pointwise_result, same with other test files that # override this # BaseOpsUtil...
  * `test_quantile` **(Many-Argument Workhorses)** (Impact: 52.7)
  * `_get_expected_reduction_dtype` **(Many-Argument Workhorses)** (Impact: 46.6)
  * `_supports_reduction` **(Stateful Encapsulated Methods)** (Impact: 40.1)
  * `_get_arith_xfail_marker` **(Many-Argument Workhorses)** (Impact: 30.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 277 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1465
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 538`, Calls & Signatures With Arguments `args: 255`, Function Declarations `func_start: 251`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 911`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 238`
* *Architecture:* Public / Exported Surface `api: 244`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Documentation Blocks `doc: 8`, Test Assertions `test: 409`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 42):` __future__, datetime, decimal, io, numpy, operator, pandas, pandas._libs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/tests/io/test_sql.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.567)
- **Top Global Matches:** file_cluster_15: 7.567, file_cluster_13: 7.958, file_cluster_12: 8.206
- **Magnitude:** 2739.8 | **LOC:** 4399 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.8%), Complexity Load (formerly Cognitive Load) (29.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.1%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 99.0868% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `func` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `test_api_timedelta` **(Compute Cores)** (Impact: 17.8)
    * *Intent:* # see #6921 conn_name = conn conn = request.getfixturevalue(conn) if sql.has_table("test_timedelta",...
  * `get_all_views` **(Defensive Guards)** (Impact: 16.7)
  * `get_all_tables` **(Defensive Guards)** (Impact: 16.7)
  * `test_read_sql_dtype_backend_table` **(Many-Argument Workhorses)** (Impact: 16.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 302 instances
* *Api Near Db Sink:* 12 instances
* *State Mutation (weighted view):* 1406
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 976`, Calls & Signatures With Arguments `args: 220`, Function Declarations `func_start: 215`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 802`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 145`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 217`, Imports & Includes `import: 82`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 305`, Documentation Blocks `doc: 5`, Test Assertions `test: 442`, Resource Cleanup (close/free/dispose) `cleanup: 192`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` __future__, adbc_driver_manager, adbc_driver_postgresql, adbc_driver_sqlite, contextlib, csv, datetime, decimal...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/_libs/groupby.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.986)
- **Top Global Matches:** file_cluster_8: 5.986, file_cluster_6: 16.427, file_cluster_3: 20.589
- **Magnitude:** 2660.1 | **LOC:** 2347 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `group_sum` **(Many-Argument Workhorses)** (Impact: 129.1)
  * `group_quantile` **(Many-Argument Workhorses)** (Impact: 100.6)
  * `group_var` **(Many-Argument Workhorses)** (Impact: 95.1)
  * `group_mean` **(Many-Argument Workhorses)** (Impact: 92.4)
  * `group_cummin_max` **(Many-Argument Workhorses)** (Impact: 81.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 403 instances
* *State Mutation (weighted view):* 1234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 356`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 428`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` numpy, pandas._libs.algos
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/_libs/lib.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.111)
- **Top Global Matches:** file_cluster_4: 7.111, file_cluster_15: 8.379, file_cluster_12: 9.212
- **Magnitude:** 2633.28 | **LOC:** 3326 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.5%), Guard Balance (formerly Safety Score) (73.6%)
- **Documentation Coverage:** 59.1463% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe_convert_objects` **(Many-Argument Workhorses)** (Impact: 401.0)
  * `maybe_convert_numeric` **(Many-Argument Workhorses)** (Impact: 218.4)
  * `infer_dtype` **(Many-Argument Workhorses)** (Impact: 117.4)
    * *Intent:* """ Return a string label of the type of the elements in a list-like input. This method inspects the...
  * `array_equivalent_object` **(Defensive Guards)** (Impact: 37.8)
    * *Intent:* """ Perform an element by element comparison on N-d object arrays taking into account nan positions....
  * `generate_bins_dt64` **(Many-Argument Workhorses)** (Impact: 36.5)
    * *Intent:* # ------------------------------------------------------------------------------ # Groupby-related f...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 347 instances
* *State Mutation (weighted view):* 1089
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 454`, Structural Keywords (return/def/void/export) `structural_boundaries: 424`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 395`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 46`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` collections, decimal, enum, numpy, pandas, pandas._config, pandas._libs.interval, pandas._libs.missing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/_libs/window/aggregations.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.999)
- **Top Global Matches:** file_cluster_6: 5.999, file_cluster_8: 12.105, file_cluster_4: 12.843
- **Magnitude:** 2548.56 | **LOC:** 2119 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `roll_quantile` **(Many-Argument Workhorses)** (Impact: 93.2)
  * `roll_rank` **(Many-Argument Workhorses)** (Impact: 87.4)
  * `ewmcov` **(Many-Argument Workhorses)** (Impact: 85.0)
  * `_roll_min_max` **(Many-Argument Workhorses)** (Impact: 81.2)
  * `ewm` **(Many-Argument Workhorses)** (Impact: 80.7)
    * *Intent:* # ---------------------------------------------------------------------- # Exponentially weighted mo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 468 instances
* *State Mutation (weighted view):* 1438
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 304`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`
* *Risk/State:* State Mutation `state_mutation: 502`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 24`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` cython, numpy, pandas._libs.algos
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/core/reshape/merge.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.486)
- **Top Global Matches:** file_cluster_6: 7.486, file_cluster_8: 12.371, file_cluster_4: 14.196
- **Magnitude:** 2481.38 | **LOC:** 3139 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **34**; blast radius 0.893; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.8%), Complexity Load (formerly Cognitive Load) (63.9%)
- **Documentation Coverage:** 87.8788% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_maybe_coerce_merge_keys` **(Many-Argument Workhorses)** (Impact: 104.4)
    * *Intent:* # we have valid merges but we may have to further # coerce these if they are originally incompatible...
  * `_maybe_add_join_keys` **(Many-Argument Workhorses)** (Impact: 102.0)
  * `_factorize_keys` **(Many-Argument Workhorses)** (Impact: 95.3)
  * `_validate_left_right_on` **(Many-Argument Workhorses)** (Impact: 72.0)
  * `_validate_left_right_on` **(Many-Argument Workhorses)** (Impact: 68.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 385 instances
* *State Mutation (weighted view):* 1241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 371`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 471`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.893
  * `Betweenness (structural):` 0.00028 | `Closeness (structural):` 0.260527
  * `Imports (Out-Degree: 34):` __future__, collections.abc, datetime, functools, numpy, pandas, pandas._libs, pandas._libs.lib...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `pandas/core/series.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.437)
- **Top Global Matches:** file_cluster_12: 8.437, file_cluster_16: 9.496, file_cluster_5: 9.7
- **Magnitude:** 2440.5 | **LOC:** 9949 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **189** in-repo importer(s); it depends on **55**; blast radius 7.363; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.5%)
- **Documentation Coverage:** 59.587% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 142.5)
    * *Intent:* # ---------------------------------------------------------------------- # Constructors
  * `reset_index` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `sort_values` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `_flex_method` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `__setitem__` **(Many-Argument Workhorses)** (Impact: 31.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 242 instances
* *State Mutation (weighted view):* 810
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 230`, Structural Keywords (return/def/void/export) `structural_boundaries: 518`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 179`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 326`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 158`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 126`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.363
  * `Betweenness (structural):` 0.006501 | `Closeness (structural):` 0.317075
  * `Imports (Out-Degree: 62):` __future__, collections.abc, functools, numpy, operator, pandas._libs, pandas._libs.internals, pandas._libs.lib...
  * `Imported By (In-Degree: 189):` (Excluded from Brief to save tokens)

### `pandas/core/groupby/groupby.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.759)
- **Top Global Matches:** file_cluster_12: 7.759, file_cluster_4: 7.986, file_cluster_5: 9.288
- **Magnitude:** 2408.06 | **LOC:** 6037 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 23.1%
- **Blast Radius:** changing it is visible to **48** in-repo importer(s); it depends on **44**; blast radius 0.918; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.2%)
- **Documentation Coverage:** 68.984% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `quantile` **(Many-Argument Workhorses)** (Impact: 91.4)
  * `_value_counts` **(Many-Argument Workhorses)** (Impact: 61.7)
  * `shift` **(Many-Argument Workhorses)** (Impact: 43.9)
  * `apply` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* # ----------------------------------------------------------------- # apply/agg/transform """ Apply ...
  * `_concat_objects` **(Many-Argument Workhorses)** (Impact: 38.9)
    * *Intent:* # ----------------------------------------------------------------- # Dispatch/Wrapping
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 325 instances
* *State Mutation (weighted view):* 1066
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 273`, Structural Keywords (return/def/void/export) `structural_boundaries: 390`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 416`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 10`
* *Architecture:* Public / Exported Surface `api: 76`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 65`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.918
  * `Betweenness (structural):` 0.001547 | `Closeness (structural):` 0.21451
  * `Imports (Out-Degree: 52):` __future__, collections.abc, datetime, functools, numpy, pandas._libs, pandas._libs.algos, pandas._libs.groupby...
  * `Imported By (In-Degree: 48):` (Excluded from Brief to save tokens)

### `pandas/plotting/_matplotlib/core.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.469)
- **Top Global Matches:** file_cluster_4: 8.469, file_cluster_12: 9.69, file_cluster_5: 9.955
- **Magnitude:** 2362.02 | **LOC:** 2222 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **33**; blast radius 0.194; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Complexity Load (formerly Cognitive Load) (66.2%)
- **Documentation Coverage:** 85.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 147.8)
  * `_parse_errorbars` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* # TODO: tighter typing for first return?
  * `_make_plot` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `_validate_color_args` **(Stateful Encapsulated Methods)** (Impact: 40.0)
  * `_adorn_subplots` **(Many-Argument Workhorses)** (Impact: 34.5)
    * *Intent:* """Common post process unrelated to data"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 339 instances
* *State Mutation (weighted view):* 1098
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 335`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 420`, TODO / Stub Markers `planned_debt: 26`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.194
  * `Betweenness (structural):` 0.000668 | `Closeness (structural):` 0.140698
  * `Imports (Out-Degree: 24):` __future__, abc, collections.abc, matplotlib, matplotlib.artist, matplotlib.axes, matplotlib.axis, matplotlib.figure...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pandas/tests/frame/test_constructors.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.403)
- **Top Global Matches:** file_cluster_15: 8.403, file_cluster_12: 9.156, file_cluster_13: 9.729
- **Magnitude:** 2325.34 | **LOC:** 3382 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.4%), Complexity Load (formerly Cognitive Load) (41.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.1%), Connectivity (formerly Api Exposure) (13.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dict_nocopy` **(Defensive Guards)** (Impact: 44.4)
  * `test_constructor_mixed_dtypes` **(Defensive Guards)** (Impact: 17.1)
  * `constructor` **(Callbacks & Closures)** (Impact: 16.9)
  * `test_datetimelike_values_with_object_dtype` **(Defensive Guards)** (Impact: 13.6)
    * *Intent:* # with dtype=object, we should cast dt64 values to Timestamps, not pydatetimes if kind == "M": dtype...
  * `test_tzaware_data_tznaive_dtype` **(Many-Argument Workhorses)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 196 instances
* *State Mutation (weighted view):* 1276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 613`, Calls & Signatures With Arguments `args: 252`, Function Declarations `func_start: 232`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 884`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 222`
* *Architecture:* Public / Exported Surface `api: 238`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 234`, Test Assertions `test: 344`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 32):` array, collections, collections.abc, dataclasses, datetime, functools, numpy, numpy.dtypes...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/core/internals/managers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.687)
- **Top Global Matches:** file_cluster_12: 7.687, file_cluster_5: 8.17, file_cluster_4: 9.274
- **Magnitude:** 2275.6 | **LOC:** 2557 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **30**; blast radius 1.704; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 61.5721% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_slice_take_blocks_ax0` **(Many-Argument Workhorses)** (Impact: 86.3)
  * `iset` **(Many-Argument Workhorses)** (Impact: 71.1)
  * `as_array` **(Many-Argument Workhorses)** (Impact: 46.2)
  * `reindex_indexer` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `setitem` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* """ Set values with indexer. For SingleBlockManager, this backs s[indexer] = value """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 351 instances
* *State Mutation (weighted view):* 1134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 287`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 432`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 100`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 70`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.704
  * `Betweenness (structural):` 0.001093 | `Closeness (structural):` 0.250561
  * `Imports (Out-Degree: 37):` __future__, collections.abc, itertools, numpy, pandas._config.config, pandas._libs, pandas._libs.internals, pandas._libs.tslibs...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `pandas/_libs/parsers.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.739)
- **Top Global Matches:** file_cluster_6: 5.739, file_cluster_4: 7.649, file_cluster_15: 15.886
- **Magnitude:** 2187.92 | **LOC:** 2183 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%), Complexity Load (formerly Cognitive Load) (69.0%)
- **Documentation Coverage:** 89.8305% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__cinit__` **(Many-Argument Workhorses)** (Impact: 217.7)
  * `_try_double_nogil` **(Many-Argument Workhorses)** (Impact: 108.2)
  * `_get_header` **(Many-Argument Workhorses)** (Impact: 104.0)
    * *Intent:* # header is now a list of lists, so field_count should use header[0] # # modifies: # self.parser att...
  * `_convert_with_dtype` **(Many-Argument Workhorses)** (Impact: 98.1)
  * `_convert_tokens` **(Many-Argument Workhorses)** (Impact: 64.5)
    * *Intent:* # -> tuple["ArrayLike", int]:
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 308 instances
* *State Mutation (weighted view):* 989
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 302`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 373`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` collections, csv, numpy, pandas, pandas._config, pandas._libs, pandas.core.arrays, pandas.core.arrays.boolean...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/tests/groupby/test_groupby.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.086)
- **Top Global Matches:** file_cluster_15: 9.086, file_cluster_12: 9.177, file_cluster_11: 9.802
- **Magnitude:** 2169.54 | **LOC:** 3020 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.9%), Complexity Load (formerly Cognitive Load) (43.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (30.9%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 99.4382% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_empty_groupby` **(Many-Argument Workhorses)** (Impact: 110.8)
    * *Intent:* # GH8093 & GH26411 override_dtype = None if isinstance(values, BooleanArray) and op in ["sum", "prod...
  * `test_omit_nuisance_agg` **(Many-Argument Workhorses)** (Impact: 23.9)
    * *Intent:* # GH 38774, GH 38815 grouped = df.groupby("A") no_drop_nuisance = ("var", "std", "sem", "mean", "pro...
  * `test_len_categorical` **(Defensive Guards)** (Impact: 19.0)
    * *Intent:* # GH#57595 df = DataFrame( { "a": Categorical([1, 1, 2, np.nan], categories=[1, 2, 3]), "b": Categor...
  * `test_groups_sort_dropna` **(Compute Cores)** (Impact: 15.2)
    * *Intent:* # GH#56966, GH#56851 df = DataFrame([[2.0, 1.0], [np.nan, 4.0], [0.0, 3.0]]) keys = [(2.0, 1.0), (np...
  * `test_frame_groupby` **(Defensive Guards)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 244 instances
* *State Mutation (weighted view):* 1324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 214`, Function Declarations `func_start: 169`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 836`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 146`
* *Architecture:* Public / Exported Surface `api: 161`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 1`, Test Assertions `test: 233`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` datetime, decimal, numpy, pandas, pandas._testing, pandas.core.arrays, pandas.core.common, pandas.errors...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/tests/indexing/test_loc.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.401)
- **Top Global Matches:** file_cluster_15: 7.401, file_cluster_13: 8.603, file_cluster_10: 8.806
- **Magnitude:** 2165.82 | **LOC:** 3601 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 20.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.0%), Complexity Load (formerly Cognitive Load) (41.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.4%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_loc_iloc_getitem_leading_ellipses` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `test_loc_getitem_listlike_of_datetimelike_keys` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* # GH#11497 idx = date_range("2011-01-01", "2011-01-02", freq="D", name="idx") if to_period: idx = id...
  * `test_loc_setitem_with_expansion_nonunique_index` **(Many-Argument Workhorses)** (Impact: 16.5)
    * *Intent:* # GH#40096 if not len(index): pytest.skip("Not relevant for empty Index") index = index.repeat(2) # ...
  * `test_loc_setitem_str_to_small_float_conversion_type` **(Type Conversions)** (Impact: 13.3)
    * *Intent:* # GH#20388 col_data = [str(np.random.default_rng(2).random() * 1e-12) for _ in range(5)] result = Da...
  * `test_loc_getitem_label_slice` **(Many-Argument Workhorses)** (Impact: 11.5)
    * *Intent:* # label slices (with ints) # real label slices # GH 14316 for index in indexes: if index is None: ob...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 124 instances
* *State Mutation (weighted view):* 1262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 414`, Calls & Signatures With Arguments `args: 261`, Function Declarations `func_start: 220`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1014`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 215`
* *Architecture:* Public / Exported Surface `api: 232`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 2`, Test Assertions `test: 358`, Resource Cleanup (close/free/dispose) `cleanup: 74`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 25):` collections, contextlib, datetime, dateutil.tz, numpy, pandas, pandas._libs, pandas._testing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pandas/core/indexing.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.666)
- **Top Global Matches:** file_cluster_4: 5.666, file_cluster_6: 10.632, file_cluster_16: 10.856
- **Magnitude:** 1978.2 | **LOC:** 3434 | **CtrlFlow:** 36.6% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **27**; blast radius 0.782; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (47.5%)
- **Documentation Coverage:** 44.3396% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_align_series` **(Many-Argument Workhorses)** (Impact: 94.0)
  * `_setitem_with_indexer_split_path` **(Many-Argument Workhorses)** (Impact: 73.7)
    * *Intent:* """ Setitem column-wise. """
  * `_convert_to_indexer` **(Defensive Guards)** (Impact: 58.0)
    * *Intent:* """ Convert indexing key into something we can use to do actual fancy indexing on an ndarray. Exampl...
  * `_align_frame` **(Many-Argument Workhorses)** (Impact: 48.4)
  * `_setitem_with_indexer_missing` **(Many-Argument Workhorses)** (Impact: 44.4)
    * *Intent:* """ Insert new row(s) or column(s) into the Series or DataFrame. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 243 instances
* *State Mutation (weighted view):* 769
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 343`, Structural Keywords (return/def/void/export) `structural_boundaries: 319`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 283`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 130`, Documentation Blocks `doc: 53`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.782
  * `Betweenness (structural):` 0.000578 | `Closeness (structural):` 0.270092
  * `Imports (Out-Degree: 29):` __future__, collections.abc, contextlib, numpy, pandas, pandas._libs.indexing, pandas._libs.lib, pandas._typing...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `pandas/io/formats/format.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.773)
- **Top Global Matches:** file_cluster_12: 7.773, file_cluster_4: 8.453, file_cluster_5: 8.734
- **Magnitude:** 1868.46 | **LOC:** 2077 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **35**; blast radius 5.614; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (51.6%)
- **Documentation Coverage:** 77.4436% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_result_as_array` **(Compute Cores)** (Impact: 56.0)
    * *Intent:* """ Returns the float values converted into strings using the parameters given at initialisation, as...
  * `format_array` **(Many-Argument Workhorses)** (Impact: 42.3)
    * *Intent:* # ---------------------------------------------------------------------- # Array formatters
  * `_format_strings` **(Stateful Encapsulated Methods)** (Impact: 41.6)
  * `_value_formatter` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `_make_fixed_width` **(Stateful Encapsulated Methods)** (Impact: 28.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 298 instances
* *State Mutation (weighted view):* 964
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 263`, Structural Keywords (return/def/void/export) `structural_boundaries: 300`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 368`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 46`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.614
  * `Betweenness (structural):` 0.002402 | `Closeness (structural):` 0.306175
  * `Imports (Out-Degree: 31):` __future__, collections.abc, contextlib, csv, decimal, functools, io, math...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `pandas/_libs/tslibs/timedeltas.pyx` (PYTHON | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.331)
- **Top Global Matches:** file_cluster_4: 6.331, file_cluster_6: 7.741, file_cluster_12: 13.528
- **Magnitude:** 1855.74 | **LOC:** 2781 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 0.286; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.4%), Complexity Load (formerly Cognitive Load) (70.0%)
- **Documentation Coverage:** 57.7236% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `array_to_timedelta64` **(Many-Argument Workhorses)** (Impact: 136.3)
  * `__new__` **(Many-Argument Workhorses)** (Impact: 97.0)
  * `parse_timedelta_string` **(Compute Cores)** (Impact: 83.4)
    * *Intent:* """ Parse a regular format timedelta string. Return an int64_t (in ns) or raise a ValueError on an i...
  * `parse_iso_format_string` **(Compute Cores)** (Impact: 52.1)
    * *Intent:* """ Extracts and cleanses the appropriate values from a match object with groups for each component ...
  * `__richcmp__` **(Many-Argument Workhorses)** (Impact: 40.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 266 instances
* *State Mutation (weighted view):* 851
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 310`, Structural Keywords (return/def/void/export) `structural_boundaries: 288`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 319`, TODO / Stub Markers `planned_debt: 16`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 36`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.286
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.215832
  * `Imports (Out-Degree: 9):` collections, numpy, pandas._libs.tslibs.fields, pandas._libs.tslibs.np_datetime, pandas._libs.tslibs.offsets, pandas._libs.tslibs.timestamps, pandas.errors, pandas.util._decorators...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `pandas/_libs/arrays.pyi` (PYTHON) | Magnitude: 49.04 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Public / Exported Surface (api: 18), Calls & Signatures With Arguments (args: 17)
- `pandas/core/arrays/arrow/_arrow_utils.py` (PYTHON) | Magnitude: 40.6 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13), State Mutation (state_mutation: 12)
- `pandas/util/_test_decorators.py` (PYTHON) | Magnitude: 29.3 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Test Assertions (test: 14), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `pandas/tests/groupby/aggregate/test_cython.py` (PYTHON) | Magnitude: 250.42 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 290), Variable Declarations (core_var_decl: 101), snake_case Names (design_snake_case: 101), State Mutation (state_mutation: 86)
- `pandas/tests/io/excel/test_style.py` (PYTHON) | Magnitude: 159.54 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 235), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Variable Declarations (core_var_decl: 72), snake_case Names (design_snake_case: 72)
- `pandas/tests/copy_view/test_functions.py` (PYTHON) | Magnitude: 162.84 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 220), Structural Keywords (return/def/void/export) (structural_boundaries: 106), State Mutation (state_mutation: 95), Defensive Checks (assert/try/guards) (safety: 81)
- `pandas/tests/io/formats/style/test_non_unique.py` (PYTHON) | Magnitude: 62.14 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 25)
- `pandas/tests/frame/indexing/test_mask.py` (PYTHON) | Magnitude: 98.98 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Variable Declarations (core_var_decl: 58), snake_case Names (design_snake_case: 58), State Mutation (state_mutation: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pandas/tests/strings/test_get_dummies.py` (PYTHON) | Magnitude: 33.14 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 25), State Mutation (state_mutation: 17)
- `pandas/tests/arrays/period/test_astype.py` (PYTHON) | Magnitude: 42.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18)
- `pandas/tests/groupby/transform/test_numba.py` (PYTHON) | Magnitude: 202.8 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Variable Declarations (core_var_decl: 106), snake_case Names (design_snake_case: 106), State Mutation (state_mutation: 75)
- `pandas/tests/series/methods/test_dtypes.py` (PYTHON) | Magnitude: 4.0 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 3), Defensive Checks (assert/try/guards) (safety: 2), Public / Exported Surface (api: 2)
- `pandas/tests/copy_view/index/test_periodindex.py` (PYTHON) | Magnitude: 21.34 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pandas/core/dtypes/base.py` (PYTHON) | Magnitude: 164.18 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Structural Keywords (return/def/void/export) (structural_boundaries: 112), Calls & Signatures With Arguments (args: 36), Function Declarations (func_start: 36)
- `pandas/util/_tester.py` (PYTHON) | Magnitude: 28.52 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9)
- `pandas/io/json/_json.py` (PYTHON) | Magnitude: 1134.58 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 931), Variable Declarations (core_var_decl: 301), snake_case Names (design_snake_case: 220), Structural Keywords (return/def/void/export) (structural_boundaries: 186)
- `scripts/validate_exception_location.py` (PYTHON) | Magnitude: 73.86 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 17)
- `pandas/tests/indexes/categorical/test_category.py` (PYTHON) | Magnitude: 206.94 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 303), Variable Declarations (core_var_decl: 111), snake_case Names (design_snake_case: 111), State Mutation (state_mutation: 96)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pandas/tests/io/formats/test_console.py` (PYTHON) | Magnitude: 22.74 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 9), Test Assertions (test: 7)
- `pandas/tests/arrays/categorical/test_astype.py` (PYTHON) | Magnitude: 113.84 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Variable Declarations (core_var_decl: 59), snake_case Names (design_snake_case: 59), State Mutation (state_mutation: 49)
- `pandas/tests/arrays/floating/test_repr.py` (PYTHON) | Magnitude: 21.4 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 18), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 8)
- `pandas/tests/extension/test_datetime.py` (PYTHON) | Magnitude: 101.86 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 28)
- `pandas/tests/groupby/methods/test_size.py` (PYTHON) | Magnitude: 77.7 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 31), State Mutation (state_mutation: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `pandas/core/col.py` (PYTHON) | Magnitude: 292.2 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 263), Structural Keywords (return/def/void/export) (structural_boundaries: 116), Variable Declarations (core_var_decl: 68), snake_case Names (design_snake_case: 67)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pandas/tests/copy_view/test_astype.py` (PYTHON) | Magnitude: 129.0 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), State Mutation (state_mutation: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 51)
- `pandas/tests/groupby/test_index_as_string.py` (PYTHON) | Magnitude: 50.76 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `pandas/tests/series/methods/test_value_counts.py` (PYTHON) | Magnitude: 108.66 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Variable Declarations (core_var_decl: 95), snake_case Names (design_snake_case: 95), State Mutation (state_mutation: 62)
- `pandas/tests/indexes/multi/test_duplicates.py` (PYTHON) | Magnitude: 201.22 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 224), Variable Declarations (core_var_decl: 104), snake_case Names (design_snake_case: 104), State Mutation (state_mutation: 89)
- `pandas/io/sas/sasreader.py` (PYTHON) | Magnitude: 82.14 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 34), snake_case Names (design_snake_case: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pandas/core/flags.py` (PYTHON) | Magnitude: 45.38 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 8), Branches & Conditionals (branch: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `pandas/api/typing/__init__.py` (PYTHON) | Magnitude: 18.04 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Math & Scientific Calls (scientific: 11), Imports & Includes (import: 11)
- `pandas/io/api.py` (PYTHON) | Magnitude: 18.2 | Delta: **0.186** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Math & Scientific Calls (scientific: 16), Imports & Includes (import: 16)
- `pandas/core/arrays/__init__.py` (PYTHON) | Magnitude: 17.84 | Delta: **0.211** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 30), Space Indentation (indent_spaces: 23), Math & Scientific Calls (scientific: 15), Imports & Includes (import: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pandas/core/api.py` (PYTHON) | Magnitude: 19.64 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Math & Scientific Calls (scientific: 26), Imports & Includes (import: 26)
- `pandas/tests/series/methods/test_get_numeric_data.py` (PYTHON) | Magnitude: 16.06 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), State Mutation (state_mutation: 11), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `pandas/tests/arrays/categorical/test_warnings.py` (PYTHON) | Magnitude: 5.62 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 8), Test Assertions (test: 3), Imports & Includes (import: 3)
- `pandas/tests/frame/methods/test_iterrows.py` (PYTHON) | Magnitude: 6.76 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `pandas/tests/series/methods/test_nunique.py` (PYTHON) | Magnitude: 11.12 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `pandas/core/computation/align.py` (PYTHON) | Magnitude: 213.94 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Variable Declarations (core_var_decl: 40), State Mutation (state_mutation: 39)
- `pandas/tests/dtypes/cast/test_promote.py` (PYTHON) | Magnitude: 357.18 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 298), Variable Declarations (core_var_decl: 114), snake_case Names (design_snake_case: 114), State Mutation (state_mutation: 110)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `pandas/io/excel/_calamine.py` (PYTHON) | Magnitude: 62.16 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Branches & Conditionals (branch: 11), Imports & Includes (import: 10)
- `pandas/_testing/contexts.py` (PYTHON) | Magnitude: 60.66 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Imports & Includes (import: 14), Branches & Conditionals (branch: 11)
- `pandas/io/sql.py` (PYTHON) | Magnitude: 1740.24 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1646), Variable Declarations (core_var_decl: 584), snake_case Names (design_snake_case: 465), Structural Keywords (return/def/void/export) (structural_boundaries: 398)
- `scripts/validate_min_versions_in_sync.py` (PYTHON) | Magnitude: 392.1 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), State Mutation (state_mutation: 109), Variable Declarations (core_var_decl: 90), snake_case Names (design_snake_case: 82)
- `pandas/io/json/_normalize.py` (PYTHON) | Magnitude: 520.58 | Delta: **0.175** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 248), Variable Declarations (core_var_decl: 86), Branches & Conditionals (branch: 78), snake_case Names (design_snake_case: 76)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pandas/tests/extension/base/__init__.py` (PYTHON) | Magnitude: 16.94 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Space Indentation (indent_spaces: 26), Math & Scientific Calls (scientific: 17), Imports & Includes (import: 17)
- `pandas/io/formats/console.py` (PYTHON) | Magnitude: 40.9 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Defensive Checks (assert/try/guards) (safety: 7), State Mutation (state_mutation: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `pandas/tests/indexing/test_na_indexing.py` (PYTHON) | Magnitude: 75.14 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 19), State Mutation (state_mutation: 18)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `pandas/_libs/tslibs/offsets.pyx` -> Churn: **92.0%** | Cog Load: 45.8219% | Debt: 78.8108%
- `pandas/core/frame.py` -> Churn: **72.93%** | Cog Load: 61.576% | Debt: 8.4633%
- `pandas/core/generic.py` -> Churn: **69.02%** | Cog Load: 66.3956% | Debt: 8.2344%
- `pandas/_libs/tslibs/period.pyx` -> Churn: **60.75%** | Cog Load: 64.7238% | Debt: 8.3409%
- `pandas/core/arrays/period.py` -> Churn: **59.45%** | Cog Load: 54.4224% | Debt: 8.6565%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `pandas/_libs/tslibs/offsets.pyx` -> **Tuhin Sharma** (93.1% isolated ownership) | Magnitude: 3582.6
- `pandas/_libs/groupby.pyx` -> **jbrockmendel** (100.0% isolated ownership) | Magnitude: 2660.1
- `pandas/io/sql.py` -> **Thierry Moisan** (100.0% isolated ownership) | Magnitude: 1740.24
- `pandas/tests/arithmetic/test_timedelta64.py` -> **jbrockmendel** (100.0% isolated ownership) | Magnitude: 1701.26
- `pandas/tests/frame/test_stack_unstack.py` -> **Álvaro Kothe** (100.0% isolated ownership) | Magnitude: 1608.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pandas/core/generic.py` -> **Severity: 1.986** (Bridge: 0.0199 * Flux: 100.0%)
- `pandas/core/frame.py` -> **Severity: 1.567** (Bridge: 0.0157 * Flux: 100.0%)
- `pandas/__init__.py` -> **Severity: 0.909** (Bridge: 0.0348 * Flux: 26.0859%)
- `pandas/_typing.py` -> **Severity: 0.85** (Bridge: 0.0205 * Flux: 41.5116%)
- `pandas/core/dtypes/dtypes.py` -> **Severity: 0.804** (Bridge: 0.008 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pandas/__init__.py` -> **Severity: 30.802** (Embedded: 0.5795 * Error Risk: 53.1537%)
- `pandas/core/col.py` -> **Severity: 28.175** (Embedded: 0.3323 * Error Risk: 84.7785%)
- `pandas/io/formats/printing.py` -> **Severity: 27.762** (Embedded: 0.3111 * Error Risk: 89.2254%)
- `pandas/_config/config.py` -> **Severity: 26.053** (Embedded: 0.3202 * Error Risk: 81.3718%)
- `pandas/util/_decorators.py` -> **Severity: 25.463** (Embedded: 0.3415 * Error Risk: 74.5624%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pandas/_typing.py` -> **Severity: 7636.6** (Blast Radius: 76.366 * Doc Risk: 100.0%)
- `pandas/util/_decorators.py` -> **Severity: 1392.16** (Blast Radius: 17.402 * Doc Risk: 80.0%)
- `pandas/_libs/tslibs/offsets.pyi` -> **Severity: 1090.4** (Blast Radius: 10.904 * Doc Risk: 100.0%)
- `pandas/util/version/__init__.py` -> **Severity: 1041.4** (Blast Radius: 10.414 * Doc Risk: 100.0%)
- `pandas/_testing/asserters.py` -> **Severity: 964.634** (Blast Radius: 13.46 * Doc Risk: 71.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 55 literal sites + 1 sites through wrappers = 56
- **`panics_and_aborts`:** 3349 literal sites + 5 sites through wrappers = 3354

- `freq_to_dtype_code` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `pandas/_libs/tslibs/period.pyx`
- `_get_unicode_name` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pandas/io/sql.py`
- `get_writer` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pandas/io/excel/_util.py`
- `write_legacy_pickles` (function, debug_prints, primitive): 1 call sites in 1 files -- `pandas/tests/io/generate_legacy_storage_files.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 136595 call pairs -- scoped 36.6%, unique 0.0%, ambiguous 34.1%, external 29.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 136547 | 36.6% | 0.0% | 34.1% | 29.3% |
| c | 24 | 66.7% | 0.0% | 0.0% | 33.3% |
| html | 14 | 7.1% | 0.0% | 0.0% | 92.9% |
| shell | 10 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1456 source files by call graph, 7 headers by include count, 450 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pandas/_testing/asserters.py` | 765 (+16 possible) | 9796 | 9986 |
| `pandas/core/series.py` | 509 (+365 possible) | 4271 | 4793 |
| `pandas/core/indexes/base.py` | 432 (+49 possible) | 2053 | 8380 |
| `pandas/core/indexes/datetimes.py` | 301 (+42 possible) | 1625 | 133 |
| `pandas/core/strings/accessor.py` | 245 (+7 possible) | 688 | 776 |

| Header | Files that include it |
|---|---|
| `pandas/_libs/include/pandas/parser/tokenizer.h` | 2 |
| `pandas/_libs/include/pandas/datetime/date_conversions.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 907 | 907 | 0 |
| dateutil | 41 | 43 | 0 |
| matplotlib | 17 | 56 | 0 |
| hypothesis | 13 | 15 | 0 |
| scipy | 11 | 11 | 0 |
| IPython | 6 | 7 | 0 |
| fsspec | 4 | 6 | 0 |
| odf | 4 | 16 | 0 |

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
