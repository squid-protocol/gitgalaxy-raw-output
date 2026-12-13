# ARCHITECTURAL_BRIEF: platformdirs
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
- **Scope:** 17 analyzed artifact(s), 2724 LOC.
- **Load-bearing artifact:** `platformdirs-4.9.4/src/platformdirs/__init__.py` -- 5 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `platformdirs-4.9.4/tests/test_api.py` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `platformdirs-4.9.4/src/platformdirs/windows.py` at magnitude 251.68 (structural weight, not risk).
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
| Total Artifacts | 24 |
| Analyzed Artifacts (Scanned) | 17 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7 |
| Total LOC | 2724 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 70.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3554 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3608 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7115 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 16 | 2724 | 94.1% |
| MARKDOWN | 1 | 0 | 5.9% |

## 4.1 SOURCE ENCODINGS
All 17 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Encapsulated Accessors Files 18%, Large Core Modules (2) 18%, Generic / Templated Code Files 12%, Large Core Modules (3) 12%, Type Conversions Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 16 | 94.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 5.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.py`: 1x Excluded (Saturation: Line 62 exceeds 500 chars)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 3.4 | 54.0 | 30.5 | 36.2 | 3.4 |
| Guard Balance (formerly Error & Exception Exposure) | 39.3 | 81.8 | 66.0 | 68.1 | 80.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 9.4 | 0.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 25.4 | 1.1 | 0.0 |
| Connectivity (formerly API Exposure) | 5.6 | 88.9 | 31.9 | 14.6 | 78.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 44.0 | 8.5 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 58.0 | 78.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 54 | 8 | 9 | `platformdirs-4.9.4/tests/test_unix.py` |
| cleanup | 13 | 4 | 2 | `platformdirs-4.9.4/tests/test_windows.py` |
| guards | 165 | 13 | 22 | `platformdirs-4.9.4/tests/test_windows.py` |
| danger | 261 | 15 | 29 | `platformdirs-4.9.4/src/platformdirs/__init__.py` |
| concurrency | 40 | 3 | 2 | `platformdirs-4.9.4/src/platformdirs/api.py` |
| connectivity | 307 | 16 | 36 | `platformdirs-4.9.4/src/platformdirs/api.py` |
| io | 10 | 4 | 1 | `platformdirs-4.9.4/tests/test_unix.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `platformdirs-4.9.4/tests/test_main.py` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 4 | 1 | 0 | `platformdirs-4.9.4/src/platformdirs/android.py` |
| events | 0 | 0 | 0 | - |
| tests | 399 | 8 | 83 | `platformdirs-4.9.4/tests/test_unix.py` |
| docs | 216 | 9 | 37 | `platformdirs-4.9.4/src/platformdirs/api.py` |
| debt | 10 | 2 | 0 | `platformdirs-4.9.4/src/platformdirs/__main__.py` |
| mutation | 1005 | 16 | 114 | `platformdirs-4.9.4/src/platformdirs/__init__.py` |
| dead_code | 90 | 8 | 12 | `platformdirs-4.9.4/tests/test_unix.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.4**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `platformdirs-4.9.4/tests/test_unix.py` (Hits: 6)
- `platformdirs-4.9.4/src/platformdirs/unix.py` (Hits: 2)
- `platformdirs-4.9.4/src/platformdirs/api.py` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`platformdirs-4.9.4/src/platformdirs/__init__.py`) — 5 inbound connections
2. **api.py** (`platformdirs-4.9.4/src/platformdirs/api.py`) — 5 inbound connections
3. **android.py** (`platformdirs-4.9.4/src/platformdirs/android.py`) — 3 inbound connections
4. **unix.py** (`platformdirs-4.9.4/src/platformdirs/unix.py`) — 2 inbound connections
5. **windows.py** (`platformdirs-4.9.4/src/platformdirs/windows.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_api.py** (`platformdirs-4.9.4/tests/test_api.py`) — 12 outbound dependencies
2. **__init__.py** (`platformdirs-4.9.4/src/platformdirs/__init__.py`) — 11 outbound dependencies
3. **unix.py** (`platformdirs-4.9.4/src/platformdirs/unix.py`) — 11 outbound dependencies
4. **test_unix.py** (`platformdirs-4.9.4/tests/test_unix.py`) — 11 outbound dependencies
5. **test_windows.py** (`platformdirs-4.9.4/tests/test_windows.py`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `test_android_active` **(Many-Argument Workhorses)** (@ `platformdirs-4.9.4/tests/test_api.py`) -> Impact: **27.8** | LOC: 26
- `test_android` **(Many-Argument Workhorses)** (@ `platformdirs-4.9.4/tests/test_android.py`) -> Impact: **18.1** | LOC: 42
- `test_macos_homebrew` **(Many-Argument Workhorses)** (@ `platformdirs-4.9.4/tests/test_macos.py`) -> Impact: **17.7** | LOC: 41
- `test_windows` **(Many-Argument Workhorses)** (@ `platformdirs-4.9.4/tests/test_windows.py`) -> Impact: **16.1** | LOC: 45
- `_append_parts` **(Stateful Encapsulated Methods)** (@ `platformdirs-4.9.4/src/platformdirs/windows.py`) -> Impact: **14.7** | LOC: 14
- `_android_folder` **(I/O & Config Routines)** (@ `platformdirs-4.9.4/src/platformdirs/android.py`) -> Impact: **13.2** | LOC: 45
  * *Intent:* """:returns: base folder for the Android OS or None if it cannot be found"""
- `get_win_folder_if_csidl_name_not_env_var` **(Compute Cores)** (@ `platformdirs-4.9.4/src/platformdirs/windows.py`) -> Impact: **13.1** | LOC: 35
  * *Intent:* """Get a folder for a CSIDL name that does not exist as an environment variable."""
- `get_win_folder_via_ctypes` **(Compute Cores)** (@ `platformdirs-4.9.4/src/platformdirs/windows.py`) -> Impact: **12.6** | LOC: 55
  * *Intent:* """Get folder via :func:`SHGetKnownFolderPath`. See https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-shgetknownfolderpat...
- `test_compatibility` **(Defensive Guards)** (@ `platformdirs-4.9.4/tests/test_comp_with_appdirs.py`) -> Impact: **11.5** | LOC: 22
  * *Intent:* # Only test functions that are part of appdirs if getattr(appdirs, func, None) is None: pytest.skip(f"`{func}` does not exist in `appdirs`") if sys.pl...
- `test_macos_xdg_env_vars` **(Defensive Guards)** (@ `platformdirs-4.9.4/tests/test_macos.py`) -> Impact: **10.4** | LOC: 12

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `platformdirs-4.9.4/src/platformdirs` | 8 | 1174.46 | 32.27% | 1.18% |
| `platformdirs-4.9.4/tests` | 8 | 767.52 | 28.68% | 0.0% |
| `platformdirs-4.9.4` | 1 | 1.42 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `platformdirs-4.9.4/src/platformdirs/api.py` -> **9.4136%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `platformdirs-4.9.4/src/platformdirs/_xdg.py` -> **100.0%** Exposure
- `platformdirs-4.9.4/src/platformdirs/windows.py` -> **100.0%** Exposure
- `platformdirs-4.9.4/src/platformdirs/android.py` -> **99.9997%** Exposure
- `platformdirs-4.9.4/src/platformdirs/version.py` -> **99.9997%** Exposure
- `platformdirs-4.9.4/src/platformdirs/__main__.py` -> **99.9932%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `platformdirs-4.9.4/tests/test_unix.py` -> **30** Orphaned Functions | **0** Duplicates
- `platformdirs-4.9.4/tests/test_windows.py` -> **24** Orphaned Functions | **0** Duplicates
- `platformdirs-4.9.4/tests/test_macos.py` -> **12** Orphaned Functions | **0** Duplicates
- `platformdirs-4.9.4/tests/test_api.py` -> **9** Orphaned Functions | **0** Duplicates
- `platformdirs-4.9.4/tests/test_android.py` -> **6** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `112` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `platformdirs-4.9.4/src/platformdirs/windows.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.028)
- **Top Global Matches:** file_cluster_7: 7.028, file_cluster_5: 7.697, file_cluster_12: 8.219
- **Magnitude:** 251.68 | **LOC:** 370 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 73.127; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%), Connectivity (formerly Api Exposure) (58.1%)
- **Documentation Coverage:** 51.7857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_append_parts` **(Stateful Encapsulated Methods)** (Impact: 14.7)
  * `get_win_folder_if_csidl_name_not_env_var` **(Compute Cores)** (Impact: 13.1)
    * *Intent:* """Get a folder for a CSIDL name that does not exist as an environment variable."""
  * `get_win_folder_via_ctypes` **(Compute Cores)** (Impact: 12.6)
    * *Intent:* """Get folder via :func:`SHGetKnownFolderPath`. See https://learn.microsoft.com/en-us/windows/win32/...
  * `get_win_folder_from_registry` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* """Get folder from the registry. This is a fallback technique at best. I'm not sure if using the reg...
  * `get_win_folder_from_env_vars` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* """Get folder from environment variables."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 52`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 73.127
  * `Betweenness (structural):` 0.004167 | `Closeness (structural):` 0.255208
  * `Imports (Out-Degree: 1):` .api, __future__, collections.abc, ctypes, os, sys, typing, winreg
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `platformdirs-4.9.4/src/platformdirs/api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.329)
- **Top Global Matches:** file_cluster_5: 6.329, file_cluster_12: 8.761, file_cluster_7: 9.377
- **Magnitude:** 202.34 | **LOC:** 395 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 254.942; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (88.9%), Mutation Surface (formerly State Flux) (87.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.2%)
- **Documentation Coverage:** 5.8824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.4)
  * `_append_app_name_and_version` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `_first_item_as_path_if_multipath` **(Encapsulated Accessors)** (Impact: 3.7)
  * `_optionally_create_directory` **(Encapsulated Accessors)** (Impact: 3.6)
  * `iter_config_paths` **(Generic / Templated Code)** (Impact: 3.0)
    * *Intent:* """:yield: all user and site configuration paths."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 60`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 254.942
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.473684
  * `Imports (Out-Degree: 0):` __future__, abc, collections.abc, os, pathlib, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `platformdirs-4.9.4/src/platformdirs/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.78)
- **Top Global Matches:** file_cluster_5: 8.78, file_cluster_7: 9.153, file_cluster_14: 9.643
- **Magnitude:** 185.28 | **LOC:** 858 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 122.564; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 59.5506% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_set_platform_dir_class` **(Stateful Encapsulated Methods)** (Impact: 6.7)
  * `user_data_dir` **(Many-Argument Workhorses)** (Impact: 3.9)
  * `user_config_dir` **(Many-Argument Workhorses)** (Impact: 3.9)
  * `user_cache_dir` **(Many-Argument Workhorses)** (Impact: 3.9)
  * `user_state_dir` **(Many-Argument Workhorses)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 76`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 45`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 122.564
  * `Betweenness (structural):` 0.1125 | `Closeness (structural):` 0.3125
  * `Imports (Out-Degree: 5):` .api, .version, __future__, os, pathlib, platformdirs.android, platformdirs.macos, platformdirs.unix...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `platformdirs-4.9.4/src/platformdirs/unix.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.625)
- **Top Global Matches:** file_cluster_5: 6.625, file_cluster_7: 8.016, file_cluster_12: 9.001
- **Magnitude:** 178.44 | **LOC:** 295 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 73.127; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.9%), Connectivity (formerly Api Exposure) (64.8%)
- **Documentation Coverage:** 9.4595% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `user_runtime_dir` **(Compute Cores)** (Impact: 7.8)
    * *Intent:* """:returns: runtime directory tied to the user, e.g. ``$XDG_RUNTIME_DIR/$appname/$version``. If ``$...
  * `_get_user_dirs_folder` **(Stateful Encapsulated Methods)** (Impact: 6.7)
    * *Intent:* """Return directory from user-dirs.dirs config file. See https://freedesktop.org/wiki/Software/xdg-u...
  * `site_runtime_dir` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """:returns: runtime directory shared by users, e.g. ``/run/$appname/$version`` or ``$XDG_RUNTIME_DI...
  * `_get_user_media_dir` **(Encapsulated Accessors)** (Impact: 3.7)
  * `user_log_dir` **(Annotated & Test Methods)** (Impact: 3.2)
    * *Intent:* """:returns: log directory tied to the user, same as `user_state_dir` if not opinionated else ``log`...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 36`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 37`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 73.127
  * `Betweenness (structural):` 0.033333 | `Closeness (structural):` 0.255208
  * `Imports (Out-Degree: 2):` ._xdg, .api, __future__, collections.abc, configparser, functools, os, pathlib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `platformdirs-4.9.4/tests/test_windows.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.752)
- **Top Global Matches:** file_cluster_7: 8.752, file_cluster_5: 9.177, file_cluster_12: 9.203
- **Magnitude:** 174.08 | **LOC:** 363 | **CtrlFlow:** 6.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 28.265; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.7%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 96.4912% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_windows` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `_setup_ctypes_mocks` **(Stateful Encapsulated Methods)** (Impact: 7.4)
    * *Intent:* """Mock ctypes internals so get_win_folder_via_ctypes can be tested on non-Windows."""
  * `test_get_win_folder_via_ctypes_unknown_csidl` **(Defensive Guards)** (Impact: 4.9)
  * `test_pick_get_win_folder_ctypes` **(Defensive Guards)** (Impact: 4.7)
  * `_cleanup_ctypes_mocks` **(Encapsulated Accessors)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 44`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 1`, Test Assertions `test: 79`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, ctypes, importlib, os, platformdirs, platformdirs.windows, pytest, pytest_mock...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platformdirs-4.9.4/tests/test_unix.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.293)
