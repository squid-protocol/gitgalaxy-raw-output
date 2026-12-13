# ARCHITECTURAL_BRIEF: wheel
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
- **Scope:** 29 analyzed artifact(s), 2676 LOC.
- **Load-bearing artifact:** `wheel-0.46.3/src/wheel/wheelfile.py` -- 10 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `wheel-0.46.3/src/wheel/_bdist_wheel.py` -- pulls in 26 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `wheel-0.46.3/src/wheel/_bdist_wheel.py` at magnitude 518.9 (structural weight, not risk).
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
| Total Artifacts | 47 |
| Analyzed Artifacts (Scanned) | 29 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 18 |
| Total LOC | 2676 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 61.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4027 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2316 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.977 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 25 | 2386 | 86.2% |
| PLAINTEXT | 2 | 0 | 6.9% |
| MAKEFILE | 1 | 124 | 3.4% |
| BATCH | 1 | 166 | 3.4% |

## 4.1 SOURCE ENCODINGS
All 29 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 17%, Declarative / Non-Code 14%, Large Core Modules (2) 14%, Many-Argument Workhorses Files 14%, Large Core Modules (3) 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 27 | 93.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 6.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 18*

**Composition by Extension & Reason:**
- `.rst`: 14x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 1x Unsupported Format (.undeterminable)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 255 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.whl`: 1x Excluded (Unsupported Extension: '.whl')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 69.2 | 20.5 | 16.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 79.6 | 50.8 | 54.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 12.5 | 0.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.8 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 55.3 | 17.0 | 8.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 61.8 | 85.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 38 | 12 | 3 | `wheel-0.46.3/src/wheel/_bdist_wheel.py` |
| cleanup | 81 | 17 | 7 | `wheel-0.46.3/tests/commands/test_tags.py` |
| guards | 124 | 16 | 12 | `wheel-0.46.3/tests/commands/test_tags.py` |
| danger | 39 | 13 | 4 | `wheel-0.46.3/src/wheel/wheelfile.py` |
| concurrency | 26 | 3 | 0 | `wheel-0.46.3/src/wheel/_metadata.py` |
| connectivity | 129 | 21 | 13 | `wheel-0.46.3/src/wheel/_bdist_wheel.py` |
| io | 86 | 16 | 8 | `wheel-0.46.3/tests/commands/test_convert.py` |
| crypto | 1 | 1 | 0 | `wheel-0.46.3/src/wheel/wheelfile.py` |
| ipc | 6 | 3 | 0 | `wheel-0.46.3/tests/test_sdist.py` |
| time | 2 | 1 | 0 | `wheel-0.46.3/src/wheel/wheelfile.py` |
| serialization | 2 | 1 | 0 | `wheel-0.46.3/src/wheel/wheelfile.py` |
| regex | 21 | 6 | 2 | `wheel-0.46.3/src/wheel/_commands/convert.py` |
| events | 8 | 2 | 0 | `wheel-0.46.3/src/wheel/_bdist_wheel.py` |
| tests | 99 | 9 | 9 | `wheel-0.46.3/tests/test_wheelfile.py` |
| docs | 45 | 12 | 3 | `wheel-0.46.3/src/wheel/macosx_libfile.py` |
| debt | 62 | 6 | 2 | `wheel-0.46.3/docs/Makefile` |
| mutation | 1119 | 26 | 93 | `wheel-0.46.3/src/wheel/_bdist_wheel.py` |
| dead_code | 35 | 8 | 3 | `wheel-0.46.3/tests/test_wheelfile.py` |
| credential | 6 | 1 | 0 | `wheel-0.46.3/tests/test_wheelfile.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.3333**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `wheel-0.46.3/tests/commands/test_convert.py` (Hits: 15)
- `wheel-0.46.3/src/wheel/_commands/convert.py` (Hits: 13)
- `wheel-0.46.3/src/wheel/_bdist_wheel.py` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **wheelfile.py** (`wheel-0.46.3/src/wheel/wheelfile.py`) — 10 inbound connections
2. **__init__.py** (`wheel-0.46.3/src/wheel/__init__.py`) — 4 inbound connections
3. **_metadata.py** (`wheel-0.46.3/src/wheel/_metadata.py`) — 4 inbound connections
4. **util.py** (`wheel-0.46.3/tests/commands/util.py`) — 4 inbound connections
5. **__init__.py** (`wheel-0.46.3/src/wheel/_commands/__init__.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_bdist_wheel.py** (`wheel-0.46.3/src/wheel/_bdist_wheel.py`) — 26 outbound dependencies
2. **convert.py** (`wheel-0.46.3/src/wheel/_commands/convert.py`) — 17 outbound dependencies
3. **wheelfile.py** (`wheel-0.46.3/src/wheel/wheelfile.py`) — 13 outbound dependencies
4. **_metadata.py** (`wheel-0.46.3/src/wheel/_metadata.py`) — 11 outbound dependencies
5. **test_convert.py** (`wheel-0.46.3/tests/commands/test_convert.py`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `tags` **(Many-Argument Workhorses)** (@ `wheel-0.46.3/src/wheel/_commands/tags.py`) -> Impact: **56.0** | LOC: 115
- `calculate_macosx_platform_tag` **(Many-Argument Workhorses)** (@ `wheel-0.46.3/src/wheel/macosx_libfile.py`) -> Impact: **47.3** | LOC: 80
  * *Intent:* """ Calculate proper macosx platform tag basing on files which are included to wheel Example platform tag `macosx-10.14-x86_64` """
- `test_pack` **(Many-Argument Workhorses)** (@ `wheel-0.46.3/tests/commands/test_pack.py`) -> Impact: **30.1** | LOC: 64
- `get_tag` **(Compute Cores)** (@ `wheel-0.46.3/src/wheel/_bdist_wheel.py`) -> Impact: **28.3** | LOC: 57
  * *Intent:* # bdist sets self.plat_name if unset, we should only use it for purepy # wheels if the user supplied it. if self.plat_name_supplied: plat_name = cast(...
- `egg2dist` **(Many-Argument Workhorses)** (@ `wheel-0.46.3/src/wheel/_bdist_wheel.py`) -> Impact: **25.5** | LOC: 70
  * *Intent:* """Convert an .egg-info directory into a .dist-info directory"""
- `pack` **(Many-Argument Workhorses)** (@ `wheel-0.46.3/src/wheel/_commands/pack.py`) -> Impact: **24.9** | LOC: 59
  * *Intent:* """Repack a previously unpacked wheel directory into a new wheel file. The .dist-info/WHEEL file must contain one or more tags so that the target whee...
- `license_paths` **(Compute Cores)** (@ `wheel-0.46.3/src/wheel/_bdist_wheel.py`) -> Impact: **24.8** | LOC: 43
- `convert` **(Many-Argument Workhorses)** (@ `wheel-0.46.3/src/wheel/_commands/convert.py`) -> Impact: **24.6** | LOC: 51
- `open` **(Stateful Encapsulated Methods)** (@ `wheel-0.46.3/src/wheel/wheelfile.py`) -> Impact: **24.0** | LOC: 33
- `extract_macosx_min_system_version` **(Defensive Guards)** (@ `wheel-0.46.3/src/wheel/macosx_libfile.py`) -> Impact: **22.6** | LOC: 56

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `wheel-0.46.3/src/wheel` | 9 | 1244.36 | 22.55% | 1.39% |
| `wheel-0.46.3/src/wheel/_commands` | 5 | 586.04 | 40.83% | 0.0% |
| `wheel-0.46.3/tests/commands` | 6 | 405.52 | 18.46% | 0.0% |
| `wheel-0.46.3/tests` | 4 | 113.44 | 8.98% | 0.0% |
| `wheel-0.46.3/docs` | 2 | 48.8 | 0.0% | 0.0% |
| `wheel-0.46.3` | 2 | 22.58 | 0.0% | 0.0% |
| `wheel-0.46.3/tests/testdata` | 1 | 0.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `wheel-0.46.3/src/wheel/_bdist_wheel.py` -> **12.516%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `wheel-0.46.3/src/wheel/_bdist_wheel.py` -> **100.0%** Exposure
- `wheel-0.46.3/src/wheel/_commands/convert.py` -> **100.0%** Exposure
- `wheel-0.46.3/src/wheel/_commands/pack.py` -> **100.0%** Exposure
- `wheel-0.46.3/src/wheel/_commands/tags.py` -> **100.0%** Exposure
- `wheel-0.46.3/src/wheel/_metadata.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `wheel-0.46.3/tests/test_wheelfile.py` -> **11** Orphaned Functions | **0** Duplicates
- `wheel-0.46.3/tests/commands/test_tags.py` -> **10** Orphaned Functions | **0** Duplicates
- `wheel-0.46.3/tests/commands/test_convert.py` -> **6** Orphaned Functions | **0** Duplicates
- `wheel-0.46.3/tests/commands/test_unpack.py` -> **3** Orphaned Functions | **0** Duplicates
- `wheel-0.46.3/tests/test_metadata.py` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `154` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `wheel-0.46.3/src/wheel/_bdist_wheel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.438)
- **Top Global Matches:** file_cluster_6: 6.438, file_cluster_4: 8.234, file_cluster_15: 15.982
- **Magnitude:** 518.9 | **LOC:** 617 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 48.919; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.6%), Complexity Load (formerly Cognitive Load) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 67.4419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tag` **(Compute Cores)** (Impact: 28.3)
    * *Intent:* # bdist sets self.plat_name if unset, we should only use it for purepy # wheels if the user supplied...
  * `egg2dist` **(Many-Argument Workhorses)** (Impact: 25.5)
    * *Intent:* """Convert an .egg-info directory into a .dist-info directory"""
  * `license_paths` **(Compute Cores)** (Impact: 24.8)
  * `get_abi_tag` **(I/O & Config Routines)** (Impact: 21.9)
    * *Intent:* """Return the ABI tag based on SOABI (if available) or emulate SOABI (PyPy2)."""
  * `run` **(Compute Cores)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 295
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 121`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 20`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 48.919
  * `Betweenness (structural):` 0.013228 | `Closeness (structural):` 0.047619
  * `Imports (Out-Degree: 5):` .__version__, ._metadata, ._setuptools_logging, .macosx_libfile, .wheelfile, __future__, collections.abc, email.generator...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/src/wheel/_commands/convert.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.622)
