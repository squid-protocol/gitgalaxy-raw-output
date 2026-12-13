# ARCHITECTURAL_BRIEF: exceptiongroup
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
- **Scope:** 17 analyzed artifact(s), 2376 LOC.
- **Load-bearing artifact:** `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py` -- 11 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `exceptiongroup-1.3.1/tests/test_formatting.py` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` at magnitude 769.14 (structural weight, not risk).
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
| Total Artifacts | 23 |
| Analyzed Artifacts (Scanned) | 17 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 2376 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 73.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0954 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6287 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5357 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 17 | 2376 | 100.0% |

## 4.1 SOURCE ENCODINGS
All 17 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 29%, Data / Markup / Trivial 18%, Declarative / Non-Code 18%, Large Core Modules (3) 18%, Generic / Templated Code Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 17 | 100.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `.rst`: 2x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 94.7 | 28.6 | 24.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.9 | 47.7 | 54.3 | 63.2 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 62.2 | 5.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 2.3 | 0.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 61.2 | 14.6 | 9.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 16.8 | 1.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 35.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.1 | 94.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 28 | 9 | 4 | `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` |
| cleanup | 70 | 6 | 20 | `exceptiongroup-1.3.1/tests/test_formatting.py` |
| guards | 375 | 11 | 69 | `exceptiongroup-1.3.1/tests/test_catch_py311.py` |
| danger | 187 | 14 | 25 | `exceptiongroup-1.3.1/tests/test_exceptions.py` |
| concurrency | 23 | 3 | 1 | `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` |
| connectivity | 190 | 13 | 20 | `exceptiongroup-1.3.1/tests/test_exceptions.py` |
| io | 5 | 2 | 0 | `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 7 | 2 | 0 | `exceptiongroup-1.3.1/tests/test_apport_monkeypatching.py` |
| time | 0 | 0 | 0 | - |
| serialization | 2 | 2 | 0 | `exceptiongroup-1.3.1/tests/dummyscript.py` |
| regex | 0 | 0 | 0 | - |
| events | 9 | 1 | 0 | `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` |
| tests | 311 | 6 | 26 | `exceptiongroup-1.3.1/tests/test_exceptions.py` |
| docs | 7 | 6 | 1 | `exceptiongroup-1.3.1/tests/test_exceptions.py` |
| debt | 12 | 5 | 2 | `exceptiongroup-1.3.1/tests/test_apport_monkeypatching.py` |
| mutation | 893 | 15 | 144 | `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` |
| dead_code | 88 | 6 | 14 | `exceptiongroup-1.3.1/tests/test_exceptions.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` (Hits: 3)
- `exceptiongroup-1.3.1/tests/dummyscript.py` (Hits: 2)
- `exceptiongroup-1.3.1/src/exceptiongroup/__init__.py` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_exceptions.py** (`exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py`) — 11 inbound connections
2. **__init__.py** (`exceptiongroup-1.3.1/src/exceptiongroup/__init__.py`) — 8 inbound connections
3. **_suppress.py** (`exceptiongroup-1.3.1/src/exceptiongroup/_suppress.py`) — 3 inbound connections
4. **_formatting.py** (`exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py`) — 2 inbound connections
5. **_catch.py** (`exceptiongroup-1.3.1/src/exceptiongroup/_catch.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_formatting.py** (`exceptiongroup-1.3.1/tests/test_formatting.py`) — 12 outbound dependencies
2. **_formatting.py** (`exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py`) — 10 outbound dependencies
3. **__init__.py** (`exceptiongroup-1.3.1/src/exceptiongroup/__init__.py`) — 9 outbound dependencies
4. **_catch.py** (`exceptiongroup-1.3.1/src/exceptiongroup/_catch.py`) — 8 outbound dependencies
5. **_exceptions.py** (`exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py`) -> Impact: **133.6** | LOC: 142
- `format` **(Many-Argument Workhorses)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py`) -> Impact: **76.0** | LOC: 88
- `_levenshtein_distance` **(Many-Argument Workhorses)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py`) -> Impact: **47.0** | LOC: 59
  * *Intent:* # A Python implementation of Python/suggestions.c:levenshtein_distance. # Both strings are the same if a == b: return 0 # Trim away common affixes pre...
- `split_exception_group` **(Many-Argument Workhorses)** (@ `exceptiongroup-1.3.1/tests/test_exceptions.py`) -> Impact: **39.1** | LOC: 62
  * *Intent:* """Split an EG and do some sanity checks on the result"""
- `handle_exception` **(Defensive Guards)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_catch.py`) -> Impact: **29.9** | LOC: 44
- `__new__` **(Defensive Guards)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py`) -> Impact: **29.9** | LOC: 39
- `_compute_suggestion_error` **(Stateful Encapsulated Methods)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py`) -> Impact: **28.3** | LOC: 47
- `format_exception_only` **(Defensive Guards)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py`) -> Impact: **20.8** | LOC: 35
  * *Intent:* """Format the exception part of the traceback. The return value is a generator of strings, each ending in a newline. Normally, the generator emits a s...
- `subgroup` **(Compute Cores)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py`) -> Impact: **20.7** | LOC: 32
- `split` **(Generic / Templated Code)** (@ `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py`) -> Impact: **19.8** | LOC: 49

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `exceptiongroup-1.3.1/src/exceptiongroup` | 6 | 1232.12 | 60.36% | 15.9% |
| `exceptiongroup-1.3.1/tests` | 11 | 1084.32 | 11.25% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `exceptiongroup-1.3.1/src/exceptiongroup/_suppress.py` -> **62.2459%** Exposure
- `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py` -> **33.1493%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` -> **100.0%** Exposure
- `exceptiongroup-1.3.1/src/exceptiongroup/_version.py` -> **99.9997%** Exposure
- `exceptiongroup-1.3.1/src/exceptiongroup/_catch.py` -> **99.9964%** Exposure
- `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py` -> **99.9917%** Exposure
- `exceptiongroup-1.3.1/src/exceptiongroup/__init__.py` -> **99.9665%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `exceptiongroup-1.3.1/tests/test_exceptions.py` -> **46** Orphaned Functions | **2** Duplicates
- `exceptiongroup-1.3.1/tests/test_formatting.py` -> **16** Orphaned Functions | **0** Duplicates
- `exceptiongroup-1.3.1/tests/test_catch.py` -> **14** Orphaned Functions | **0** Duplicates
- `exceptiongroup-1.3.1/tests/test_catch_py311.py` -> **10** Orphaned Functions | **0** Duplicates
- `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py` -> **0** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `75` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.502)
- **Top Global Matches:** file_cluster_6: 9.502, file_cluster_4: 12.209, file_cluster_5: 17.231
- **Magnitude:** 769.14 | **LOC:** 603 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 62.083; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Guard Balance (formerly Safety Score) (84.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 133.6)
  * `format` **(Many-Argument Workhorses)** (Impact: 76.0)
  * `_levenshtein_distance` **(Many-Argument Workhorses)** (Impact: 47.0)
    * *Intent:* # A Python implementation of Python/suggestions.c:levenshtein_distance. # Both strings are the same ...
  * `_compute_suggestion_error` **(Stateful Encapsulated Methods)** (Impact: 28.3)
  * `format_exception_only` **(Defensive Guards)** (Impact: 20.8)
    * *Intent:* """Format the exception part of the traceback. The return value is a generator of strings, each endi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 388
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 144`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 62.083
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.316406
  * `Imports (Out-Degree: 1):` ._exceptions, __future__, apport_python_hook, collections.abc, functools, sys, textwrap, traceback...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `exceptiongroup-1.3.1/tests/test_exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.295)
- **Top Global Matches:** file_cluster_12: 7.295, file_cluster_15: 9.688, file_cluster_7: 10.283
- **Magnitude:** 522.02 | **LOC:** 889 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 30.563; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.4%), Complexity Load (formerly Cognitive Load) (31.8%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 95.8042% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `split_exception_group` **(Many-Argument Workhorses)** (Impact: 39.1)
    * *Intent:* """Split an EG and do some sanity checks on the result"""
  * `assertMatchesTemplate` **(Many-Argument Workhorses)** (Impact: 12.3)
    * *Intent:* """Assert that the exception matches the template A template describes the shape of exc. If exc is a...
  * `test_split_by_type` **(Defensive Guards)** (Impact: 10.7)
  * `leaf_generator` **(Defensive Guards)** (Impact: 9.3)
  * `test_basics_split_by_type__match` **(Compute Cores)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 123`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 87`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 2`, Test Assertions `test: 231`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` collections.abc, exceptiongroup, platform, pytest, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/tests/test_formatting.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.773)
- **Top Global Matches:** file_cluster_12: 6.773, file_cluster_7: 8.382, file_cluster_5: 9.441
- **Magnitude:** 314.62 | **LOC:** 578 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 30.563; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.1%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_print_exception` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `test_format_exception` **(Defensive Guards)** (Impact: 15.1)
  * `test_format_nested` **(Defensive Guards)** (Impact: 11.5)
  * `test_format_exception_only` **(Defensive Guards)** (Impact: 11.2)
  * `test_print_exc` **(Many-Argument Workhorses)** (Impact: 10.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 46 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 69`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` _pytest.capture, _pytest.fixtures, _pytest.monkeypatch, exceptiongroup, pathlib, pickle, pytest, subprocess...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.381)
