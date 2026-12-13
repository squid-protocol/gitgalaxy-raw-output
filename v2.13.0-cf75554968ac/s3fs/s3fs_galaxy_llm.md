# ARCHITECTURAL_BRIEF: s3fs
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
- **Scope:** 23 analyzed artifact(s), 5908 LOC.
- **Load-bearing artifact:** `s3fs-2026.3.0/s3fs/core.py` -- 5 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` -- pulls in 36 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `s3fs-2026.3.0/s3fs/core.py` at magnitude 3699.84 (structural weight, not risk).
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
| Total Artifacts | 28 |
| Analyzed Artifacts (Scanned) | 23 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 5908 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 82.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3578 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3952 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 15 | 5908 | 65.2% |
| PLAINTEXT | 7 | 0 | 30.4% |
| MARKDOWN | 1 | 0 | 4.3% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 22 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 52%, Large Core Modules (2) 13%, Large Core Modules (3) 13%, Declarative / Non-Code 4%, Encapsulated Accessors Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 15 | 65.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 34.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 3x Unsupported Format (.undeterminable)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 22 LOC)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 79.7 | 22.1 | 4.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.4 | 41.5 | 50.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 12.1 | 1.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 74.1 | 19.3 | 12.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 26.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.5 | 1.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 49.7 | 62.8 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 100 | 7 | 19 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| cleanup | 245 | 6 | 17 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| guards | 808 | 8 | 39 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| danger | 199 | 6 | 11 | `s3fs-2026.3.0/s3fs/core.py` |
| concurrency | 323 | 5 | 35 | `s3fs-2026.3.0/s3fs/core.py` |
| connectivity | 356 | 11 | 40 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| io | 372 | 4 | 18 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 8 | 2 | 0 | `s3fs-2026.3.0/versioneer.py` |
| time | 2 | 1 | 0 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| serialization | 10 | 4 | 2 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| regex | 12 | 2 | 0 | `s3fs-2026.3.0/versioneer.py` |
| events | 20 | 2 | 0 | `s3fs-2026.3.0/s3fs/core.py` |
| tests | 311 | 6 | 14 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| docs | 105 | 7 | 12 | `s3fs-2026.3.0/s3fs/core.py` |
| debt | 82 | 5 | 9 | `s3fs-2026.3.0/versioneer.py` |
| mutation | 2980 | 12 | 444 | `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` |
| dead_code | 29 | 7 | 4 | `s3fs-2026.3.0/s3fs/tests/test_mapping.py` |
| credential | 6 | 2 | 0 | `s3fs-2026.3.0/s3fs/core.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 2 | 1 | 0 | `s3fs-2026.3.0/versioneer.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` (Hits: 320)
- `s3fs-2026.3.0/versioneer.py` (Hits: 32)
- `s3fs-2026.3.0/s3fs/core.py` (Hits: 18)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **core.py** (`s3fs-2026.3.0/s3fs/core.py`) — 5 inbound connections
2. **utils.py** (`s3fs-2026.3.0/s3fs/utils.py`) — 3 inbound connections
3. **mapping.py** (`s3fs-2026.3.0/s3fs/mapping.py`) — 2 inbound connections
4. **__init__.py** (`s3fs-2026.3.0/s3fs/__init__.py`) — 1 inbound connections
5. **errors.py** (`s3fs-2026.3.0/s3fs/errors.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_s3fs.py** (`s3fs-2026.3.0/s3fs/tests/test_s3fs.py`) — 36 outbound dependencies
2. **core.py** (`s3fs-2026.3.0/s3fs/core.py`) — 27 outbound dependencies
3. **versioneer.py** (`s3fs-2026.3.0/versioneer.py`) — 20 outbound dependencies
4. **s3fs_fixtures.py** (`s3fs-2026.3.0/s3fs/tests/derived/s3fs_fixtures.py`) — 9 outbound dependencies
5. **test_mapping.py** (`s3fs-2026.3.0/s3fs/tests/test_mapping.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_find` **(Many-Argument Workhorses)** (@ `s3fs-2026.3.0/s3fs/core.py`) -> Impact: **128.3** | LOC: 133
- `__init__` **(Many-Argument Workhorses)** (@ `s3fs-2026.3.0/s3fs/core.py`) -> Impact: **94.1** | LOC: 100
- `__init__` **(Many-Argument Workhorses)** (@ `s3fs-2026.3.0/s3fs/core.py`) -> Impact: **79.8** | LOC: 67
- `_info` **(Many-Argument Workhorses)** (@ `s3fs-2026.3.0/s3fs/core.py`) -> Impact: **63.1** | LOC: 98
- `git_pieces_from_vcs` **(Many-Argument Workhorses)** (@ `s3fs-2026.3.0/versioneer.py`) -> Impact: **56.2** | LOC: 140
- `set_session` **(Stateful Encapsulated Methods)** (@ `s3fs-2026.3.0/s3fs/core.py`) -> Impact: **55.2** | LOC: 105
  * *Intent:* """Establish S3 connection object. This async method is called by any operation on an ``S3FileSystem`` instance. The ``refresh=True`` argument is usef...
- `_get_file` **(Many-Argument Workhorses)** (@ `s3fs-2026.3.0/s3fs/core.py`) -> Impact: **43.5** | LOC: 90
- `get_cmdclass` **(Compute Cores)** (@ `s3fs-2026.3.0/versioneer.py`) -> Impact: **42.9** | LOC: 265
  * *Intent:* """Get the custom setuptools subclasses used by Versioneer. If the package uses a different cmdclass (e.g. one from numpy), it should be provide as an...
- `_cat_file` **(Many-Argument Workhorses)** (@ `s3fs-2026.3.0/s3fs/core.py`) -> Impact: **42.4** | LOC: 56
- `_put_file` **(Many-Argument Workhorses)** (@ `s3fs-2026.3.0/s3fs/core.py`) -> Impact: **39.7** | LOC: 74

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `s3fs-2026.3.0/s3fs` | 5 | 3963.5 | 39.28% | 1.74% |
| `s3fs-2026.3.0/s3fs/tests` | 5 | 2070.74 | 13.46% | 0.0% |
| `s3fs-2026.3.0` | 6 | 1182.98 | 7.08% | 2.02% |
| `s3fs-2026.3.0/s3fs/tests/derived` | 3 | 58.38 | 8.32% | 0.0% |
| `s3fs-2026.3.0/s3fs.egg-info` | 4 | 4.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `s3fs-2026.3.0/versioneer.py` -> **12.1472%** Exposure
- `s3fs-2026.3.0/s3fs/core.py` -> **8.6878%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `s3fs-2026.3.0/s3fs/core.py` -> **100.0%** Exposure
- `s3fs-2026.3.0/s3fs/utils.py` -> **100.0%** Exposure
- `s3fs-2026.3.0/versioneer.py` -> **100.0%** Exposure
- `s3fs-2026.3.0/s3fs/errors.py` -> **99.9362%** Exposure
- `s3fs-2026.3.0/s3fs/__init__.py` -> **16.7982%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `s3fs-2026.3.0/s3fs/tests/test_custom_error_handler.py` -> **9** Orphaned Functions | **9** Duplicates
- `s3fs-2026.3.0/s3fs/tests/test_mapping.py` -> **12** Orphaned Functions | **0** Duplicates
- `s3fs-2026.3.0/s3fs/tests/test_utils.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `117` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `s3fs-2026.3.0/s3fs/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.886)
- **Top Global Matches:** file_cluster_4: 6.886, file_cluster_12: 8.634, file_cluster_16: 9.843
- **Magnitude:** 3699.84 | **LOC:** 2886 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **27**; blast radius 160.881; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%)
- **Documentation Coverage:** 62.7737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_find` **(Many-Argument Workhorses)** (Impact: 128.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 94.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 79.8)
  * `_info` **(Many-Argument Workhorses)** (Impact: 63.1)
  * `set_session` **(Stateful Encapsulated Methods)** (Impact: 55.2)
    * *Intent:* """Establish S3 connection object. This async method is called by any operation on an ``S3FileSystem...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 150 instances
* *Amplified Cascading Flux:* 371 instances
* *Async & Concurrency (weighted view):* 959
* *State Mutation (weighted view):* 1224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 349`, Structural Keywords (return/def/void/export) `structural_boundaries: 435`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 482`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 209`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Documentation Blocks `doc: 41`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 160.881
  * `Betweenness (structural):` 0.025974 | `Closeness (structural):` 0.247475
  * `Imports (Out-Degree: 2):` aiobotocore, aiobotocore.config, aiobotocore.session, aiohttp, asyncio, bisect, botocore, botocore.exceptions...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.812)
- **Top Global Matches:** file_cluster_15: 7.812, file_cluster_12: 8.422, file_cluster_13: 8.521
- **Magnitude:** 1670.98 | **LOC:** 3201 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **36**; blast radius 34.026; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Connectivity (formerly Api Exposure) (74.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.3%)
- **Documentation Coverage:** 94.9367% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_directory_recursive` **(Defensive Guards)** (Impact: 10.2)
  * `test_get_file_info_with_selector` **(Defensive Guards)** (Impact: 10.1)
  * `test_put_directory_recursive` **(Defensive Guards)** (Impact: 10.1)
  * `test_find_with_prefix_and_maxdepth` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* # Issue #1013: prefix must be combinable with maxdepth for cursor in range(5): s3.touch(test_bucket_...
  * `test_upload_recursive_to_bucket` **(Compute Cores)** (Impact: 9.1)
    * *Intent:* # GH#491 folders = [os.path.join(tmpdir, d) for d in ["outer", "outer/inner"]] files = [os.path.join...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 39 instances
* *Amplified Cascading Flux:* 78 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 248
* *State Mutation (weighted view):* 626
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 1119`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 199`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 470`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 320`, Public / Exported Surface `api: 195`, Async & Concurrency `concurrency: 53`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 549`, Documentation Blocks `doc: 10`, Test Assertions `test: 273`, Resource Cleanup (close/free/dispose) `cleanup: 199`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.026
  * `Betweenness (structural):` 0.003608 | `Closeness (structural):` 0.045455
  * `Imports (Out-Degree: 2):` aiobotocore.httpsession, aiobotocore.session, array, asyncio, botocore, botocore.exceptions, botocore.session, concurrent.futures...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `s3fs-2026.3.0/versioneer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.918)
- **Top Global Matches:** file_cluster_4: 10.918, file_cluster_5: 11.466, file_cluster_12: 11.773
- **Magnitude:** 1163.36 | **LOC:** 2335 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 49.051; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.3%)
- **Documentation Coverage:** 31.8255% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `git_pieces_from_vcs` **(Many-Argument Workhorses)** (Impact: 56.2)
  * `get_cmdclass` **(Compute Cores)** (Impact: 42.9)
    * *Intent:* """Get the custom setuptools subclasses used by Versioneer. If the package uses a different cmdclass...
  * `git_versions_from_keywords` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `run_command` **(Many-Argument Workhorses)** (Impact: 29.0)
  * `render` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* """Render the given version pieces into the requested style."""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 202 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 658
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 254`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 49`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.051
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.045455
  * `Imports (Out-Degree: 0):` configparser, cx_Freeze.dist, errno, functools, json, os, pathlib, py2exe.distutils_buildexe...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `s3fs-2026.3.0/s3fs/tests/test_custom_error_handler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.381)
- **Top Global Matches:** file_cluster_11: 7.381, file_cluster_12: 7.979, file_cluster_15: 8.58
- **Magnitude:** 319.72 | **LOC:** 256 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 26.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 70.9677% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_handler_with_client_error` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* """Test that custom handler can make ClientError retryable."""
  * `test_handler_preserves_builtin_retry_pattern` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* """Test that custom handler doesn't interfere with built-in retry logic."""
  * `test_handler_sleep_behavior` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* """Test that retries due to custom handler also wait between attempts."""
  * `test_handler_retry_on_custom_exception` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """Test that custom error handler allows retrying on custom exceptions."""
  * `custom_handler` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* # Set up custom handler to retry on specific ClientError codes
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 159
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 33`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 12`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` asyncio, botocore.exceptions, pytest, s3fs.core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.586)
- **Top Global Matches:** file_cluster_12: 6.586, file_cluster_7: 8.621, file_cluster_5: 9.314
- **Magnitude:** 182.92 | **LOC:** 183 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 131.884; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_bucket_client` **(Defensive Guards)** (Impact: 10.7)
  * `filter_dict` **(Defensive Guards)** (Impact: 8.3)
  * `_get_valid_keys` **(Stateful Encapsulated Methods)** (Impact: 5.7)
  * `to_kwargs` **(Compute Cores)** (Impact: 4.3)
  * `_get_brange` **(Stateful Encapsulated Methods)** (Impact: 4.0)
    * *Intent:* """ Chunk up a file into zero-based byte ranges Parameters ---------- size : file size block : block...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 30`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 131.884
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.230114
  * `Imports (Out-Degree: 0):` botocore.exceptions, contextlib, errno, logging
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `s3fs-2026.3.0/s3fs/tests/test_mapping.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.18)
- **Top Global Matches:** file_cluster_7: 8.18, file_cluster_12: 9.728, file_cluster_5: 10.479
- **Magnitude:** 66.8 | **LOC:** 144 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 26.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.6%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_with_data` **(Type Conversions)** (Impact: 2.4)
  * `test_no_dircache` **(Type Conversions)** (Impact: 2.2)
  * `test_complex_keys` **(Defensive Guards)** (Impact: 2.1)
  * `test_new_bucket` **(Defensive Guards)** (Impact: 2.0)
  * `test_errors` **(Type Conversions)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` array, fsspec, fsspec.mapping, pickle, pytest, s3fs, s3fs.tests.test_s3fs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs/errors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.266)
- **Top Global Matches:** file_cluster_9: 6.266, file_cluster_16: 12.346, file_cluster_15: 12.416
- **Magnitude:** 60.36 | **LOC:** 163 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 94.886; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (60.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `translate_boto_error` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* """Convert a ClientError exception into a Python one. Parameters ---------- error : botocore.excepti...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 94.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.171123
  * `Imports (Out-Degree: 0):` errno, functools
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `s3fs-2026.3.0/s3fs/tests/derived/s3fs_fixtures.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.767)
- **Top Global Matches:** file_cluster_13: 6.767, file_cluster_16: 7.111, file_cluster_15: 8.488
- **Magnitude:** 37.02 | **LOC:** 90 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 49.051; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (27.1%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_s3_base` **(Stateful Encapsulated Methods)** (Impact: 5.0)
    * *Intent:* # copy of s3_base in test_s3fs from moto.moto_server.threaded_moto_server import ThreadedMotoServer ...
  * `fs` **(Many-Argument Workhorses)** (Impact: 3.9)
  * `_get_boto3_client` **(Encapsulated Accessors)** (Impact: 1.7)
  * `fs_path` **(Annotated & Test Methods)** (Impact: 1.5)
  * `supports_empty_directories` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 49.051
  * `Betweenness (structural):` 0.006494 | `Closeness (structural):` 0.045455
  * `Imports (Out-Degree: 1):` botocore.session, fsspec.tests.abstract, json, moto.moto_server.threaded_moto_server, os, pytest, requests, s3fs.core...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `s3fs-2026.3.0/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.648)
- **Top Global Matches:** file_cluster_2: 2.648, file_cluster_17: 4.746, file_cluster_13: 5.57
- **Magnitude:** 15.62 | **LOC:** 34 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 26.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` setuptools, versioneer
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.296)
- **Top Global Matches:** file_cluster_2: 5.296, file_cluster_17: 6.093, file_cluster_13: 6.434
- **Magnitude:** 13.6 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 34.026; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.026
  * `Betweenness (structural):` 0.001443 | `Closeness (structural):` 0.045455
  * `Imports (Out-Degree: 2):` ._version, .core, .mapping
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `s3fs-2026.3.0/s3fs/tests/derived/s3fs_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.107)
- **Top Global Matches:** file_cluster_11: 5.107, file_cluster_2: 7.016, file_cluster_13: 7.383
- **Magnitude:** 10.84 | **LOC:** 39 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 26.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `botocore_too_old` **(Interface Declarations)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` botocore, fsspec.tests.abstract, packaging.version, pytest, s3fs.tests.derived.s3fs_fixtures
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs/tests/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs/tests/derived/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs/mapping.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.777)
- **Top Global Matches:** file_cluster_15: 5.777, file_cluster_11: 7.166, file_cluster_2: 7.282
- **Magnitude:** 6.78 | **LOC:** 8 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 48.487; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `S3Map` **(Parameter Forwarders)** (Impact: 4.7)
    * *Intent:* """Mirror previous class, not implemented in fsspec"""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.487
  * `Betweenness (structural):` 0.001443 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 1):` .core
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `s3fs-2026.3.0/s3fs/tests/test_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.967)
- **Top Global Matches:** file_cluster_2: 7.967, file_cluster_15: 8.272, file_cluster_11: 8.334
- **Magnitude:** 2.72 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 26.514; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_brange` **(Type Conversions)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` s3fs.utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/LICENSE.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 29 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 13 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/requirements.txt` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 33 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs.egg-info/requires.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/s3fs.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `s3fs-2026.3.0/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 19 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 26.514
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `s3fs-2026.3.0/s3fs/core.py` -> **Severity: 2.597** (Bridge: 0.026 * Flux: 100.0%)
- `s3fs-2026.3.0/s3fs/__init__.py` -> **Severity: 0.024** (Bridge: 0.0014 * Flux: 16.7982%)
- `s3fs-2026.3.0/s3fs/mapping.py` -> **Severity: 0.024** (Bridge: 0.0014 * Flux: 16.7982%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `s3fs-2026.3.0/s3fs/core.py` -> **Severity: 18.853** (Embedded: 0.2475 * Error Risk: 76.18%)
- `s3fs-2026.3.0/s3fs/utils.py` -> **Severity: 15.644** (Embedded: 0.2301 * Error Risk: 67.9819%)
- `s3fs-2026.3.0/s3fs/errors.py` -> **Severity: 10.302** (Embedded: 0.1711 * Error Risk: 60.2043%)
- `s3fs-2026.3.0/s3fs/mapping.py` -> **Severity: 4.597** (Embedded: 0.0909 * Error Risk: 50.5714%)
- `s3fs-2026.3.0/versioneer.py` -> **Severity: 3.836** (Embedded: 0.0455 * Error Risk: 84.3886%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `s3fs-2026.3.0/s3fs/utils.py` -> **Severity: 11159.417** (Blast Radius: 131.884 * Doc Risk: 84.6154%)
- `s3fs-2026.3.0/s3fs/core.py` -> **Severity: 10099.096** (Blast Radius: 160.881 * Doc Risk: 62.7737%)
- `s3fs-2026.3.0/s3fs/tests/derived/s3fs_fixtures.py` -> **Severity: 4905.1** (Blast Radius: 49.051 * Doc Risk: 100.0%)
- `s3fs-2026.3.0/s3fs/tests/test_s3fs.py` -> **Severity: 3230.316** (Blast Radius: 34.026 * Doc Risk: 94.9367%)
- `s3fs-2026.3.0/s3fs/tests/derived/s3fs_test.py` -> **Severity: 2651.4** (Blast Radius: 26.514 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 58 literal sites + 8 sites through wrappers = 66

- `write_to_version_file` (function, debug_prints, primitive): 5 call sites in 1 files -- `s3fs-2026.3.0/versioneer.py`
- `run_program` (function, debug_prints, primitive): 3 call sites in 1 files -- `s3fs-2026.3.0/s3fs/tests/test_s3fs.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1743 call pairs -- scoped 20.5%, unique 0.0%, ambiguous 3.9%, external 75.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1743 | 20.5% | 0.0% | 3.9% | 75.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 11 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `s3fs-2026.3.0/s3fs/core.py` | 5 | 94 | 106 |
| `s3fs-2026.3.0/s3fs/utils.py` | 4 | 17 | 35 |
| `s3fs-2026.3.0/versioneer.py` | 4 | 14 | 25 |
| `s3fs-2026.3.0/s3fs/errors.py` | 1 | 7 | 20 |
| `s3fs-2026.3.0/s3fs/mapping.py` | 1 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| botocore | 6 | 10 | 0 |
| fsspec | 5 | 13 | 0 |
| pytest | 5 | 5 | 0 |
| aiobotocore | 2 | 5 | 0 |
| moto | 2 | 3 | 0 |
| packaging | 2 | 2 | 0 |
| requests | 2 | 2 | 0 |
| setuptools | 2 | 6 | 0 |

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
