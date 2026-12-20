# ARCHITECTURAL_BRIEF: ptyprocess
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
- **Scope:** 15 analyzed artifact(s), 914 LOC.
- **Load-bearing artifact:** `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` -- pulls in 16 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` at magnitude 602.64 (structural weight, not risk).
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
| Analyzed Artifacts (Scanned) | 15 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 914 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 62.5% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0714 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.175 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4615 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 11 | 750 | 73.3% |
| YAML | 2 | 21 | 13.3% |
| MAKEFILE | 1 | 143 | 6.7% |
| XML | 1 | 0 | 6.7% |

## 4.1 SOURCE ENCODINGS
All 15 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 33%, Large Core Modules (2) 27%, Parameter Forwarders Files 13%, Declarative / Non-Code 7%, Encapsulated Accessors Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 15 | 100.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.rst`: 3x Excluded (Unsupported Extension: '.rst')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 267 LOC)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 47.7 | 11.6 | 2.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 73.5 | 34.7 | 45.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 15.0 | 1.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 57.8 | 9.7 | 5.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 28.2 | 1.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 29.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 8 | 3 | 1 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| cleanup | 28 | 6 | 6 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| guards | 92 | 7 | 18 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| danger | 50 | 5 | 4 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| concurrency | 11 | 4 | 2 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| connectivity | 61 | 9 | 8 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| io | 41 | 8 | 11 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `ptyprocess-0.7.0/docs/Makefile` |
| time | 2 | 1 | 0 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 35 | 6 | 8 | `ptyprocess-0.7.0/tests/test_spawn.py` |
| docs | 48 | 10 | 5 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| debt | 62 | 3 | 3 | `ptyprocess-0.7.0/docs/Makefile` |
| mutation | 338 | 11 | 35 | `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` |
| dead_code | 15 | 5 | 3 | `ptyprocess-0.7.0/tests/test_spawn.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` (Hits: 15)
- `ptyprocess-0.7.0/tests/test_spawn.py` (Hits: 11)
- `ptyprocess-0.7.0/ptyprocess/_fork_pty.py` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **ptyprocess.py** (`ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) — 6 inbound connections
2. **__init__.py** (`ptyprocess-0.7.0/ptyprocess/__init__.py`) — 5 inbound connections
3. **util.py** (`ptyprocess-0.7.0/ptyprocess/util.py`) — 2 inbound connections
4. **_fork_pty.py** (`ptyprocess-0.7.0/ptyprocess/_fork_pty.py`) — 1 inbound connections
5. **test.yml** (`ptyprocess-0.7.0/.github/workflows/test.yml`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ptyprocess.py** (`ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) — 16 outbound dependencies
2. **test_spawn.py** (`ptyprocess-0.7.0/tests/test_spawn.py`) — 8 outbound dependencies
3. **test_invalid_binary.py** (`ptyprocess-0.7.0/tests/test_invalid_binary.py`) — 7 outbound dependencies
4. **test_preexec_fn.py** (`ptyprocess-0.7.0/tests/test_preexec_fn.py`) — 5 outbound dependencies
5. **_fork_pty.py** (`ptyprocess-0.7.0/ptyprocess/_fork_pty.py`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `spawn` **(Many-Argument Workhorses)** (@ `ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) -> Impact: **74.3** | LOC: 166
- `which` **(Many-Argument Workhorses)** (@ `ptyprocess-0.7.0/ptyprocess/util.py`) -> Impact: **39.0** | LOC: 61
  * *Intent:* # This is copied from Python 3.4.1 """Given a command, mode, and a PATH string, return the path which conforms to the given mode on the PATH, or None ...
- `isalive` **(Defensive Guards)** (@ `ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) -> Impact: **23.6** | LOC: 76
  * *Intent:* '''This tests if the child process is running or not. This is non-blocking. If the child was terminated then this will read the exitstatus or signalst...
- `terminate` **(Defensive Guards)** (@ `ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) -> Impact: **19.3** | LOC: 39
  * *Intent:* '''This forces a child process to terminate. It starts nicely with SIGHUP and SIGINT. If "force" is True then moves onto SIGKILL. This returns True if...
- `waitnoecho` **(Compute Cores)** (@ `ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) -> Impact: **13.4** | LOC: 26
  * *Intent:* '''This waits until the terminal ECHO flag is set False. This returns True if the echo mode is off. This returns False if the ECHO flag was not set Fa...
- `_interactive_repl_unicode` **(Defensive Guards)** (@ `ptyprocess-0.7.0/tests/test_spawn.py`) -> Impact: **11.1** | LOC: 48
  * *Intent:* """Test Call and response with echo ON/OFF."""
- `wait` **(Compute Cores)** (@ `ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) -> Impact: **9.9** | LOC: 28
  * *Intent:* '''This waits until the child exits. This is a blocking call. This will not read any data from the child, so this will block forever if the child has ...
- `_setecho` **(Stateful Encapsulated Methods)** (@ `ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) -> Impact: **9.8** | LOC: 23
  * *Intent:* # setecho and setwinsize are pulled out here because on some platforms, we need # to do this from the child before we exec()
- `_make_eof_intr` **(Defensive Guards)** (@ `ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) -> Impact: **8.9** | LOC: 39
  * *Intent:* """Set constants _EOF and _INTR. This avoids doing potentially costly operations on module load. """
- `__repr__` **(Compute Cores)** (@ `ptyprocess-0.7.0/ptyprocess/ptyprocess.py`) -> Impact: **7.7** | LOC: 13

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `ptyprocess-0.7.0/ptyprocess` | 4 | 726.2 | 31.27% | 3.75% |
| `ptyprocess-0.7.0/tests` | 6 | 147.62 | 7.55% | 0.0% |
| `ptyprocess-0.7.0/docs` | 1 | 34.46 | 3.89% | 0.0% |
| `ptyprocess-0.7.0` | 2 | 28.34 | 0.0% | 0.0% |
| `ptyprocess-0.7.0/docs/images` | 1 | 10.52 | 0.0% | 0.0% |
| `ptyprocess-0.7.0/.github/workflows` | 1 | 3.58 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` -> **15.0059%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` -> **100.0%** Exposure
- `ptyprocess-0.7.0/ptyprocess/util.py` -> **100.0%** Exposure
- `ptyprocess-0.7.0/ptyprocess/_fork_pty.py` -> **99.9997%** Exposure
- `ptyprocess-0.7.0/setup.py` -> **31.0026%** Exposure
- `ptyprocess-0.7.0/ptyprocess/__init__.py` -> **16.7982%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `ptyprocess-0.7.0/tests/test_spawn.py` -> **7** Orphaned Functions | **0** Duplicates
- `ptyprocess-0.7.0/tests/test_wait.py` -> **3** Orphaned Functions | **0** Duplicates
- `ptyprocess-0.7.0/tests/test_echo.py` -> **2** Orphaned Functions | **0** Duplicates
- `ptyprocess-0.7.0/tests/test_preexec_fn.py` -> **2** Orphaned Functions | **0** Duplicates
- `ptyprocess-0.7.0/tests/test_invalid_binary.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `50` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.852)
- **Top Global Matches:** file_cluster_12: 6.852, file_cluster_15: 8.313, file_cluster_4: 8.396
- **Magnitude:** 602.64 | **LOC:** 843 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 194.271; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Connectivity (formerly Api Exposure) (57.8%)
- **Documentation Coverage:** 26.7606% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spawn` **(Many-Argument Workhorses)** (Impact: 74.3)
  * `isalive` **(Defensive Guards)** (Impact: 23.6)
    * *Intent:* '''This tests if the child process is running or not. This is non-blocking. If the child was termina...
  * `terminate` **(Defensive Guards)** (Impact: 19.3)
    * *Intent:* '''This forces a child process to terminate. It starts nicely with SIGHUP and SIGINT. If "force" is ...
  * `waitnoecho` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* '''This waits until the terminal ECHO flag is set False. This returns True if the echo mode is off. ...
  * `wait` **(Compute Cores)** (Impact: 9.9)
    * *Intent:* '''This waits until the child exits. This is a blocking call. This will not read any data from the c...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 91 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 308
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 126`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 33`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 194.271
  * `Betweenness (structural):` 0.065934 | `Closeness (structural):` 0.428571
  * `Imports (Out-Degree: 2):` ._fork_pty, .util, __builtin__, builtins, codecs, errno, fcntl, io...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `ptyprocess-0.7.0/ptyprocess/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.119)
- **Top Global Matches:** file_cluster_3: 7.119, file_cluster_8: 20.65, file_cluster_6: 33.448
- **Magnitude:** 77.06 | **LOC:** 72 | **CtrlFlow:** 44.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 214.908; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.7%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `which` **(Many-Argument Workhorses)** (Impact: 39.0)
    * *Intent:* # This is copied from Python 3.4.1 """Given a command, mode, and a PATH string, return the path whic...
  * `_access_check` **(Encapsulated Accessors)** (Impact: 5.3)
    * *Intent:* # Check that a given file can be accessed with the correct mode. # Additionally check that `file` is...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 214.908
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.326531
  * `Imports (Out-Degree: 0):` os, shutil, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ptyprocess-0.7.0/tests/test_spawn.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.596)
- **Top Global Matches:** file_cluster_15: 7.596, file_cluster_13: 7.864, file_cluster_16: 7.928
- **Magnitude:** 72.64 | **LOC:** 150 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 33.604; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Complexity Load (formerly Cognitive Load) (29.8%), Connectivity (formerly Api Exposure) (6.4%)
- **Documentation Coverage:** 82.3529% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_interactive_repl_unicode` **(Defensive Guards)** (Impact: 11.1)
    * *Intent:* """Test Call and response with echo ON/OFF."""
  * `_spawn_sh` **(Stateful Encapsulated Methods)** (Impact: 5.9)
    * *Intent:* # given, p = ptyp.spawn(['sh'], env=self.env) p.write(cmd) # exercise, while True: try: outp += p.re...
  * `test_pass_fds` **(Defensive Guards)** (Impact: 3.1)
  * `_canread` **(Encapsulated Accessors)** (Impact: 2.1)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 8`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 2`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` fcntl, os, ptyprocess, ptyprocess.ptyprocess, select, tempfile, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.887)
- **Top Global Matches:** file_cluster_2: 5.887, file_cluster_17: 7.58, file_cluster_15: 7.723
- **Magnitude:** 34.46 | **LOC:** 178 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (4.2%), Complexity Load (formerly Cognitive Load) (3.9%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `latex` **(I/O & Config Routines)** (Impact: 1.3)
  * `texinfo` **(I/O & Config Routines)** (Impact: 1.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Function Declarations `func_start: 24`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/ptyprocess/_fork_pty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.709)
- **Top Global Matches:** file_cluster_15: 7.709, file_cluster_2: 7.718, file_cluster_11: 8.327
- **Magnitude:** 34.46 | **LOC:** 79 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 116.167; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (57.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fork_pty` **(I/O & Config Routines)** (Impact: 6.7)
    * *Intent:* '''This implements a substitute for the forkpty system call. This should be more portable than the p...
  * `pty_make_controlling_tty` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* '''This makes the pseudo-terminal the controlling tty. This should be more portable than the pty.for...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 116.167
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.269231
  * `Imports (Out-Degree: 1):` .util, errno, os, pty
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ptyprocess-0.7.0/tests/test_invalid_binary.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.185)
- **Top Global Matches:** file_cluster_15: 8.185, file_cluster_2: 8.278, file_cluster_11: 8.564
- **Magnitude:** 17.76 | **LOC:** 75 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 33.604; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Complexity Load (formerly Cognitive Load) (6.3%), Connectivity (formerly Api Exposure) (5.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_invalid_binary` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* '''This tests that we correctly handle the case where we attempt to spawn a child process but the ex...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` errno, os, ptyprocess, stat, tempfile, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/tests/test_preexec_fn.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.35)
- **Top Global Matches:** file_cluster_11: 7.35, file_cluster_15: 8.608, file_cluster_13: 9.172
- **Magnitude:** 17.5 | **LOC:** 59 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 33.604; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.2%), Connectivity (formerly Api Exposure) (8.8%), Complexity Load (formerly Cognitive Load) (4.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_preexec_error` **(Defensive Guards)** (Impact: 3.5)
  * `test_preexec` **(Defensive Guards)** (Impact: 2.2)
  * `pef` **(Interface Declarations)** (Impact: 1.1)
  * `func` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` os, ptyprocess, shutil, tempfile, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.155)
- **Top Global Matches:** file_cluster_2: 2.155, file_cluster_17: 4.572, file_cluster_13: 5.432
- **Magnitude:** 17.3 | **LOC:** 21 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 33.604; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` distutils.core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/tests/test_wait.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.845)
- **Top Global Matches:** file_cluster_15: 6.845, file_cluster_11: 7.871, file_cluster_13: 8.236
- **Magnitude:** 16.02 | **LOC:** 33 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 33.604; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.1%), Connectivity (formerly Api Exposure) (8.2%), Complexity Load (formerly Cognitive Load) (2.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_wait_twice_longproc` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* """Ensure correct wait status when called twice."""
  * `test_wait_true_shortproc` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """Ensure correct (True) wait status for short-lived processes."""
  * `test_wait_false_shortproc` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """Ensure correct (False) wait status for short-lived processes."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 5`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ptyprocess, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/tests/test_echo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.541)
