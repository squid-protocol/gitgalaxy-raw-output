# ARCHITECTURAL_BRIEF: distlib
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
- **Scope:** 90 analyzed artifact(s), 13480 LOC.
- **Load-bearing artifact:** `distlib-0.4.0/distlib/compat.py` -- 18 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `distlib-0.4.0/distlib/compat.py` -- pulls in 45 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `distlib-0.4.0/distlib/util.py` at magnitude 2527.68 (structural weight, not risk).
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
| Total Artifacts | 177 |
| Analyzed Artifacts (Scanned) | 90 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 87 |
| Total LOC | 13480 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 50.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2172 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4022 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4904 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 51 | 12161 | 56.7% |
| PLAINTEXT | 23 | 0 | 25.6% |
| JSON | 9 | 219 | 10.0% |
| C | 2 | 820 | 2.2% |
| SHELL | 2 | 90 | 2.2% |
| LIVECODE | 2 | 186 | 2.2% |
| HTML | 1 | 4 | 1.1% |

## 4.1 SOURCE ENCODINGS
All 90 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 59%, Large Core Modules (3) 23%, Declarative / Non-Code 4%, Large Core Modules 4%, Parameter Forwarders Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 67 | 74.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 23 | 25.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 87*

**Composition by Extension & Reason:**
- `no_extension`: 26x Unsupported Format (.undeterminable), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Binary Format Detected)
- `.gz`: 9x Excluded (Explicitly Denied Extension: '.gz')
- `.whl`: 7x Excluded (Unsupported Extension: '.whl')
- `.exe`: 6x Excluded (Explicitly Denied Extension: '.exe')
- `.bin`: 6x Excluded (Unsupported Extension: '.bin')
- `.zip`: 5x Excluded (Explicitly Denied Extension: '.zip')
- `.egg-info`: 3x Excluded (Unsupported Extension: '.egg-info')
- `.rst`: 2x Excluded (Unsupported Extension: '.rst')
- `.vcxproj`: 2x Excluded (Unsupported Extension: '.vcxproj')
- `.cfg`: 2x Excluded (Unsupported Extension: '.cfg')
- `.tar`: 2x Excluded (Explicitly Denied Extension: '.tar')
- `.bz2`: 2x Excluded (Explicitly Denied Extension: '.bz2')
- `.sln`: 1x Excluded (Unsupported Extension: '.sln')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.rc`: 1x Excluded (Unsupported Extension: '.rc')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 79.2 | 18.9 | 6.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.2 | 37.8 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 72.7 | 5.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 92.3 | 21.9 | 2.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.3 | 0.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.0 | 23.8 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 334 | 27 | 17 | `distlib-0.4.0/distlib/util.py` |
| cleanup | 296 | 26 | 14 | `distlib-0.4.0/distlib/wheel.py` |
| guards | 640 | 29 | 24 | `distlib-0.4.0/distlib/compat.py` |
| danger | 384 | 27 | 13 | `distlib-0.4.0/distlib/util.py` |
| concurrency | 54 | 14 | 1 | `distlib-0.4.0/distlib/database.py` |
| connectivity | 856 | 37 | 33 | `distlib-0.4.0/distlib/util.py` |
| io | 334 | 25 | 11 | `distlib-0.4.0/distlib/util.py` |
| crypto | 11 | 10 | 1 | `distlib-0.4.0/distlib/compat.py` |
| ipc | 42 | 8 | 0 | `distlib-0.4.0/tests/test_scripts.py` |
| time | 6 | 3 | 0 | `distlib-0.4.0/distlib/util.py` |
| serialization | 14 | 7 | 0 | `distlib-0.4.0/distlib/util.py` |
| regex | 149 | 12 | 3 | `distlib-0.4.0/distlib/version.py` |
| events | 130 | 16 | 3 | `distlib-0.4.0/distlib/locators.py` |
| tests | 1246 | 16 | 44 | `distlib-0.4.0/tests/test_util.py` |
| docs | 296 | 30 | 8 | `distlib-0.4.0/distlib/database.py` |
| debt | 89 | 20 | 4 | `distlib-0.4.0/distlib/database.py` |
| mutation | 7745 | 38 | 302 | `distlib-0.4.0/distlib/util.py` |
| dead_code | 41 | 17 | 1 | `distlib-0.4.0/distlib/util.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 4 | 3 | 0 | `distlib-0.4.0/tests/minimext/build_wheels.sh` |
| ui | 4 | 2 | 0 | `distlib-0.4.0/PKG-INFO` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `distlib-0.4.0/distlib/util.py` (Hits: 43)
- `distlib-0.4.0/tests/test_scripts.py` (Hits: 43)
- `distlib-0.4.0/distlib/wheel.py` (Hits: 32)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **compat.py** (`distlib-0.4.0/distlib/compat.py`) — 18 inbound connections
2. **util.py** (`distlib-0.4.0/distlib/util.py`) — 17 inbound connections
3. **__init__.py** (`distlib-0.4.0/distlib/__init__.py`) — 16 inbound connections
4. **compat.py** (`distlib-0.4.0/tests/compat.py`) — 13 inbound connections
5. **support.py** (`distlib-0.4.0/tests/support.py`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **compat.py** (`distlib-0.4.0/distlib/compat.py`) — 45 outbound dependencies
2. **util.py** (`distlib-0.4.0/distlib/util.py`) — 27 outbound dependencies
3. **wheel.py** (`distlib-0.4.0/distlib/wheel.py`) — 26 outbound dependencies
4. **test_database.py** (`distlib-0.4.0/tests/test_database.py`) — 20 outbound dependencies
5. **test_wheel.py** (`distlib-0.4.0/tests/test_wheel.py`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `install` **(Many-Argument Workhorses)** (@ `distlib-0.4.0/distlib/wheel.py`) -> Impact: **114.5** | LOC: 232
  * *Intent:* """ Install a wheel to the specified paths. If kwarg ``warner`` is specified, it should be a callable, which will be called with two tuples indicating...
- `find` **(Many-Argument Workhorses)** (@ `distlib-0.4.0/distlib/locators.py`) -> Impact: **70.1** | LOC: 106
  * *Intent:* """ Find a distribution and all distributions it depends on. :param requirement: The requirement specifying the distribution to find, or a Distributio...
- `parse_requirement` **(Compute Cores)** (@ `distlib-0.4.0/distlib/util.py`) -> Impact: **62.7** | LOC: 122
  * *Intent:* """ Parse a requirement passed in as a string. Return a Container whose attributes contain the various parts of the requirement. """
- `build` **(Many-Argument Workhorses)** (@ `distlib-0.4.0/distlib/wheel.py`) -> Impact: **59.6** | LOC: 119
  * *Intent:* """ Build a wheel from files in specified paths, and use any specified tags when determining the name of the wheel. """
- `_translate_pattern` **(Many-Argument Workhorses)** (@ `distlib-0.4.0/distlib/manifest.py`) -> Impact: **51.7** | LOC: 54
- `convert_url_to_download_info` **(Many-Argument Workhorses)** (@ `distlib-0.4.0/distlib/locators.py`) -> Impact: **51.5** | LOC: 69
  * *Intent:* """ See if a URL is a candidate for a download URL for a project (the URL has typically been scraped from an HTML page). If it is, a dictionary is ret...
- `_write_script` **(Many-Argument Workhorses)** (@ `distlib-0.4.0/distlib/scripts.py`) -> Impact: **50.3** | LOC: 54
- `unarchive` **(Many-Argument Workhorses)** (@ `distlib-0.4.0/distlib/util.py`) -> Impact: **50.3** | LOC: 66
- `_best_version` **(Stateful Encapsulated Methods)** (@ `distlib-0.4.0/distlib/metadata.py`) -> Impact: **50.2** | LOC: 70
  * *Intent:* """Detect the best version depending on the fields used."""
- `set` **(Defensive Guards)** (@ `distlib-0.4.0/distlib/metadata.py`) -> Impact: **49.9** | LOC: 37
  * *Intent:* """Control then set a metadata field."""

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `distlib-0.4.0/distlib` | 13 | 11787.14 | 50.7% | 25.73% |
| `distlib-0.4.0/tests` | 18 | 4757.3 | 24.83% | 0.0% |
| `distlib-0.4.0/PC` | 2 | 654.8 | 32.69% | 4.83% |
| `distlib-0.4.0/tests/scripts` | 10 | 100.91 | 0.4% | 0.0% |
| `distlib-0.4.0/tests/minimext` | 4 | 68.12 | 9.72% | 0.0% |
| `distlib-0.4.0` | 4 | 52.34 | 3.42% | 4.85% |
| `distlib-0.4.0/distlib.egg-info` | 4 | 49.62 | 3.42% | 4.85% |
| `distlib-0.4.0/tests/minimext/minimext` | 2 | 36.42 | 7.8% | 0.0% |
| `distlib-0.4.0/tests/fake_dists/choxie-2.0.0.9.dist-info` | 2 | 30.88 | 0.0% | 0.0% |
| `distlib-0.4.0/tests/fake_dists/towel_stuff-0.1.dist-info` | 2 | 30.82 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `distlib-0.4.0/distlib/database.py` -> **72.7392%** Exposure
- `distlib-0.4.0/distlib/version.py` -> **70.8496%** Exposure
- `distlib-0.4.0/distlib/locators.py` -> **52.9579%** Exposure
- `distlib-0.4.0/distlib/compat.py` -> **43.6144%** Exposure
- `distlib-0.4.0/distlib/scripts.py` -> **28.1406%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `distlib-0.4.0/PC/launcher.c` -> **100.0%** Exposure
- `distlib-0.4.0/distlib/compat.py` -> **100.0%** Exposure
- `distlib-0.4.0/distlib/index.py` -> **100.0%** Exposure
- `distlib-0.4.0/distlib/locators.py` -> **100.0%** Exposure
- `distlib-0.4.0/distlib/manifest.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `distlib-0.4.0/distlib/compat.py` -> **0** Orphaned Functions | **4** Duplicates
- `distlib-0.4.0/distlib/version.py` -> **0** Orphaned Functions | **4** Duplicates
- `distlib-0.4.0/PC/launcher.c` -> **2** Orphaned Functions | **0** Duplicates
- `distlib-0.4.0/distlib/database.py` -> **0** Orphaned Functions | **2** Duplicates
- `distlib-0.4.0/distlib/locators.py` -> **0** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `7` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `367` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `distlib-0.4.0/distlib/util.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.613)
- **Top Global Matches:** file_cluster_12: 7.613, file_cluster_4: 8.796, file_cluster_15: 10.157
- **Magnitude:** 2527.68 | **LOC:** 1985 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **27**; blast radius 49.402; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.1%), Connectivity (formerly Api Exposure) (86.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 76.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_requirement` **(Compute Cores)** (Impact: 62.7)
    * *Intent:* """ Parse a requirement passed in as a string. Return a Container whose attributes contain the vario...
  * `unarchive` **(Many-Argument Workhorses)** (Impact: 50.3)
  * `parse_marker` **(Compute Cores)** (Impact: 34.1)
    * *Intent:* """ Parse a marker string and return a dictionary containing a marker expression. The dictionary wil...
  * `read` **(Compute Cores)** (Impact: 30.9)
  * `configure_custom` **(Defensive Guards)** (Impact: 27.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 420 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 1350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 356`, Structural Keywords (return/def/void/export) `structural_boundaries: 313`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 510`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 43`, Public / Exported Surface `api: 121`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 32`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.402
  * `Betweenness (structural):` 0.000702 | `Closeness (structural):` 0.198127
  * `Imports (Out-Degree: 2):` .DistlibException, .compat, _aix_support, _osx_support, codecs, collections, contextlib, csv...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/wheel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.569)
- **Top Global Matches:** file_cluster_4: 7.569, file_cluster_6: 10.076, file_cluster_12: 12.294
- **Magnitude:** 1518.88 | **LOC:** 1106 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 9.931; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.6%)
- **Documentation Coverage:** 75.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install` **(Many-Argument Workhorses)** (Impact: 114.5)
    * *Intent:* """ Install a wheel to the specified paths. If kwarg ``warner`` is specified, it should be a callabl...
  * `build` **(Many-Argument Workhorses)** (Impact: 59.6)
    * *Intent:* """ Build a wheel from files in specified paths, and use any specified tags when determining the nam...
  * `update` **(Many-Argument Workhorses)** (Impact: 49.5)
    * *Intent:* """ Update the contents of a wheel in a generic way. The modifier should be a callable which expects...
  * `compatible_tags` **(I/O & Config Routines)** (Impact: 36.9)
    * *Intent:* """ Return (pyver, abi, arch) tuples compatible with this Python. """
  * `process_shebang` **(Compute Cores)** (Impact: 22.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 292 instances
* *State Mutation (weighted view):* 977
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 201`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 393`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 32`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.931
  * `Betweenness (structural):` 4.3e-05 | `Closeness (structural):` 0.039326
  * `Imports (Out-Degree: 6):` .DistlibException, .__version__, .compat, .database, .metadata, .util, .version, __future__...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/locators.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.425)
- **Top Global Matches:** file_cluster_4: 7.425, file_cluster_12: 8.207, file_cluster_16: 10.261
- **Magnitude:** 1407.24 | **LOC:** 1296 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 11.05; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (53.0%)
- **Documentation Coverage:** 23.5955% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find` **(Many-Argument Workhorses)** (Impact: 70.1)
    * *Intent:* """ Find a distribution and all distributions it depends on. :param requirement: The requirement spe...
  * `convert_url_to_download_info` **(Many-Argument Workhorses)** (Impact: 51.5)
    * *Intent:* """ See if a URL is a candidate for a download URL for a project (the URL has typically been scraped...
  * `locate` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* """ Find the most recent distribution which matches the given requirement. :param requirement: A req...
  * `_get_project` **(Stateful Encapsulated Methods)** (Impact: 31.6)
  * `_should_queue` **(Stateful Encapsulated Methods)** (Impact: 25.9)
    * *Intent:* """ Determine whether a link URL from a referring page and with a particular "rel" attribute should ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 240 instances
* *Async & Concurrency (weighted view):* 20
* *State Mutation (weighted view):* 811
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 169`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 331`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 53`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.05
  * `Betweenness (structural):` 0.000681 | `Closeness (structural):` 0.042351
  * `Imports (Out-Degree: 7):` .DistlibException, .compat, .database, .metadata, .util, .version, .wheel, dummy_threading...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/metadata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.515)
- **Top Global Matches:** file_cluster_4: 6.515, file_cluster_6: 10.402, file_cluster_12: 11.571
- **Magnitude:** 1316.14 | **LOC:** 1032 | **CtrlFlow:** 36.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **12**; blast radius 16.276; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.1%)
- **Documentation Coverage:** 72.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_best_version` **(Stateful Encapsulated Methods)** (Impact: 50.2)
    * *Intent:* """Detect the best version depending on the fields used."""
  * `set` **(Defensive Guards)** (Impact: 49.9)
    * *Intent:* """Control then set a metadata field."""
  * `__getattribute__` **(Compute Cores)** (Impact: 38.4)
  * `__setattr__` **(Many-Argument Workhorses)** (Impact: 35.9)
  * `get_requirements` **(Many-Argument Workhorses)** (Impact: 35.5)
    * *Intent:* """ Base method to get dependencies, given a set of extras to satisfy and an optional environment co...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 186 instances
* *State Mutation (weighted view):* 616
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 244`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 44`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.276
  * `Betweenness (structural):` 0.001511 | `Closeness (structural):` 0.080257
  * `Imports (Out-Degree: 5):` .DistlibException, .__version__, .compat, .markers, .util, .version, __future__, codecs...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/database.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.981)
- **Top Global Matches:** file_cluster_12: 6.981, file_cluster_7: 9.105, file_cluster_5: 9.471
- **Magnitude:** 1291.58 | **LOC:** 1330 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 13.563; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (86.3%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (72.7%)
- **Documentation Coverage:** 25.8065% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_metadata` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `write_installed_files` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* """ Writes the ``RECORD`` file, using the ``paths`` iterable passed in. Any existing ``RECORD`` file...
  * `provides_distribution` **(Many-Argument Workhorses)** (Impact: 23.9)
    * *Intent:* """ Iterates over all distributions to find which distributions provide *name*. If a *version* is pr...
  * `_yield_distributions` **(Stateful Encapsulated Methods)** (Impact: 23.5)
    * *Intent:* """ Yield .dist-info and/or .egg(-info) distributions. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 198 instances
* *State Mutation (weighted view):* 677
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 281`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 29`, Public / Exported Surface `api: 54`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 61`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.563
  * `Betweenness (structural):` 0.00149 | `Closeness (structural):` 0.055056
  * `Imports (Out-Degree: 7):` .DistlibException, .compat, .metadata, .resources, .util, .version, __future__, base64...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.475)
- **Top Global Matches:** file_cluster_12: 6.475, file_cluster_15: 6.958, file_cluster_16: 8.274
- **Magnitude:** 1066.78 | **LOC:** 1138 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **45**; blast radius 65.981; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (92.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.8%)
- **Documentation Coverage:** 71.8954% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `which` **(Many-Argument Workhorses)** (Impact: 39.0)
    * *Intent:* # Implementation from Python 3.3 """Given a command, mode, and a PATH string, return the path which ...
  * `match_hostname` **(Compute Cores)** (Impact: 24.6)
    * *Intent:* """Verify that *cert* (in decoded format as returned by SSLSocket.getpeercert()) matches the *hostna...
  * `detect_encoding` **(Defensive Guards)** (Impact: 24.3)
    * *Intent:* """ The detect_encoding() function is used to detect the encoding that should be used to decode a Py...
  * `cfg_convert` **(Defensive Guards)** (Impact: 20.8)
    * *Intent:* """Default converter for the cfg:// protocol."""
  * `update` **(Defensive Guards)** (Impact: 20.6)
    * *Intent:* '''od.update(E, **F) -> None. Update od from dict/iterable E and F. If E is a dict instance, does: f...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 166 instances
* *State Mutation (weighted view):* 547
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 215`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 65`, Imports & Includes `import: 59`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 27`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 65.981
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.208771
  * `Imports (Out-Degree: 0):` ConfigParser, HTMLParser, Queue, StringIO, __builtin__, __future__, _abcoll, builtins...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_database.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.055)
- **Top Global Matches:** file_cluster_12: 7.055, file_cluster_15: 8.979, file_cluster_16: 10.109
- **Magnitude:** 967.84 | **LOC:** 1036 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 8.782; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.4%), Connectivity (formerly Api Exposure) (65.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (32.5%)
- **Documentation Coverage:** 98.1132% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_provides` **(Compute Cores)** (Impact: 28.3)
    * *Intent:* # Test for looking up distributions by what they provide checkLists = lambda x, y: self.assertEqual(...
  * `test_graph_disconnected_to_dot` **(Compute Cores)** (Impact: 19.8)
  * `setUp` **(Compute Cores)** (Impact: 17.3)
  * `test_get_distributions` **(I/O & Config Routines)** (Impact: 13.2)
    * *Intent:* # Lookup all distributions found in the ``sys.path``. # This test could potentially pick up other in...
  * `test_make_graph_egg` **(Compute Cores)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 156 instances
* *State Mutation (weighted view):* 603
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 291`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 58`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Test Assertions `test: 142`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.000289 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 8):` __future__, base64, cgi, compat, distlib, distlib.compat, distlib.database, distlib.metadata...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.104)
- **Top Global Matches:** file_cluster_12: 8.104, file_cluster_4: 8.257, file_cluster_16: 8.662
- **Magnitude:** 789.54 | **LOC:** 751 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 20.217; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.2%)
- **Documentation Coverage:** 91.0256% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_pep_440_key` **(Compute Cores)** (Impact: 45.8)
  * `_suggest_semantic_version` **(Stateful Encapsulated Methods)** (Impact: 26.2)
    * *Intent:* """ Try to suggest a semantic form for a version for which _suggest_normalized_version couldn't come...
  * `_legacy_key` **(Stateful Encapsulated Methods)** (Impact: 18.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 15.3)
  * `_adjust_local` **(Stateful Encapsulated Methods)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 129 instances
* *State Mutation (weighted view):* 426
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 168`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 7`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.217
  * `Betweenness (structural):` 0.000255 | `Closeness (structural):` 0.09575
  * `Imports (Out-Degree: 2):` .compat, .util, logging, re
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_wheel.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.598)
- **Top Global Matches:** file_cluster_15: 7.598, file_cluster_12: 8.387, file_cluster_4: 8.49
- **Magnitude:** 696.4 | **LOC:** 773 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 8.782; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.3%), Connectivity (formerly Api Exposure) (60.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_is_compatible` **(I/O & Config Routines)** (Impact: 32.2)
  * `test_abi` **(Compute Cores)** (Impact: 21.1)
  * `test_mount_extensions` **(Compute Cores)** (Impact: 12.5)
  * `test_is_compatible_limited_abi` **(Compute Cores)** (Impact: 12.3)
  * `test_custom_executable` **(Compute Cores)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 109 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 447
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 229`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 34`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 126`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.001055 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 11):` __future__, compat, distlib, distlib.compat, distlib.database, distlib.manifest, distlib.metadata, distlib.scripts...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/PC/launcher.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.414)
- **Top Global Matches:** file_cluster_4: 5.414, file_cluster_16: 9.408, file_cluster_15: 10.758
- **Magnitude:** 653.8 | **LOC:** 1056 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 7.91; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%), Complexity Load (formerly Cognitive Load) (65.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_executable_and_args` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `cleanup_standard_io` **(I/O & Config Routines)** (Impact: 29.7)
    * *Intent:* /* * Closes the Windows standard I/O handles (GetStdHandle) * in a best-effort manner. Ensures that ...
  * `process` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `find_shebang` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `MessageBoxTimeoutA` **(Stateful Encapsulated Methods)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 105 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 144`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Shlwapi.h, io.h, stdio.h, stdlib.h, windows.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `distlib-0.4.0/tests/test_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.337)
- **Top Global Matches:** file_cluster_12: 7.337, file_cluster_15: 7.505, file_cluster_13: 8.771
- **Magnitude:** 551.82 | **LOC:** 952 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 9.715; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.7%), Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_events` **(Compute Cores)** (Impact: 21.0)
  * `build_files_tree` **(Compute Cores)** (Impact: 12.8)
  * `test_unarchive` **(Defensive Guards)** (Impact: 11.8)
  * `test_sequencer_basic` **(I/O & Config Routines)** (Impact: 10.6)
  * `test_parse_requirement` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* # Empty requirements for empty in ('', '#this should be ignored'): self.assertIsNone(parse_requireme...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 272
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 152`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 60`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 214`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.715
  * `Betweenness (structural):` 0.00014 | `Closeness (structural):` 0.025281
  * `Imports (Out-Degree: 5):` compat, distlib, distlib.compat, distlib.util, io, itertools, logging, logging.handlers...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/scripts.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.281)
- **Top Global Matches:** file_cluster_4: 7.281, file_cluster_6: 8.888, file_cluster_12: 13.206
- **Magnitude:** 523.56 | **LOC:** 448 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 10.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 70.3704% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_write_script` **(Many-Argument Workhorses)** (Impact: 50.3)
  * `_get_shebang` **(Many-Argument Workhorses)** (Impact: 34.6)
  * `_copy_script` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `_build_shebang` **(Stateful Encapsulated Methods)** (Impact: 19.8)
    * *Intent:* """ Build a shebang line. In the simple case (on Windows, or a shebang line which is not too long or...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 105`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 9`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.082
  * `Betweenness (structural):` 0.000192 | `Closeness (structural):` 0.025682
  * `Imports (Out-Degree: 3):` .compat, .resources, .util, io, java, logging, os, re...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_scripts.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.977)
- **Top Global Matches:** file_cluster_15: 7.977, file_cluster_13: 8.78, file_cluster_16: 9.63
- **Magnitude:** 482.64 | **LOC:** 455 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 8.782; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.9%), Connectivity (formerly Api Exposure) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.7%)
- **Documentation Coverage:** 95.7447% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_test` **(Compute Cores)** (Impact: 23.9)
  * `test_generation` **(Compute Cores)** (Impact: 20.2)
  * `test_windows` **(Type Conversions)** (Impact: 14.7)
  * `test_variant_configuration` **(Type Conversions)** (Impact: 14.6)
  * `test_script_run` **(Compute Cores)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 158`
* *Architecture:* File & Network I/O `io: 43`, Public / Exported Surface `api: 25`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 101`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.000231 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 5):` __future__, compat, distlib.compat, distlib.scripts, distlib.util, os, shutil, subprocess...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/index.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.247)
- **Top Global Matches:** file_cluster_12: 6.247, file_cluster_15: 8.021, file_cluster_16: 8.428
- **Magnitude:** 416.3 | **LOC:** 509 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 8.977; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.2%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `download_file` **(Many-Argument Workhorses)** (Impact: 40.5)
    * *Intent:* """ This is a convenience method for downloading a file from an URL. Normally, this will be a file f...
  * `upload_file` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `__init__` **(Defensive Guards)** (Impact: 15.3)
    * *Intent:* """ Initialise an instance. :param url: The URL of the index. If not specified, the URL for PyPI is ...
  * `encode_request` **(Many-Argument Workhorses)** (Impact: 12.1)
    * *Intent:* """ Encode fields and files for posting to an HTTP server. :param fields: The fields to send as a li...
  * `get_sign_command` **(Many-Argument Workhorses)** (Impact: 11.1)
    * *Intent:* """ Return a suitable command for signing a file. :param filename: The pathname to the file to be si...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 62 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 98`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.977
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.016854
  * `Imports (Out-Degree: 3):` .DistlibException, .compat, .util, dummy_threading, hashlib, logging, os, shutil...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/resources.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.97)
- **Top Global Matches:** file_cluster_12: 6.97, file_cluster_15: 7.03, file_cluster_16: 7.16
- **Magnitude:** 405.16 | **LOC:** 359 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 13.907; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 79.3651% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iterator` **(Compute Cores)** (Impact: 16.5)
  * `get` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* """ Get a resource into the cache, :param resource: A :class:`Resource` instance. :return: The pathn...
  * `_find` **(Stateful Encapsulated Methods)** (Impact: 13.0)
  * `finder` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* """ Return a resource finder for a package. :param package: The name of the package. :return: A :cla...
  * `get_resources` **(Type Conversions)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 87`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 30`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.907
  * `Betweenness (structural):` 6.4e-05 | `Closeness (structural):` 0.067978
  * `Imports (Out-Degree: 2):` .DistlibException, .util, __future__, _frozen_importlib, _frozen_importlib_external, bisect, io, logging...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/manifest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.014)
- **Top Global Matches:** file_cluster_6: 6.014, file_cluster_4: 9.344, file_cluster_8: 16.266
- **Magnitude:** 358.38 | **LOC:** 385 | **CtrlFlow:** 34.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 10.455; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 23.8095% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_translate_pattern` **(Many-Argument Workhorses)** (Impact: 51.7)
  * `process_directive` **(Compute Cores)** (Impact: 39.5)
    * *Intent:* """ Process a directive which either adds some files from ``allfiles`` to ``files``, or removes some...
  * `_parse_directive` **(Stateful Encapsulated Methods)** (Impact: 23.1)
    * *Intent:* # # Private API # """ Validate a directive. :param directive: The directive to validate. :return: A ...
  * `_include_pattern` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `sorted` **(Type Conversions)** (Impact: 11.4)
    * *Intent:* """ Return sorted files in directory order """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 63`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 10`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.455
  * `Betweenness (structural):` 0.000255 | `Closeness (structural):` 0.025682
  * `Imports (Out-Degree: 3):` .DistlibException, .compat, .util, fnmatch, logging, os, re, stat...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_index.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.482)
