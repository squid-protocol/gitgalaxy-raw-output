# ARCHITECTURAL_BRIEF: cachetools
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
- **Scope:** 24 analyzed artifact(s), 3427 LOC.
- **Load-bearing artifact:** `cachetools-7.0.5/src/cachetools/__init__.py` -- 13 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `cachetools-7.0.5/src/cachetools/func.py` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `cachetools-7.0.5/src/cachetools/__init__.py` at magnitude 823.28 (structural weight, not risk).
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
| Total Artifacts | 33 |
| Analyzed Artifacts (Scanned) | 24 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 3427 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 72.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2047 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2938 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5143 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 20 | 3427 | 83.3% |
| PLAINTEXT | 4 | 0 | 16.7% |

## 4.1 SOURCE ENCODINGS
All 24 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 25%, Parameter Forwarders Files 25%, Data / Markup / Trivial 21%, Callbacks & Closures Files 8%, Compute Cores Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 20 | 83.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 16.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `.rst`: 3x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 82.5 | 28.0 | 28.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 24.1 | 76.5 | 46.1 | 42.1 | 64.4 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.8 | 14.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 3.5 | 56.6 | 18.0 | 9.9 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 14.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 30.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 82.7 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 64 | 9 | 4 | `cachetools-7.0.5/tests/test_tlru.py` |
| cleanup | 121 | 13 | 20 | `cachetools-7.0.5/src/cachetools/__init__.py` |
| guards | 184 | 10 | 35 | `cachetools-7.0.5/src/cachetools/_cachedmethod.py` |
| danger | 50 | 8 | 6 | `cachetools-7.0.5/src/cachetools/__init__.py` |
| concurrency | 36 | 6 | 8 | `cachetools-7.0.5/tests/test_tlru.py` |
| connectivity | 340 | 20 | 37 | `cachetools-7.0.5/tests/test_cachedmethod.py` |
| io | 2 | 1 | 0 | `cachetools-7.0.5/docs/conf.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 9 | 3 | 1 | `cachetools-7.0.5/tests/test_ttl.py` |
| serialization | 8 | 2 | 0 | `cachetools-7.0.5/tests/__init__.py` |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 1419 | 14 | 191 | `cachetools-7.0.5/tests/test_cachedmethod.py` |
| docs | 49 | 8 | 6 | `cachetools-7.0.5/src/cachetools/__init__.py` |
| debt | 35 | 4 | 6 | `cachetools-7.0.5/src/cachetools/__init__.py` |
| mutation | 1355 | 20 | 141 | `cachetools-7.0.5/src/cachetools/__init__.py` |
| dead_code | 129 | 13 | 17 | `cachetools-7.0.5/tests/test_cachedmethod.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.2841**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `cachetools-7.0.5/docs/conf.py` (Hits: 2)
- `cachetools-7.0.5/MANIFEST.in` (Hits: 0)
- `cachetools-7.0.5/src/cachetools.egg-info/SOURCES.txt` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`cachetools-7.0.5/src/cachetools/__init__.py`) — 13 inbound connections
2. **__init__.py** (`cachetools-7.0.5/tests/__init__.py`) — 9 inbound connections
3. **keys.py** (`cachetools-7.0.5/src/cachetools/keys.py`) — 6 inbound connections
4. **_cachedmethod.py** (`cachetools-7.0.5/src/cachetools/_cachedmethod.py`) — 4 inbound connections
5. **_cached.py** (`cachetools-7.0.5/src/cachetools/_cached.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **func.py** (`cachetools-7.0.5/src/cachetools/func.py`) — 12 outbound dependencies
2. **__init__.py** (`cachetools-7.0.5/src/cachetools/__init__.py`) — 9 outbound dependencies
3. **test_cachedmethod.py** (`cachetools-7.0.5/tests/test_cachedmethod.py`) — 9 outbound dependencies
4. **test_cached.py** (`cachetools-7.0.5/tests/test_cached.py`) — 6 outbound dependencies
5. **test_threading.py** (`cachetools-7.0.5/tests/test_threading.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_wrapper` **(Many-Argument Workhorses)** (@ `cachetools-7.0.5/src/cachetools/_cached.py`) -> Impact: **43.9** | LOC: 31
- `_wrapper` **(Stateful Encapsulated Methods)** (@ `cachetools-7.0.5/src/cachetools/_cachedmethod.py`) -> Impact: **38.4** | LOC: 27
- `__get__` **(Defensive Guards)** (@ `cachetools-7.0.5/src/cachetools/_cachedmethod.py`) -> Impact: **19.9** | LOC: 39
- `expire` **(Stateful Encapsulated Methods)** (@ `cachetools-7.0.5/src/cachetools/__init__.py`) -> Impact: **16.7** | LOC: 23
  * *Intent:* """Remove expired items from the cache and return an iterable of the expired `(key, value)` pairs. """
- `cached` **(Defensive Guards)** (@ `cachetools-7.0.5/src/cachetools/__init__.py`) -> Impact: **16.1** | LOC: 29
  * *Intent:* """Decorator to wrap a function with a memoizing callable that saves results in a cache. """
- `cachedmethod` **(Defensive Guards)** (@ `cachetools-7.0.5/src/cachetools/__init__.py`) -> Impact: **15.8** | LOC: 23
  * *Intent:* """Decorator to wrap a method with a memoizing callable that saves results in a cache. """
- `test_missing` **(Compute Cores)** (@ `cachetools-7.0.5/tests/__init__.py`) -> Impact: **15.6** | LOC: 58
- `__setitem__` **(Compute Cores)** (@ `cachetools-7.0.5/src/cachetools/__init__.py`) -> Impact: **14.8** | LOC: 15
- `__init__` **(Stateful Encapsulated Methods)** (@ `cachetools-7.0.5/src/cachetools/_cachedmethod.py`) -> Impact: **11.8** | LOC: 9
- `decorator` **(Defensive Guards)** (@ `cachetools-7.0.5/src/cachetools/__init__.py`) -> Impact: **9.5** | LOC: 20

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `cachetools-7.0.5/src/cachetools` | 5 | 1561.46 | 57.32% | 58.68% |
| `cachetools-7.0.5/tests` | 14 | 1303.46 | 16.42% | 0.0% |
| `cachetools-7.0.5/docs` | 1 | 26.02 | 43.19% | 0.0% |
| `cachetools-7.0.5/src/cachetools.egg-info` | 3 | 3.0 | 0.0% | 0.0% |
| `cachetools-7.0.5` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `cachetools-7.0.5/src/cachetools/_cachedmethod.py` -> **99.798%** Exposure
- `cachetools-7.0.5/src/cachetools/_cached.py` -> **99.2529%** Exposure
- `cachetools-7.0.5/src/cachetools/__init__.py` -> **94.3702%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cachetools-7.0.5/src/cachetools/__init__.py` -> **100.0%** Exposure
- `cachetools-7.0.5/src/cachetools/_cached.py` -> **100.0%** Exposure
- `cachetools-7.0.5/src/cachetools/keys.py` -> **100.0%** Exposure
- `cachetools-7.0.5/docs/conf.py` -> **99.9999%** Exposure
- `cachetools-7.0.5/src/cachetools/_cachedmethod.py` -> **99.9999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `cachetools-7.0.5/tests/test_cachedmethod.py` -> **32** Orphaned Functions | **6** Duplicates
- `cachetools-7.0.5/tests/__init__.py` -> **20** Orphaned Functions | **0** Duplicates
- `cachetools-7.0.5/tests/test_cached.py` -> **17** Orphaned Functions | **0** Duplicates
- `cachetools-7.0.5/src/cachetools/__init__.py` -> **0** Orphaned Functions | **12** Duplicates
- `cachetools-7.0.5/src/cachetools/_cachedmethod.py` -> **0** Orphaned Functions | **11** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `63` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `cachetools-7.0.5/src/cachetools/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.369)
- **Top Global Matches:** file_cluster_12: 6.369, file_cluster_15: 7.469, file_cluster_16: 7.853
- **Magnitude:** 823.28 | **LOC:** 773 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **9**; blast radius 209.465; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.4%), Guard Balance (formerly Safety Score) (76.5%), Connectivity (formerly Api Exposure) (56.6%)
- **Documentation Coverage:** 76.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expire` **(Stateful Encapsulated Methods)** (Impact: 16.7)
    * *Intent:* """Remove expired items from the cache and return an iterable of the expired `(key, value)` pairs. "...
  * `cached` **(Defensive Guards)** (Impact: 16.1)
    * *Intent:* """Decorator to wrap a function with a memoizing callable that saves results in a cache. """
  * `cachedmethod` **(Defensive Guards)** (Impact: 15.8)
    * *Intent:* """Decorator to wrap a method with a memoizing callable that saves results in a cache. """
  * `__setitem__` **(Compute Cores)** (Impact: 14.8)
  * `decorator` **(Defensive Guards)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 103 instances
* *State Mutation (weighted view):* 389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 183`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 209.465
  * `Betweenness (structural):` 0.063241 | `Closeness (structural):` 0.568116
  * `Imports (Out-Degree: 3):` ._cached, ._cachedmethod, .keys, collections, collections.abc, functools, heapq, random...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `cachetools-7.0.5/src/cachetools/_cachedmethod.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.303)
- **Top Global Matches:** file_cluster_12: 7.303, file_cluster_16: 8.781, file_cluster_15: 9.585
- **Magnitude:** 358.62 | **LOC:** 420 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 94.033; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Complexity Load (formerly Cognitive Load) (82.1%), Guard Balance (formerly Safety Score) (63.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_wrapper` **(Stateful Encapsulated Methods)** (Impact: 38.4)
  * `__get__` **(Defensive Guards)** (Impact: 19.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `__set_name__` **(Stateful Encapsulated Methods)** (Impact: 6.4)
  * `_condition_info` **(C Struct Operations)** (Impact: 4.9)
    * *Intent:* # At least for now, the implementation prefers clarity and performance # over ease of maintenance, t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 89`, Duplicated Logic `duplicate_logic: 11`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 94.033
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.362319
  * `Imports (Out-Degree: 0):` functools, warnings, weakref
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `cachetools-7.0.5/tests/test_cachedmethod.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.405)
- **Top Global Matches:** file_cluster_10: 7.405, file_cluster_13: 7.56, file_cluster_15: 8.161
- **Magnitude:** 298.94 | **LOC:** 698 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (28.0%), Complexity Load (formerly Cognitive Load) (16.9%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 98.1308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decorator_lock_info` **(I/O & Config Routines)** (Impact: 4.8)
  * `test_decorator_cond_info` **(I/O & Config Routines)** (Impact: 4.8)
  * `test_decorator_lock_cond_info` **(I/O & Config Routines)** (Impact: 4.8)
  * `test_decorator_info` **(I/O & Config Routines)** (Impact: 4.1)
  * `test_decorator_immutable_dict` **(Annotated & Test Methods)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* State Mutation `state_mutation: 72`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 366`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .CountedCondition, .CountedLock, cachetools, fractions, gc, unittest, unittest.mock, warnings...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/src/cachetools/_cached.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.607)
- **Top Global Matches:** file_cluster_12: 7.607, file_cluster_4: 10.059, file_cluster_7: 10.069
- **Magnitude:** 236.56 | **LOC:** 260 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 85.404; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.3%), Complexity Load (formerly Cognitive Load) (82.5%), Guard Balance (formerly Safety Score) (67.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_wrapper` **(Many-Argument Workhorses)** (Impact: 43.9)
  * `_condition_info` **(Many-Argument Workhorses)** (Impact: 4.7)
    * *Intent:* # At least for now, the implementation prefers clarity and performance # over ease of maintenance, t...
  * `_locked_info` **(Stateful Encapsulated Methods)** (Impact: 4.2)
  * `_condition` **(Stateful Encapsulated Methods)** (Impact: 4.0)
  * `_unlocked_info` **(Stateful Encapsulated Methods)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 81`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 85.404
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.349379
  * `Imports (Out-Degree: 0):` functools
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `cachetools-7.0.5/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.866)
- **Top Global Matches:** file_cluster_15: 7.866, file_cluster_12: 8.012, file_cluster_10: 8.666
- **Magnitude:** 188.16 | **LOC:** 384 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **3**; blast radius 92.213; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.9%), Complexity Load (formerly Cognitive Load) (29.8%), Connectivity (formerly Api Exposure) (10.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_missing` **(Compute Cores)** (Impact: 15.6)
  * `test_pickle` **(I/O & Config Routines)** (Impact: 6.9)
  * `test_insert` **(I/O & Config Routines)** (Impact: 6.5)
  * `test_pickle_maxsize` **(Compute Cores)** (Impact: 4.8)
  * `_test_getsizeof` **(Stateful Encapsulated Methods)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 72`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 191`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 92.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.391304
  * `Imports (Out-Degree: 1):` pickle, sys, unittest
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `cachetools-7.0.5/tests/test_cached.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.644)
- **Top Global Matches:** file_cluster_15: 7.644, file_cluster_13: 7.816, file_cluster_2: 8.447
- **Magnitude:** 179.58 | **LOC:** 399 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (27.6%), Complexity Load (formerly Cognitive Load) (19.2%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `func` **(Defensive Guards)** (Impact: 6.3)
  * `test_decorator_typed` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_decorator` **(I/O & Config Routines)** (Impact: 2.7)
  * `test_decorator_lock_condition_info` **(I/O & Config Routines)** (Impact: 2.7)
  * `test_decorator_lock_info` **(Annotated & Test Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 66`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 239`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .CountedCondition, .CountedLock, cachetools, cachetools.keys, unittest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_tlru.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.651)
- **Top Global Matches:** file_cluster_10: 7.651, file_cluster_15: 8.24, file_cluster_13: 9.078
- **Magnitude:** 131.04 | **LOC:** 330 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.2%), Complexity Load (formerly Cognitive Load) (29.2%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ttu` **(Type Conversions)** (Impact: 5.2)
  * `test_ttu_heap_cleanup` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_ttu_expire` **(Type Conversions)** (Impact: 3.9)
  * `__call__` **(Parameter Forwarders)** (Impact: 3.0)
  * `test_ttu_lru` **(Annotated & Test Methods)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 61`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 165`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .CacheTestMixin, cachetools, math, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_ttl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.014)
- **Top Global Matches:** file_cluster_15: 8.014, file_cluster_13: 8.669, file_cluster_2: 8.932
- **Magnitude:** 96.52 | **LOC:** 246 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.8%), Complexity Load (formerly Cognitive Load) (26.9%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ttl` **(Type Conversions)** (Impact: 4.2)
  * `test_ttl_expire` **(Type Conversions)** (Impact: 3.9)
  * `__call__` **(Parameter Forwarders)** (Impact: 3.0)
  * `test_ttl_lru` **(I/O & Config Routines)** (Impact: 2.8)
  * `test_ttl_clear` **(I/O & Config Routines)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 118`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .CacheTestMixin, cachetools, datetime, math, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_classmethod.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.815)
- **Top Global Matches:** file_cluster_13: 6.815, file_cluster_10: 7.458, file_cluster_15: 8.252
- **Magnitude:** 86.42 | **LOC:** 152 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.9%), Connectivity (formerly Api Exposure) (10.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test` **(Annotated & Test Methods)** (Impact: 2.7)
  * `test_typed` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_locked` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_condition` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_clear` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 54`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` cachetools, threading, unittest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/src/cachetools/func.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.533)
- **Top Global Matches:** file_cluster_15: 6.533, file_cluster_10: 7.53, file_cluster_13: 7.554
- **Magnitude:** 78.04 | **LOC:** 106 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 37.562; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Concurrency Surface (formerly Concurrency) (91.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.7%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ttl_cache` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* """Decorator to wrap a function with a memoizing callable that saves up to `maxsize` results based o...
  * `rr_cache` **(Compute Cores)** (Impact: 8.6)
    * *Intent:* """Decorator to wrap a function with a memoizing callable that saves up to `maxsize` results based o...
  * `fifo_cache` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* """Decorator to wrap a function with a memoizing callable that saves up to `maxsize` results based o...
  * `lfu_cache` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* """Decorator to wrap a function with a memoizing callable that saves up to `maxsize` results based o...
  * `lru_cache` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* """Decorator to wrap a function with a memoizing callable that saves up to `maxsize` results based o...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.562
  * `Betweenness (structural):` 0.007905 | `Closeness (structural):` 0.043478
  * `Imports (Out-Degree: 2):` .FIFOCache, .LFUCache, .LRUCache, .RRCache, .TTLCache, .cached, .keys, functools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cachetools-7.0.5/tests/test_threading.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.051)