- **Top Global Matches:** file_cluster_13: 7.541, file_cluster_16: 8.237, file_cluster_15: 8.455
- **Magnitude:** 13.18 | **LOC:** 37 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 33.604; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.1%), Connectivity (formerly Api Exposure) (5.3%), Complexity Load (formerly Cognitive Load) (1.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_read_until_eof` **(Encapsulated Accessors)** (Impact: 3.8)
    * *Intent:* """Read away all output on ``proc`` until EOF."""
  * `test_waitnoecho_forever` **(Defensive Guards)** (Impact: 1.9)
    * *Intent:* """Ensure waitnoecho() with no timeout will return when echo=False."""
  * `test_waitnoecho_timeout` **(Defensive Guards)** (Impact: 1.9)
    * *Intent:* """Ensure waitnoecho() with timeout will return when using stty to unset echo."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 3`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ptyprocess, ptyprocess.ptyprocess, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/ptyprocess/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.098)
- **Top Global Matches:** file_cluster_2: 4.098, file_cluster_17: 5.302, file_cluster_13: 5.721
- **Magnitude:** 12.04 | **LOC:** 5 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 105.012; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 105.012
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.357143
  * `Imports (Out-Degree: 1):` .ptyprocess
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `ptyprocess-0.7.0/readthedocs.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.464)
- **Top Global Matches:** file_cluster_2: 2.464, file_cluster_17: 5.099, file_cluster_13: 6.386
- **Magnitude:** 11.04 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/docs/images/pty_vs_popen.svg` (XML | Tier 2)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 760 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/tests/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ptyprocess-0.7.0/.github/workflows/test.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.788)
- **Top Global Matches:** file_cluster_2: 5.788, file_cluster_13: 7.022, file_cluster_11: 7.087
- **Magnitude:** 3.58 | **LOC:** 25 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 33.604; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (28.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Install dependencies` **(I/O & Config Routines)** (Impact: 1.1)
  * `Run tests` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v2, setup-python@v2
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `ptyprocess-0.7.0/ptyprocess/_fork_pty.py` (PYTHON) | Magnitude: 34.46 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)
- `ptyprocess-0.7.0/tests/test_invalid_binary.py` (PYTHON) | Magnitude: 17.76 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 7), Imports & Includes (import: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` -> **Severity: 6.593** (Bridge: 0.0659 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` -> **Severity: 31.503** (Embedded: 0.4286 * Error Risk: 73.5079%)
- `ptyprocess-0.7.0/ptyprocess/util.py` -> **Severity: 22.045** (Embedded: 0.3265 * Error Risk: 67.5119%)
- `ptyprocess-0.7.0/ptyprocess/__init__.py` -> **Severity: 18.061** (Embedded: 0.3571 * Error Risk: 50.5714%)
- `ptyprocess-0.7.0/ptyprocess/_fork_pty.py` -> **Severity: 15.447** (Embedded: 0.2692 * Error Risk: 57.3744%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `ptyprocess-0.7.0/ptyprocess/util.py` -> **Severity: 7163.593** (Blast Radius: 214.908 * Doc Risk: 33.3333%)
- `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` -> **Severity: 5198.809** (Blast Radius: 194.271 * Doc Risk: 26.7606%)
- `ptyprocess-0.7.0/docs/Makefile` -> **Severity: 3360.4** (Blast Radius: 33.604 * Doc Risk: 100.0%)
- `ptyprocess-0.7.0/tests/test_preexec_fn.py` -> **Severity: 3360.4** (Blast Radius: 33.604 * Doc Risk: 100.0%)
- `ptyprocess-0.7.0/tests/test_spawn.py` -> **Severity: 2767.387** (Blast Radius: 33.604 * Doc Risk: 82.3529%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 240 call pairs -- scoped 29.2%, unique 0.0%, ambiguous 8.8%, external 62.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 240 | 29.2% | 0.0% | 8.8% | 62.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 10 source files by call graph, 0 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `ptyprocess-0.7.0/ptyprocess/ptyprocess.py` | 6 | 16 | 32 |
| `ptyprocess-0.7.0/ptyprocess/util.py` | 2 | 1 | 13 |
| `ptyprocess-0.7.0/ptyprocess/_fork_pty.py` | 1 | 1 | 13 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| __builtin__ | 1 | 1 | 0 |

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