- **Top Global Matches:** file_cluster_7: 8.293, file_cluster_12: 8.927, file_cluster_5: 9.037
- **Magnitude:** 164.3 | **LOC:** 426 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 28.265; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.3%), Complexity Load (formerly Cognitive Load) (20.2%), Connectivity (formerly Api Exposure) (10.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_xdg_variable_not_set` **(Defensive Guards)** (Impact: 4.4)
  * `test_xdg_variable_empty_value` **(Defensive Guards)** (Impact: 4.4)
  * `test_xdg_variable_custom_value` **(Defensive Guards)** (Impact: 4.4)
  * `_func_to_path` **(Stateful Encapsulated Methods)** (Impact: 3.9)
  * `test_user_media_dir_default` **(Type Conversions)** (Impact: 2.9)
    * *Intent:* # Mock media dir not being in user-dirs.dirs file mock = mocker.patch("platformdirs.unix._get_user_d...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 31`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Test Assertions `test: 134`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, importlib, os, pathlib, platformdirs, platformdirs.unix, pytest, pytest_mock...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platformdirs-4.9.4/tests/test_macos.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.331)
- **Top Global Matches:** file_cluster_12: 7.331, file_cluster_5: 9.012, file_cluster_7: 9.533
- **Magnitude:** 158.6 | **LOC:** 321 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 28.265; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (22.2%), Connectivity (formerly Api Exposure) (6.8%)
- **Documentation Coverage:** 96.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_macos_homebrew` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `test_macos_xdg_env_vars` **(Defensive Guards)** (Impact: 10.4)
  * `test_macos` **(Many-Argument Workhorses)** (Impact: 10.1)
  * `test_macos_xdg_site_dirs` **(Defensive Guards)** (Impact: 7.3)
  * `test_macos_xdg_empty_falls_back` **(Many-Argument Workhorses)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Test Assertions `test: 83`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, os, pathlib, platformdirs.macos, pytest, pytest_mock, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platformdirs-4.9.4/src/platformdirs/android.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.958)
- **Top Global Matches:** file_cluster_7: 8.958, file_cluster_14: 9.247, file_cluster_5: 10.97
- **Magnitude:** 150.98 | **LOC:** 276 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 73.127; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Connectivity (formerly Api Exposure) (60.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_android_folder` **(I/O & Config Routines)** (Impact: 13.2)
    * *Intent:* """:returns: base folder for the Android OS or None if it cannot be found"""
  * `user_log_dir` **(Annotated & Test Methods)** (Impact: 3.2)
    * *Intent:* """:returns: log directory tied to the user, same as `user_cache_dir` if not opinionated else ``log`...
  * `user_runtime_dir` **(Annotated & Test Methods)** (Impact: 3.2)
    * *Intent:* """:returns: runtime directory tied to the user, same as `user_cache_dir` if not opinionated else ``...
  * `user_data_dir` **(Type Conversions)** (Impact: 1.6)
    * *Intent:* """:returns: data directory tied to the user, e.g. ``/data/user/<userid>/<packagename>/files/<AppNam...
  * `site_data_dir` **(Annotated & Test Methods)** (Impact: 1.6)
    * *Intent:* """:returns: data directory shared by users, same as `user_data_dir`"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 30`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 73.127
  * `Betweenness (structural):` 0.004167 | `Closeness (structural):` 0.25
  * `Imports (Out-Degree: 1):` .api, __future__, android, functools, jnius, os, re, sys...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `platformdirs-4.9.4/src/platformdirs/_xdg.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.251)
- **Top Global Matches:** file_cluster_5: 8.251, file_cluster_7: 8.269, file_cluster_12: 10.476
- **Magnitude:** 146.98 | **LOC:** 144 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 59.345; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.7%)
- **Documentation Coverage:** 8.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_site_data_dirs` **(Encapsulated Accessors)** (Impact: 5.9)
  * `_site_config_dirs` **(Encapsulated Accessors)** (Impact: 5.9)
  * `_site_applications_dirs` **(Encapsulated Accessors)** (Impact: 5.9)
  * `user_data_dir` **(Annotated & Test Methods)** (Impact: 3.1)
    * *Intent:* """:returns: data directory tied to the user, from ``$XDG_DATA_HOME`` if set, else platform default"...
  * `user_config_dir` **(Annotated & Test Methods)** (Impact: 3.1)
    * *Intent:* """:returns: config directory tied to the user, from ``$XDG_CONFIG_HOME`` if set, else platform defa...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 59.345
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.2
  * `Imports (Out-Degree: 1):` .api, __future__, os
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `platformdirs-4.9.4/tests/test_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.19)
- **Top Global Matches:** file_cluster_5: 8.19, file_cluster_7: 9.441, file_cluster_12: 10.587
- **Magnitude:** 112.98 | **LOC:** 144 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 28.265; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.8%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_android_active` **(Many-Argument Workhorses)** (Impact: 27.8)
  * `wrap` **(Defensive Guards)** (Impact: 9.3)
  * `mock_import` **(Generic / Templated Code)** (Impact: 7.9)
  * `_fake_import` **(Stateful Encapsulated Methods)** (Impact: 5.4)
  * `test_function_interface_is_in_sync` **(Defensive Guards)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, builtins, collections.abc, functools, inspect, pathlib, platformdirs, platformdirs.android...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platformdirs-4.9.4/tests/test_android.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.381)