- **Top Global Matches:** file_cluster_9: 6.622, file_cluster_15: 9.148, file_cluster_16: 10.168
- **Magnitude:** 317.36 | **LOC:** 338 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 34.71; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (69.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `__init__` **(Compute Cores)** (Impact: 20.5)
  * `convert_pkg_info` **(Compute Cores)** (Impact: 17.0)
  * `generate_contents` **(Compute Cores)** (Impact: 14.0)
  * `generate_contents` **(Compute Cores)** (Impact: 12.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 176
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 64`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 13`, Imports & Includes `import: 17`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.71
  * `Betweenness (structural):` 0.009259 | `Closeness (structural):` 0.116667
  * `Imports (Out-Degree: 3):` ..__version__, .._metadata, ..wheelfile, __future__, abc, collections, collections.abc, email.message...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/src/wheel/macosx_libfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.187)
- **Top Global Matches:** file_cluster_6: 7.187, file_cluster_4: 9.472, file_cluster_9: 16.199
- **Magnitude:** 306.02 | **LOC:** 487 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 27.332; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.0%), Connectivity (formerly Api Exposure) (51.0%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calculate_macosx_platform_tag` **(Many-Argument Workhorses)** (Impact: 47.3)
    * *Intent:* """ Calculate proper macosx platform tag basing on files which are included to wheel Example platfor...
  * `extract_macosx_min_system_version` **(Defensive Guards)** (Impact: 22.6)
  * `read_mach_header` **(Compute Cores)** (Impact: 16.3)
  * `get_base_class_and_magic_number` **(Compute Cores)** (Impact: 13.4)
  * `swap32` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 75`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 15`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.332
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.053571
  * `Imports (Out-Degree: 0):` __future__, ctypes, io, os, sys, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/src/wheel/wheelfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.351)
- **Top Global Matches:** file_cluster_12: 7.351, file_cluster_16: 8.791, file_cluster_15: 8.987
- **Magnitude:** 213.04 | **LOC:** 242 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **13**; blast radius 163.397; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (56.6%)
- **Documentation Coverage:** 78.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Stateful Encapsulated Methods)** (Impact: 24.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.5)
  * `write_files` **(Compute Cores)** (Impact: 14.9)
  * `writestr` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `close` **(Compute Cores)** (Impact: 7.8)
    * *Intent:* # Write RECORD if self.fp is not None and self.mode == "w" and self._file_hashes: data = StringIO() ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 45`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 12`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 163.397
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.36526
  * `Imports (Out-Degree: 0):` __future__, _typeshed, base64, csv, hashlib, io, logging, os.path...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/tests/commands/test_convert.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.887)
- **Top Global Matches:** file_cluster_15: 7.887, file_cluster_0: 8.098, file_cluster_13: 8.376
- **Magnitude:** 162.32 | **LOC:** 292 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 19.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.4%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bdist_wininst_path` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* # As bdist_wininst is no longer present in Python, and carrying .exe files in the # tarball is risky...
  * `test_convert_egg_directory` **(Defensive Guards)** (Impact: 9.6)
  * `test_convert_bdist_wininst` **(Defensive Guards)** (Impact: 8.3)
  * `test_convert_egg_file` **(Defensive Guards)** (Impact: 8.1)
  * `expected_wheel_filename` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 13`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 1`, Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, _pytest.fixtures, commands.util, email.message, pathlib, pytest, textwrap, wheel...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/src/wheel/_metadata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.282)