- **Top Global Matches:** file_cluster_15: 7.482, file_cluster_13: 7.959, file_cluster_12: 8.288
- **Magnitude:** 335.66 | **LOC:** 360 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 8.782; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (91.1%), Guard Balance (formerly Safety Score) (68.9%), Connectivity (formerly Api Exposure) (57.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUpClass` **(Compute Cores)** (Impact: 19.6)
  * `load_package_metadata` **(Compute Cores)** (Impact: 11.2)
  * `test_upload` **(Defensive Guards)** (Impact: 8.2)
  * `check_testdist_available` **(Compute Cores)** (Impact: 6.8)
  * `tearDownClass` **(Defensive Guards)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 49 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 103`
* *Architecture:* File & Network I/O `io: 28`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Test Assertions `test: 49`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.000459 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 7):` codecs, compat, distlib, distlib.compat, distlib.index, distlib.metadata, distlib.util, dummy_threading...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.446)
- **Top Global Matches:** file_cluster_15: 7.446, file_cluster_2: 9.011, file_cluster_13: 9.026
- **Magnitude:** 330.7 | **LOC:** 665 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 8.782; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (62.3%), Guard Balance (formerly Safety Score) (52.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_440` **(I/O & Config Routines)** (Impact: 35.3)
    * *Intent:* # compatible release matching for s in ('foo (1.2)', 'foo (~= 1.2)'): m = NM(s) for should_match in ...
  * `test_matcher` **(I/O & Config Routines)** (Impact: 8.6)
    * *Intent:* # NormalizedMatcher knows how to parse stuff like: # # Project (>=version, ver2) constraints = ('zop...
  * `test_hash` **(Type Conversions)** (Impact: 6.1)
  * `test_prereleases` **(I/O & Config Routines)** (Impact: 5.6)
  * `test_ordering` **(Compute Cores)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 66`, Commented-Out Code `dead_code: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 34`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 133`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.00029 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 3):` compat, distlib.version, doctest, logging, os, support, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_metadata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.429)
- **Top Global Matches:** file_cluster_12: 7.429, file_cluster_15: 8.284, file_cluster_13: 9.33
- **Magnitude:** 316.14 | **LOC:** 660 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 8.782; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.8%), Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.9%)
- **Documentation Coverage:** 96.8254% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_requirements` **(Type Conversions)** (Impact: 13.2)
  * `test_metadata_versions` **(I/O & Config Routines)** (Impact: 4.4)
    * *Intent:* # Test fields and metadata versions
  * `test_attribute_access` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_valid` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* """ Tests to check that missing and invalid metadata is caught. """
  * `test_write_metadata` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # check support of non-ASCII values tmp_dir = self.mkdtemp() my_file = os.path.join(tmp_dir, 'f') me...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 180`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 33`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 2`, Test Assertions `test: 156`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.000167 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 5):` __future__, codecs, compat, distlib, distlib.compat, distlib.metadata, json, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_locators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.507)
- **Top Global Matches:** file_cluster_13: 7.507, file_cluster_15: 7.944, file_cluster_12: 8.024
- **Magnitude:** 294.1 | **LOC:** 561 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 8.782; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.6%), Connectivity (formerly Api Exposure) (53.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dependency_finder` **(I/O & Config Routines)** (Impact: 18.2)
  * `test_all_versions` **(I/O & Config Routines)** (Impact: 6.7)
  * `test_scraper` **(Annotated & Test Methods)** (Impact: 5.8)
  * `test_dir` **(Type Conversions)** (Impact: 5.3)
  * `test_path` **(Type Conversions)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 118`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 128`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.000407 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 5):` __future__, compat, distlib.compat, distlib.database, distlib.locators, logging, os, posixpath...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/support.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.175)
- **Top Global Matches:** file_cluster_12: 6.175, file_cluster_15: 8.307, file_cluster_16: 9.049
- **Magnitude:** 279.14 | **LOC:** 325 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **15**; blast radius 24.059; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (70.7%), Connectivity (formerly Api Exposure) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.4386% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_logs` **(Compute Cores)** (Impact: 8.8)
    * *Intent:* """Return all log messages with given level. *level* defaults to logging.WARNING. For log calls with...
  * `setUp` **(Encapsulated Accessors)** (Impact: 6.1)
  * `assertIsFile` **(Defensive Guards)** (Impact: 5.7)
  * `write_file` **(Defensive Guards)** (Impact: 5.1)
    * *Intent:* """Write a file at the given path. path can be a string, a tuple or a list; if it's a tuple or list,...
  * `get_request` **(Defensive Guards)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 57`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 10`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.059
  * `Betweenness (structural):` 0.000298 | `Closeness (structural):` 0.11868
  * `Imports (Out-Degree: 2):` codecs, compat, distlib, dummy_threading, logging, logging.handlers, os, shutil...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_resources.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.642)