- **Top Global Matches:** file_cluster_7: 8.381, file_cluster_12: 8.943, file_cluster_5: 9.58
- **Magnitude:** 93.14 | **LOC:** 188 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 28.265; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (67.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.4%), Connectivity (formerly Api Exposure) (7.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_android` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `test_android_folder_from_jnius` **(Defensive Guards)** (Impact: 6.5)
  * `test_android_ensure_exists_creates_opinion_subdir` **(Type Conversions)** (Impact: 3.1)
  * `test_android_folder_from_p4a` **(Defensive Guards)** (Impact: 2.8)
  * `test_android_folder_from_sys_path` **(Type Conversions)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, jnius, pathlib, platformdirs, platformdirs.android, pytest, pytest_mock, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platformdirs-4.9.4/tests/test_comp_with_appdirs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.2)
- **Top Global Matches:** file_cluster_12: 8.2, file_cluster_7: 8.326, file_cluster_5: 8.591
- **Magnitude:** 43.42 | **LOC:** 74 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 28.265; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.4%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_compatibility` **(Defensive Guards)** (Impact: 11.5)
    * *Intent:* # Only test functions that are part of appdirs if getattr(appdirs, func, None) is None: pytest.skip(...
  * `test_has_all_functions` **(Compute Cores)** (Impact: 4.3)
    * *Intent:* # Get all public function names from appdirs appdirs_function_names = [f[0] for f in getmembers(appd...
  * `test_has_all_properties` **(Callbacks & Closures)** (Impact: 3.4)
    * *Intent:* # Get names of all the properties of appdirs.AppDirs appdirs_property_names = [p[0] for p in getmemb...
  * `test_has_backward_compatible_class` **(Defensive Guards)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, appdirs, inspect, platformdirs, pytest, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platformdirs-4.9.4/src/platformdirs/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.02)