- **Top Global Matches:** file_cluster_5: 7.282, file_cluster_12: 8.747, file_cluster_0: 9.825
- **Magnitude:** 146.42 | **LOC:** 185 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 68.282; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.4%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pkginfo_to_metadata` **(Compute Cores)** (Impact: 14.0)
    * *Intent:* """ Convert .egg-info directory with PKG-INFO to the Metadata 2.1 format """
  * `generate_requirements` **(Compute Cores)** (Impact: 12.8)
  * `split_sections` **(Generic / Templated Code)** (Impact: 12.6)
  * `requires_to_requires_dist` **(Generic / Templated Code)** (Impact: 7.7)
    * *Intent:* """Return the version specifier for a requirement in PEP 345/566 fashion."""
  * `convert_requirements` **(Generic / Templated Code)** (Impact: 6.2)
    * *Intent:* """Yield Requires-Dist: strings for parsed requirements strings."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 25`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 8`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 68.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.1947
  * `Imports (Out-Degree: 0):` __future__, collections.abc, email.message, email.parser, functools, itertools, os.path, packaging.requirements...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/src/wheel/_commands/tags.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.426)
- **Top Global Matches:** file_cluster_3: 7.426, file_cluster_8: 20.723, file_cluster_6: 33.494
- **Magnitude:** 131.46 | **LOC:** 141 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 30.669; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%), Complexity Load (formerly Cognitive Load) (55.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tags` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `_compute_tags` **(Stateful Encapsulated Methods)** (Impact: 7.5)
    * *Intent:* """Add or replace tags. Supports dot-separated tags"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 30.669
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.102941
  * `Imports (Out-Degree: 1):` ..wheelfile, __future__, collections.abc, email.parser, email.policy, itertools, os
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/tests/commands/test_tags.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.248)
- **Top Global Matches:** file_cluster_13: 7.248, file_cluster_15: 7.695, file_cluster_2: 7.985
- **Magnitude:** 97.6 | **LOC:** 233 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 19.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.0%), Complexity Load (formerly Cognitive Load) (30.3%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_permission_bits` **(Defensive Guards)** (Impact: 6.7)
  * `test_plat_tags` **(Defensive Guards)** (Impact: 3.4)
  * `test_multi_tags` **(Defensive Guards)** (Impact: 2.8)
  * `test_python_tags` **(Defensive Guards)** (Impact: 2.5)
  * `test_abi_tags` **(Defensive Guards)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 45`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .util, __future__, pathlib, pytest, shutil, subprocess, wheel.wheelfile, zipfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/tests/commands/test_pack.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.758)
- **Top Global Matches:** file_cluster_9: 6.758, file_cluster_15: 12.726, file_cluster_16: 12.733
- **Magnitude:** 87.6 | **LOC:** 93 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 19.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.5%), Connectivity (formerly Api Exposure) (3.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pack` **(Many-Argument Workhorses)** (Impact: 30.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .util, __future__, email.message, email.parser, email.policy, os, pytest, zipfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/tests/test_wheelfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.124)
- **Top Global Matches:** file_cluster_13: 7.124, file_cluster_15: 7.307, file_cluster_11: 8.411
- **Magnitude:** 75.04 | **LOC:** 205 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 19.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.9%), Complexity Load (formerly Cognitive Load) (14.4%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_timestamp` **(Defensive Guards)** (Impact: 7.0)
  * `test_attributes` **(Defensive Guards)** (Impact: 6.2)
    * *Intent:* # With the change from ZipFile.write() to .writestr(), we need to manually # set member attributes. ...
  * `test_weak_hash_algorithm` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_testzip` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_write_str` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 12`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, pathlib, pytest, stat, sys, wheel.wheelfile, zipfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/src/wheel/_commands/pack.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.635)
- **Top Global Matches:** file_cluster_9: 8.635, file_cluster_0: 9.605, file_cluster_15: 10.29
- **Magnitude:** 69.1 | **LOC:** 85 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 30.669; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pack` **(Many-Argument Workhorses)** (Impact: 24.9)
    * *Intent:* """Repack a previously unpacked wheel directory into a new wheel file. The .dist-info/WHEEL file mus...
  * `compute_tagline` **(Generic / Templated Code)** (Impact: 6.2)
    * *Intent:* """Compute a tagline from a list of tags. :param tags: A list of tags :return: A tagline """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 30.669
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.102941
  * `Imports (Out-Degree: 1):` ..wheelfile, __future__, email.generator, email.parser, email.policy, os.path, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/src/wheel/_commands/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.955)