- **Top Global Matches:** file_cluster_5: 6.381, file_cluster_0: 8.631, file_cluster_12: 8.996
- **Magnitude:** 256.86 | **LOC:** 337 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **7**; blast radius 289.666; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.8%), Guard Balance (formerly Safety Score) (62.3%), Connectivity (formerly Api Exposure) (61.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Defensive Guards)** (Impact: 29.9)
  * `subgroup` **(Compute Cores)** (Impact: 20.7)
  * `split` **(Generic / Templated Code)** (Impact: 19.8)
  * `get_condition_filter` **(Defensive Guards)** (Impact: 12.1)
  * `add_note` **(Defensive Guards)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 32`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 289.666
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.692308
  * `Imports (Out-Degree: 0):` __future__, collections.abc, functools, inspect, sys, typing, typing_extensions
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `exceptiongroup-1.3.1/src/exceptiongroup/_catch.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.84)
- **Top Global Matches:** file_cluster_6: 12.84, file_cluster_8: 16.358, file_cluster_4: 17.595
- **Magnitude:** 110.28 | **LOC:** 139 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 53.423; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (70.3%), Guard Balance (formerly Safety Score) (69.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_exception` **(Defensive Guards)** (Impact: 29.9)
  * `catch` **(Defensive Guards)** (Impact: 19.1)
  * `__exit__` **(Defensive Guards)** (Impact: 14.7)
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.8)
  * `__enter__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 53.423
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.297794
  * `Imports (Out-Degree: 1):` ._exceptions, __future__, collections.abc, contextlib, inspect, sys, types, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `exceptiongroup-1.3.1/tests/test_catch.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.922)
- **Top Global Matches:** file_cluster_12: 7.922, file_cluster_7: 8.432, file_cluster_5: 9.884
- **Magnitude:** 80.98 | **LOC:** 223 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 30.563; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (21.1%), Concurrency Surface (formerly Concurrency) (16.8%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_catch_ungrouped` **(Defensive Guards)** (Impact: 3.3)
  * `test_bare_raise_in_handler` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Test that a bare "raise" "middle" ecxeption group gets discarded."""
  * `test_catch_group` **(Defensive Guards)** (Impact: 2.5)
  * `test_catch_no_match` **(Defensive Guards)** (Impact: 2.5)
  * `test_catch_single_no_match` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 1`, Test Assertions `test: 29`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` exceptiongroup, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/tests/test_catch_py311.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.25)
- **Top Global Matches:** file_cluster_7: 7.25, file_cluster_12: 8.795, file_cluster_5: 9.778
- **Magnitude:** 62.1 | **LOC:** 191 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 30.563; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (16.1%), Connectivity (formerly Api Exposure) (9.1%), Complexity Load (formerly Cognitive Load) (8.7%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_catch_ungrouped` **(Defensive Guards)** (Impact: 3.2)
  * `test_catch_no_match` **(Defensive Guards)** (Impact: 2.6)
  * `test_catch_group` **(Defensive Guards)** (Impact: 2.5)
  * `test_catch_single_no_match` **(Defensive Guards)** (Impact: 2.5)
  * `test_catch_nested_group` **(Defensive Guards)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 1`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` exceptiongroup, pytest, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/tests/test_apport_monkeypatching.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.066)
- **Top Global Matches:** file_cluster_12: 8.066, file_cluster_13: 9.366, file_cluster_7: 9.434
- **Magnitude:** 37.24 | **LOC:** 68 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 30.563; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.0%), Connectivity (formerly Api Exposure) (5.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_script` **(Type Conversions)** (Impact: 5.4)
  * `test_apport_excepthook_monkeypatch_interaction` **(Annotated & Test Methods)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, exceptiongroup, os, pathlib, pytest, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/src/exceptiongroup/_version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.02)
- **Top Global Matches:** file_cluster_0: 5.02, file_cluster_2: 5.716, file_cluster_17: 6.941
- **Magnitude:** 35.52 | **LOC:** 35 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 53.423; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.2%), Complexity Load (formerly Cognitive Load) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.423
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.297794
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `exceptiongroup-1.3.1/src/exceptiongroup/_suppress.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.655)
- **Top Global Matches:** file_cluster_5: 7.655, file_cluster_12: 8.532, file_cluster_7: 10.375
- **Magnitude:** 30.54 | **LOC:** 56 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 70.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Debt Markers (formerly Tech Debt) (62.2%), Guard Balance (formerly Safety Score) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__exit__` **(Many-Argument Workhorses)** (Impact: 12.6)
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.8)
  * `__enter__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 70.742
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.3375
  * `Imports (Out-Degree: 1):` ._exceptions, __future__, contextlib, sys, types, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `exceptiongroup-1.3.1/src/exceptiongroup/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.39)
- **Top Global Matches:** file_cluster_7: 5.39, file_cluster_12: 7.091, file_cluster_5: 8.342
- **Magnitude:** 29.78 | **LOC:** 47 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 134.474; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 134.474
  * `Betweenness (structural):` 0.125 | `Closeness (structural):` 0.5
  * `Imports (Out-Degree: 5):` ._catch, ._exceptions, ._formatting, ._suppress, ._version, contextlib, os, sys...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `exceptiongroup-1.3.1/tests/dummyscript.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.851)
- **Top Global Matches:** file_cluster_2: 6.851, file_cluster_17: 7.682, file_cluster_13: 7.994
- **Magnitude:** 15.68 | **LOC:** 13 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 30.563; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pickle, sys, traceback
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.798)
- **Top Global Matches:** file_cluster_2: 3.798, file_cluster_17: 5.381, file_cluster_13: 5.967
- **Magnitude:** 14.56 | **LOC:** 5 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 30.563; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/tests/apport_excepthook.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.635)
- **Top Global Matches:** file_cluster_7: 6.635, file_cluster_14: 7.158, file_cluster_5: 10.551
- **Magnitude:** 14.12 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 30.563; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` apport_python_hook, exceptiongroup, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/tests/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/tests/check_types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.177)
- **Top Global Matches:** file_cluster_12: 7.177, file_cluster_7: 7.372, file_cluster_5: 9.448
- **Magnitude:** 9.98 | **LOC:** 42 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 30.563; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.6%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `value_key_err_handler` **(Parameter Forwarders)** (Impact: 3.0)
    * *Intent:* # code snippets from the README
  * `runtime_err_handler` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` exceptiongroup, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `exceptiongroup-1.3.1/tests/test_suppress.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.782)
- **Top Global Matches:** file_cluster_15: 8.782, file_cluster_11: 8.885, file_cluster_13: 8.944
- **Magnitude:** 2.5 | **LOC:** 17 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 30.563; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%), Complexity Load (formerly Cognitive Load) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_suppress_exception` **(Defensive Guards)** (Impact: 1.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 30.563
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` exceptiongroup, pytest, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `exceptiongroup-1.3.1/tests/test_suppress.py` (PYTHON) | Magnitude: 2.5 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 5), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `exceptiongroup-1.3.1/src/exceptiongroup/__init__.py` -> **Severity: 12.496** (Bridge: 0.125 * Flux: 99.9665%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py` -> **Severity: 43.126** (Embedded: 0.6923 * Error Risk: 62.2932%)
- `exceptiongroup-1.3.1/src/exceptiongroup/__init__.py` -> **Severity: 31.624** (Embedded: 0.5 * Error Risk: 63.2477%)
- `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` -> **Severity: 26.874** (Embedded: 0.3164 * Error Risk: 84.9343%)
- `exceptiongroup-1.3.1/src/exceptiongroup/_catch.py` -> **Severity: 20.689** (Embedded: 0.2978 * Error Risk: 69.4737%)
- `exceptiongroup-1.3.1/src/exceptiongroup/_suppress.py` -> **Severity: 18.985** (Embedded: 0.3375 * Error Risk: 56.2528%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py` -> **Severity: 28966.6** (Blast Radius: 289.666 * Doc Risk: 100.0%)
- `exceptiongroup-1.3.1/src/exceptiongroup/_suppress.py` -> **Severity: 7074.2** (Blast Radius: 70.742 * Doc Risk: 100.0%)
- `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` -> **Severity: 5690.944** (Blast Radius: 62.083 * Doc Risk: 91.6667%)
- `exceptiongroup-1.3.1/src/exceptiongroup/_catch.py` -> **Severity: 5342.3** (Blast Radius: 53.423 * Doc Risk: 100.0%)
- `exceptiongroup-1.3.1/tests/check_types.py` -> **Severity: 3056.3** (Blast Radius: 30.563 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 91 literal sites + 3 sites through wrappers = 94

- `exc` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `exceptiongroup-1.3.1/tests/test_exceptions.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 661 call pairs -- scoped 23.6%, unique 0.0%, ambiguous 4.1%, external 72.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 661 | 23.6% | 0.0% | 4.1% | 72.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 11 source files by call graph, 0 headers by include count, 6 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `exceptiongroup-1.3.1/src/exceptiongroup/_exceptions.py` | 11 | 61 | 48 |
| `exceptiongroup-1.3.1/src/exceptiongroup/_suppress.py` | 2 | 1 | 0 |
| `exceptiongroup-1.3.1/src/exceptiongroup/_formatting.py` | 1 | 9 | 20 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 6 | 6 | 0 |
| apport_python_hook | 2 | 2 | 0 |
| typing_extensions | 2 | 2 | 0 |
| _pytest | 1 | 3 | 0 |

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