- **Top Global Matches:** file_cluster_0: 5.02, file_cluster_2: 5.716, file_cluster_17: 6.941
- **Magnitude:** 35.52 | **LOC:** 35 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 49.102; role: Pure Producer (Foundation)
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
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.102
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.204545
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `platformdirs-4.9.4/src/platformdirs/__main__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 6.543)
- **Top Global Matches:** file_cluster_14: 6.543, file_cluster_7: 7.626, file_cluster_5: 11.483
- **Magnitude:** 23.24 | **LOC:** 62 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 40.278; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 6.3)
    * *Intent:* """Run the main entry point."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 40.278
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0625
  * `Imports (Out-Degree: 1):` __future__, platformdirs
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `platformdirs-4.9.4/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.663)
- **Top Global Matches:** file_cluster_7: 7.663, file_cluster_5: 8.004, file_cluster_12: 8.537
- **Magnitude:** 11.96 | **LOC:** 49 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 28.265; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.1%), Complexity Load (formerly Cognitive Load) (4.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `func_path` **(Type Conversions)** (Impact: 1.6)
  * `func` **(Type Conversions)** (Impact: 1.5)
  * `props` **(Annotated & Test Methods)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, _pytest.fixtures, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platformdirs-4.9.4/tests/test_main.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.835)