- **Top Global Matches:** file_cluster_15: 4.955, file_cluster_11: 7.523, file_cluster_2: 7.631
- **Magnitude:** 52.26 | **LOC:** 154 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 82.256; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Guard Balance (formerly Safety Score) (54.6%), Connectivity (formerly Api Exposure) (53.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_build_tag` **(Compute Cores)** (Impact: 6.0)
  * `tags_f` **(Compute Cores)** (Impact: 5.1)
  * `main` **(Defensive Guards)** (Impact: 3.6)
  * `parser` **(I/O & Config Routines)** (Impact: 3.0)
  * `unpack_f` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 82.256
  * `Betweenness (structural):` 0.047619 | `Closeness (structural):` 0.128571
  * `Imports (Out-Degree: 6):` ..__version__, ..wheelfile, .convert, .pack, .tags, .unpack, __future__, argparse...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.419)
- **Top Global Matches:** file_cluster_2: 6.419, file_cluster_17: 8.028, file_cluster_12: 8.18
- **Magnitude:** 30.48 | **LOC:** 154 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (4.4%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `latex` **(I/O & Config Routines)** (Impact: 1.3)
  * `texinfo` **(I/O & Config Routines)** (Impact: 1.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/tests/commands/util.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.467)
- **Top Global Matches:** file_cluster_15: 7.467, file_cluster_2: 7.56, file_cluster_13: 8.181
- **Magnitude:** 26.2 | **LOC:** 44 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 55.384; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (23.3%), Complexity Load (formerly Cognitive Load) (20.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_command` **(Many-Argument Workhorses)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 55.384
  * `Betweenness (structural):` 0.034392 | `Closeness (structural):` 0.142857
  * `Imports (Out-Degree: 1):` __future__, io, os, pytest, subprocess, sys, unittest.mock, wheel._commands
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/tests/test_sdist.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 8.032)
- **Top Global Matches:** file_cluster_2: 8.032, file_cluster_15: 8.386, file_cluster_11: 8.739
- **Magnitude:** 24.64 | **LOC:** 52 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 19.016; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.5%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_compare_sdists` **(Type Conversions)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pathlib, pytest, subprocess, sys, tarfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.869)
- **Top Global Matches:** file_cluster_2: 1.869, file_cluster_17: 4.58, file_cluster_13: 5.537
- **Magnitude:** 21.58 | **LOC:** 39 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 19.016; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` distutils.core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/tests/commands/test_unpack.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.804)
- **Top Global Matches:** file_cluster_13: 6.804, file_cluster_2: 8.184, file_cluster_15: 8.359
- **Magnitude:** 21.28 | **LOC:** 80 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 19.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.5%), Connectivity (formerly Api Exposure) (6.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_unpack` **(Defensive Guards)** (Impact: 2.6)
  * `test_chmod_outside_unpack_tree` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_unpack_executable_bit` **(Annotated & Test Methods)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .util, __future__, pathlib, platform, pytest, stat, wheel.wheelfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/docs/make.bat` (BATCH | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.051)
- **Top Global Matches:** file_cluster_2: 2.051, file_cluster_17: 4.936, file_cluster_13: 6.252
- **Magnitude:** 18.32 | **LOC:** 191 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/src/wheel/_commands/unpack.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.899)
- **Top Global Matches:** file_cluster_15: 6.899, file_cluster_2: 7.34, file_cluster_11: 7.942
- **Magnitude:** 15.86 | **LOC:** 31 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 30.669; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (57.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* """Unpack a wheel. Wheel content will be unpacked to {dest}/{name}-{ver}, where {name} is the packag...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 30.669
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.102941
  * `Imports (Out-Degree: 1):` ..wheelfile, __future__, pathlib
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/src/wheel/bdist_wheel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.08)
- **Top Global Matches:** file_cluster_2: 4.08, file_cluster_17: 5.147, file_cluster_13: 5.755
- **Magnitude:** 15.32 | **LOC:** 27 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 35.18; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.18
  * `Betweenness (structural):` 0.007937 | `Closeness (structural):` 0.035714
  * `Imports (Out-Degree: 1):` ._bdist_wheel, setuptools.command.bdist_wheel, typing, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/src/wheel/metadata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.958)
- **Top Global Matches:** file_cluster_2: 3.958, file_cluster_17: 5.0, file_cluster_13: 5.497
- **Magnitude:** 15.3 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 27.098; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 23`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.098
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035714
  * `Imports (Out-Degree: 1):` ._metadata, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/src/wheel/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.056)