- **Top Global Matches:** file_cluster_15: 7.642, file_cluster_13: 8.192, file_cluster_11: 8.984
- **Magnitude:** 210.9 | **LOC:** 269 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 8.782; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.5%), Guard Balance (formerly Safety Score) (56.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iterator` **(Type Conversions)** (Impact: 6.9)
  * `test_iterator` **(Type Conversions)** (Impact: 6.4)
  * `test_filepath` **(Compute Cores)** (Impact: 3.8)
  * `test_bytes_path` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_existing_resource` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 85`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 24`, Imports & Includes `import: 9`
* *Defense:* Test Assertions `test: 98`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.000363 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 5):` __future__, compat, distlib, distlib.resources, distlib.util, operator, os, support...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/distlib/markers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.173)
- **Top Global Matches:** file_cluster_12: 8.173, file_cluster_16: 8.76, file_cluster_10: 8.926
- **Magnitude:** 152.48 | **LOC:** 165 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 11.709; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `evaluate` **(Defensive Guards)** (Impact: 29.6)
    * *Intent:* """ Evaluate a marker expression returned by the :func:`parse_requirement` function in the specified...
  * `interpret` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """ Interpret a marker and return a result depending on environment. :param marker: The marker to in...
  * `default_context` **(I/O & Config Routines)** (Impact: 5.7)
  * `_is_literal` **(Encapsulated Accessors)** (Impact: 4.4)
  * `interpret_parsed` **(Type Conversions)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.709
  * `Betweenness (structural):` 0.000128 | `Closeness (structural):` 0.067416
  * `Imports (Out-Degree: 3):` .compat, .util, .version, os, platform, re, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/tests/test_manifest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.668)
- **Top Global Matches:** file_cluster_15: 6.668, file_cluster_2: 7.666, file_cluster_13: 7.817
- **Magnitude:** 145.16 | **LOC:** 253 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 8.782; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (63.6%), Guard Balance (formerly Safety Score) (55.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_invalid` **(Compute Cores)** (Impact: 6.3)
  * `test_find_warnings` **(I/O & Config Routines)** (Impact: 6.0)
  * `get_files` **(Type Conversions)** (Impact: 3.6)
  * `test_findall` **(Type Conversions)** (Impact: 2.1)
  * `test_sorting` **(Type Conversions)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 60`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 44`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.782
  * `Betweenness (structural):` 0.000199 | `Closeness (structural):` 0.014981
  * `Imports (Out-Degree: 4):` compat, distlib, distlib.manifest, logging, logging.handlers, os, re, support
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `distlib-0.4.0/PKG-INFO` (LIVECODE | Tier 4)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.652)
- **Top Global Matches:** file_cluster_1: 6.652, file_cluster_3: 48.368, file_cluster_8: 70.156
- **Magnitude:** 43.96 | **LOC:** 119 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (19.4%), Complexity Load (formerly Cognitive Load) (13.7%), Connectivity (formerly Api Exposure) (2.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyPI_[Truncated]` **(I/O & Config Routines)** (Impact: 30.6)
    * *Intent:* * The package ``distlib.locators``, which allows finding distributions, whether
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.91
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `distlib-0.4.0/distlib/resources.py` (PYTHON) | Magnitude: 405.16 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 215), Structural Keywords (return/def/void/export) (structural_boundaries: 98), State Mutation (state_mutation: 87), Variable Declarations (core_var_decl: 64)
- `distlib-0.4.0/distlib/version.py` (PYTHON) | Magnitude: 789.54 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 449), State Mutation (state_mutation: 168), Variable Declarations (core_var_decl: 150), snake_case Names (design_snake_case: 141)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `distlib-0.4.0/tests/minimext/calculate.c` (C) | Magnitude: 21.3 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Preprocessor Directives & Macros (macros: 15), Calls & Signatures With Arguments (args: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `distlib-0.4.0/tests/distlib_tests.py` (PYTHON) | Magnitude: 16.26 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 12), State Mutation (state_mutation: 1), Private Scope (private/static/_name) (encapsulation: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `distlib-0.4.0/distlib/metadata.py` -> **Severity: 0.151** (Bridge: 0.0015 * Flux: 100.0%)
- `distlib-0.4.0/distlib/database.py` -> **Severity: 0.127** (Bridge: 0.0015 * Flux: 85.0%)
- `distlib-0.4.0/distlib/util.py` -> **Severity: 0.07** (Bridge: 0.0007 * Flux: 100.0%)
- `distlib-0.4.0/distlib/locators.py` -> **Severity: 0.068** (Bridge: 0.0007 * Flux: 100.0%)
- `distlib-0.4.0/distlib/manifest.py` -> **Severity: 0.026** (Bridge: 0.0003 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `distlib-0.4.0/distlib/util.py` -> **Severity: 17.252** (Embedded: 0.1981 * Error Risk: 87.075%)
- `distlib-0.4.0/distlib/compat.py` -> **Severity: 15.398** (Embedded: 0.2088 * Error Risk: 73.7537%)
- `distlib-0.4.0/distlib/__init__.py` -> **Severity: 9.889** (Embedded: 0.2006 * Error Risk: 49.2858%)
- `distlib-0.4.0/tests/support.py` -> **Severity: 8.396** (Embedded: 0.1187 * Error Risk: 70.7419%)
- `distlib-0.4.0/tests/compat.py` -> **Severity: 8.176** (Embedded: 0.1468 * Error Risk: 55.6895%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `distlib-0.4.0/distlib/__init__.py` -> **Severity: 6974.3** (Blast Radius: 69.743 * Doc Risk: 100.0%)
- `distlib-0.4.0/distlib/compat.py` -> **Severity: 4743.73** (Blast Radius: 65.981 * Doc Risk: 71.8954%)
- `distlib-0.4.0/distlib/util.py` -> **Severity: 3800.155** (Blast Radius: 49.402 * Doc Risk: 76.9231%)
- `distlib-0.4.0/distlib/version.py` -> **Severity: 1840.265** (Blast Radius: 20.217 * Doc Risk: 91.0256%)
- `distlib-0.4.0/tests/support.py` -> **Severity: 1814.977** (Blast Radius: 24.059 * Doc Risk: 75.4386%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4227 call pairs -- scoped 27.6%, unique 0.0%, ambiguous 9.5%, external 62.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 4003 | 28.4% | 0.0% | 10.0% | 61.5% |
| c | 124 | 21.0% | 0.0% | 0.0% | 79.0% |
| livecode | 88 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 12 | 16.7% | 0.0% | 0.0% | 83.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 37 source files by call graph, 0 headers by include count, 53 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `distlib-0.4.0/distlib/compat.py` | 20 (+2 possible) | 77 | 134 |
| `distlib-0.4.0/distlib/util.py` | 16 (+1 possible) | 79 | 134 |
| `distlib-0.4.0/distlib/metadata.py` | 13 | 71 | 119 |
| `distlib-0.4.0/distlib/wheel.py` | 13 | 61 | 100 |
| `distlib-0.4.0/distlib/version.py` | 11 | 47 | 96 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| dummy_threading | 5 | 5 | 0 |
| Queue | 2 | 2 | 0 |
| urllib2 | 2 | 2 | 0 |
| urlparse | 2 | 2 | 0 |
| BaseHTTPServer | 1 | 1 | 0 |
| ConfigParser | 1 | 1 | 0 |
| HTMLParser | 1 | 1 | 0 |
| SimpleHTTPServer | 1 | 1 | 0 |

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