- **Top Global Matches:** file_cluster_5: 7.835, file_cluster_7: 9.703, file_cluster_12: 10.534
- **Magnitude:** 9.04 | **LOC:** 20 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 28.265; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%), Connectivity (formerly Api Exposure) (5.6%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_run_as_module` **(Defensive Guards)** (Impact: 2.3)
  * `test_props_same_as_test` **(Generic / Templated Code)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, platformdirs, platformdirs.__main__, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `platformdirs-4.9.4/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.42 | **LOC:** 71 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 28.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `platformdirs-4.9.4/tests/test_comp_with_appdirs.py` (PYTHON) | Magnitude: 43.42 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 10), Test Assertions (test: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `platformdirs-4.9.4/src/platformdirs/_xdg.py` (PYTHON) | Magnitude: 146.98 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Branches & Conditionals (branch: 25), State Mutation (state_mutation: 20)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `platformdirs-4.9.4/src/platformdirs/unix.py` -> **Severity: 3.332** (Bridge: 0.0333 * Flux: 99.9529%)
- `platformdirs-4.9.4/src/platformdirs/__init__.py` -> **Severity: 1.918** (Bridge: 0.1125 * Flux: 17.0512%)
- `platformdirs-4.9.4/src/platformdirs/android.py` -> **Severity: 0.417** (Bridge: 0.0042 * Flux: 99.9997%)
- `platformdirs-4.9.4/src/platformdirs/windows.py` -> **Severity: 0.417** (Bridge: 0.0042 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `platformdirs-4.9.4/src/platformdirs/api.py` -> **Severity: 27.111** (Embedded: 0.4737 * Error Risk: 57.2334%)
- `platformdirs-4.9.4/src/platformdirs/__init__.py` -> **Severity: 25.0** (Embedded: 0.3125 * Error Risk: 80.0%)
- `platformdirs-4.9.4/src/platformdirs/android.py` -> **Severity: 20.37** (Embedded: 0.25 * Error Risk: 81.4796%)
- `platformdirs-4.9.4/src/platformdirs/windows.py` -> **Severity: 19.626** (Embedded: 0.2552 * Error Risk: 76.9026%)
- `platformdirs-4.9.4/src/platformdirs/unix.py` -> **Severity: 17.589** (Embedded: 0.2552 * Error Risk: 68.9222%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `platformdirs-4.9.4/src/platformdirs/__init__.py` -> **Severity: 7298.76** (Blast Radius: 122.564 * Doc Risk: 59.5506%)
- `platformdirs-4.9.4/src/platformdirs/windows.py` -> **Severity: 3786.933** (Blast Radius: 73.127 * Doc Risk: 51.7857%)
- `platformdirs-4.9.4/tests/conftest.py` -> **Severity: 2826.5** (Blast Radius: 28.265 * Doc Risk: 100.0%)
- `platformdirs-4.9.4/tests/test_android.py` -> **Severity: 2826.5** (Blast Radius: 28.265 * Doc Risk: 100.0%)
- `platformdirs-4.9.4/tests/test_api.py` -> **Severity: 2826.5** (Blast Radius: 28.265 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 9 literal sites + 1 sites through wrappers = 10

- `getuid` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `platformdirs-4.9.4/src/platformdirs/unix.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 805 call pairs -- scoped 29.1%, unique 0.0%, ambiguous 0.7%, external 70.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 805 | 29.1% | 0.0% | 0.7% | 70.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 15 source files by call graph, 0 headers by include count, 2 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `platformdirs-4.9.4/src/platformdirs/api.py` | 4 | 31 | 27 |
| `platformdirs-4.9.4/src/platformdirs/android.py` | 3 | 6 | 1 |
| `platformdirs-4.9.4/src/platformdirs/__init__.py` | 1 | 1 | 0 |
| `platformdirs-4.9.4/src/platformdirs/windows.py` | 1 | 17 | 5 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 7 | 7 | 0 |
| pytest_mock | 4 | 4 | 0 |
| jnius | 2 | 2 | 0 |
| _pytest | 1 | 1 | 0 |
| appdirs | 1 | 1 | 0 |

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