- **Top Global Matches:** file_cluster_13: 8.051, file_cluster_10: 8.31, file_cluster_15: 8.688
- **Magnitude:** 71.52 | **LOC:** 63 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (57.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cached_stampede` **(Compute Cores)** (Impact: 6.3)
  * `test_cachedmethod_stampede` **(Compute Cores)** (Impact: 6.3)
  * `func` **(Defensive Guards)** (Impact: 3.4)
  * `meth` **(Annotated & Test Methods)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 11`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` cachetools, os, threading, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/src/cachetools/keys.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.542)
- **Top Global Matches:** file_cluster_15: 6.542, file_cluster_16: 7.344, file_cluster_11: 7.971
- **Magnitude:** 64.96 | **LOC:** 67 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 115.853; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.3%), Connectivity (formerly Api Exposure) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 46.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `typedkey` **(Type Conversions)** (Impact: 9.2)
    * *Intent:* """Return a typed cache key for the specified hashable arguments."""
  * `hashkey` **(Type Conversions)** (Impact: 5.5)
    * *Intent:* """Return a cache key for the specified hashable arguments."""
  * `__hash__` **(Encapsulated Accessors)** (Impact: 3.7)
  * `__add__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__radd__` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 8`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 115.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.428094
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `cachetools-7.0.5/tests/test_func.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.591)
- **Top Global Matches:** file_cluster_10: 6.591, file_cluster_15: 8.361, file_cluster_16: 8.734
- **Magnitude:** 54.72 | **LOC:** 125 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (28.8%), Connectivity (formerly Api Exposure) (10.7%), Complexity Load (formerly Cognitive Load) (9.3%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decorator_needs_rlock` **(C Struct Operations)** (Impact: 4.2)
    * *Intent:* """This will deadlock on a cache that uses a regular lock. https://github.com/python/cpython/blob/3....
  * `__eq__` **(Parameter Forwarders)** (Impact: 3.8)
  * `decorator` **(Parameter Forwarders)** (Impact: 2.1)
  * `test_decorator_typed` **(Callbacks & Closures)** (Impact: 2.0)
  * `test_decorator` **(Callbacks & Closures)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` cachetools.func, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_rr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.347)
- **Top Global Matches:** file_cluster_10: 7.347, file_cluster_15: 7.737, file_cluster_13: 7.814
- **Magnitude:** 42.64 | **LOC:** 89 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.8%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_rr` **(I/O & Config Routines)** (Impact: 2.6)
  * `test_rr_getsizeof` **(Callbacks & Closures)** (Impact: 2.5)
  * `test_rr_bad_choice` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_rr_update_existing` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_rr_default_choice` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 40`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .CacheTestMixin, cachetools, random, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_lfu.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.842)
- **Top Global Matches:** file_cluster_10: 6.842, file_cluster_13: 7.487, file_cluster_2: 7.822
- **Magnitude:** 41.7 | **LOC:** 91 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.0%), Complexity Load (formerly Cognitive Load) (37.1%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_lfu` **(I/O & Config Routines)** (Impact: 5.3)
  * `test_lfu_clear` **(I/O & Config Routines)** (Impact: 2.6)
  * `test_lfu_getsizeof` **(Callbacks & Closures)** (Impact: 2.5)
  * `test_lfu_update_existing` **(Annotated & Test Methods)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 35`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .CacheTestMixin, cachetools, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_lru.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.809)
- **Top Global Matches:** file_cluster_10: 6.809, file_cluster_13: 7.432, file_cluster_2: 7.682
- **Magnitude:** 39.8 | **LOC:** 90 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.4%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_lru` **(I/O & Config Routines)** (Impact: 2.6)
  * `test_lru_getsizeof` **(Callbacks & Closures)** (Impact: 2.5)
  * `test_lru_clear` **(I/O & Config Routines)** (Impact: 2.4)
  * `test_lru_update_existing` **(Annotated & Test Methods)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 37`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .CacheTestMixin, cachetools, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_fifo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.846)
- **Top Global Matches:** file_cluster_10: 6.846, file_cluster_13: 7.575, file_cluster_2: 7.995
- **Magnitude:** 29.1 | **LOC:** 69 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.8%), Connectivity (formerly Api Exposure) (7.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_fifo` **(I/O & Config Routines)** (Impact: 2.6)
  * `test_fifo_getsizeof` **(Callbacks & Closures)** (Impact: 2.5)
  * `test_fifo_update_existing` **(Annotated & Test Methods)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .CacheTestMixin, cachetools, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_keys.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.781)
- **Top Global Matches:** file_cluster_15: 6.781, file_cluster_11: 7.905, file_cluster_2: 8.031
- **Magnitude:** 28.72 | **LOC:** 93 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (24.1%), Complexity Load (formerly Cognitive Load) (11.5%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pickle` **(Parameter Forwarders)** (Impact: 4.1)
  * `test_methodkey` **(Parameter Forwarders)** (Impact: 2.6)
    * *Intent:* # similar to hashkey(), but ignores its first positional argument self.assertEqual(key("x"), key("y"...
  * `test_hashkey` **(Parameter Forwarders)** (Impact: 2.5)
  * `test_typedkey` **(Parameter Forwarders)** (Impact: 2.5)
  * `test_typedmethodkey` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* # similar to typedkey(), but ignores its first positional argument self.assertEqual(key("x"), key("y...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 67`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` cachetools.keys, pickle, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.55)
- **Top Global Matches:** file_cluster_11: 5.55, file_cluster_2: 6.637, file_cluster_15: 7.216
- **Magnitude:** 26.02 | **LOC:** 36 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 20.304; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_version` **(Interface Declarations)** (Impact: 3.5)
    * *Intent:* # Extract the current version from the source. """Get the version and release from the source code."...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pathlib, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/tests/test_cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.814)
- **Top Global Matches:** file_cluster_2: 5.814, file_cluster_13: 6.256, file_cluster_17: 6.396
- **Magnitude:** 14.6 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 20.304; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .CacheTestMixin, cachetools, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 12 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/src/cachetools.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/src/cachetools.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cachetools-7.0.5/src/cachetools.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.304
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `cachetools-7.0.5/tests/__init__.py` (PYTHON) | Magnitude: 188.16 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 289), Test Assertions (test: 191), State Mutation (state_mutation: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 54)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `cachetools-7.0.5/src/cachetools/__init__.py` -> **Severity: 6.324** (Bridge: 0.0632 * Flux: 100.0%)
- `cachetools-7.0.5/src/cachetools/func.py` -> **Severity: 0.783** (Bridge: 0.0079 * Flux: 99.022%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `cachetools-7.0.5/src/cachetools/__init__.py` -> **Severity: 43.445** (Embedded: 0.5681 * Error Risk: 76.4726%)
- `cachetools-7.0.5/src/cachetools/keys.py` -> **Severity: 29.221** (Embedded: 0.4281 * Error Risk: 68.2593%)
- `cachetools-7.0.5/src/cachetools/_cached.py` -> **Severity: 23.397** (Embedded: 0.3494 * Error Risk: 66.9677%)
- `cachetools-7.0.5/src/cachetools/_cachedmethod.py` -> **Severity: 22.866** (Embedded: 0.3623 * Error Risk: 63.1092%)
- `cachetools-7.0.5/tests/__init__.py` -> **Severity: 14.032** (Embedded: 0.3913 * Error Risk: 35.8594%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `cachetools-7.0.5/src/cachetools/__init__.py` -> **Severity: 15919.34** (Blast Radius: 209.465 * Doc Risk: 76.0%)
- `cachetools-7.0.5/src/cachetools/_cachedmethod.py` -> **Severity: 9403.3** (Blast Radius: 94.033 * Doc Risk: 100.0%)
- `cachetools-7.0.5/tests/__init__.py` -> **Severity: 9221.3** (Blast Radius: 92.213 * Doc Risk: 100.0%)
- `cachetools-7.0.5/src/cachetools/_cached.py` -> **Severity: 8540.4** (Blast Radius: 85.404 * Doc Risk: 100.0%)
- `cachetools-7.0.5/src/cachetools/keys.py` -> **Severity: 5406.477** (Blast Radius: 115.853 * Doc Risk: 46.6667%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1187 call pairs -- scoped 41.2%, unique 0.0%, ambiguous 7.5%, external 51.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1187 | 41.2% | 0.0% | 7.5% | 51.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 19 source files by call graph, 0 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `cachetools-7.0.5/src/cachetools/__init__.py` | 15 | 109 | 56 |
| `cachetools-7.0.5/src/cachetools/keys.py` | 2 | 3 | 1 |
| `cachetools-7.0.5/src/cachetools/_cachedmethod.py` | 1 (+4 possible) | 1 | 0 |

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