- **Top Global Matches:** file_cluster_2: 4.056, file_cluster_17: 5.401, file_cluster_13: 5.819
- **Magnitude:** 12.04 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 52.861; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 52.861
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.196429
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wheel-0.46.3/tests/test_metadata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.979)
- **Top Global Matches:** file_cluster_2: 6.979, file_cluster_15: 7.302, file_cluster_11: 7.597
- **Magnitude:** 11.58 | **LOC:** 97 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 19.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Connectivity (formerly Api Exposure) (4.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pkginfo_to_metadata` **(I/O & Config Routines)** (Impact: 3.4)
  * `test_metadata_deprecated` **(Defensive Guards)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, pathlib, pytest, wheel, wheel._metadata
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/tests/commands/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wheel-0.46.3/src/wheel/__main__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.856)
- **Top Global Matches:** file_cluster_11: 5.856, file_cluster_2: 7.545, file_cluster_15: 7.641
- **Magnitude:** 9.74 | **LOC:** 26 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 19.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (59.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Interface Declarations)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ._commands, __future__, os.path, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `wheel-0.46.3/tests/commands/util.py` (PYTHON) | Magnitude: 26.2 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 8), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `wheel-0.46.3/src/wheel/_setuptools_logging.py` (PYTHON) | Magnitude: 7.58 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `wheel-0.46.3/src/wheel/_commands/__init__.py` -> **Severity: 4.696** (Bridge: 0.0476 * Flux: 98.6166%)
- `wheel-0.46.3/src/wheel/_bdist_wheel.py` -> **Severity: 1.323** (Bridge: 0.0132 * Flux: 100.0%)
- `wheel-0.46.3/src/wheel/_commands/convert.py` -> **Severity: 0.926** (Bridge: 0.0093 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `wheel-0.46.3/src/wheel/wheelfile.py` -> **Severity: 25.986** (Embedded: 0.3653 * Error Risk: 71.1446%)
- `wheel-0.46.3/src/wheel/_metadata.py` -> **Severity: 15.222** (Embedded: 0.1947 * Error Risk: 78.1801%)
- `wheel-0.46.3/src/wheel/__init__.py` -> **Severity: 9.962** (Embedded: 0.1964 * Error Risk: 50.7142%)
- `wheel-0.46.3/src/wheel/_commands/convert.py` -> **Severity: 9.289** (Embedded: 0.1167 * Error Risk: 79.6213%)
- `wheel-0.46.3/tests/commands/util.py` -> **Severity: 7.652** (Embedded: 0.1429 * Error Risk: 53.5654%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `wheel-0.46.3/src/wheel/wheelfile.py` -> **Severity: 12899.768** (Blast Radius: 163.397 * Doc Risk: 78.9474%)
- `wheel-0.46.3/src/wheel/_commands/__init__.py` -> **Severity: 8225.6** (Blast Radius: 82.256 * Doc Risk: 100.0%)
- `wheel-0.46.3/tests/commands/util.py` -> **Severity: 5538.4** (Blast Radius: 55.384 * Doc Risk: 100.0%)
- `wheel-0.46.3/src/wheel/_commands/convert.py` -> **Severity: 3471.0** (Blast Radius: 34.71 * Doc Risk: 100.0%)
- `wheel-0.46.3/src/wheel/_bdist_wheel.py` -> **Severity: 3299.19** (Blast Radius: 48.919 * Doc Risk: 67.4419%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 708 call pairs -- scoped 19.6%, unique 0.0%, ambiguous 0.6%, external 79.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 708 | 19.6% | 0.0% | 0.6% | 79.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 21 source files by call graph, 0 headers by include count, 8 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `wheel-0.46.3/src/wheel/wheelfile.py` | 11 | 28 | 35 |
| `wheel-0.46.3/src/wheel/_metadata.py` | 3 | 3 | 9 |
| `wheel-0.46.3/src/wheel/_commands/convert.py` | 2 | 3 | 2 |
| `wheel-0.46.3/src/wheel/_bdist_wheel.py` | 1 | 1 | 6 |
| `wheel-0.46.3/src/wheel/_commands/pack.py` | 1 | 1 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 9 | 9 | 0 |
| packaging | 3 | 3 | 0 |
| setuptools | 2 | 3 | 0 |
| _pytest | 1 | 1 | 0 |
| _typeshed | 1 | 1 | 0 |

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
