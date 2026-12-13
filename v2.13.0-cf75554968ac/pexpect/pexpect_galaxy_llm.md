# ARCHITECTURAL_BRIEF: pexpect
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
- **Scope:** 110 analyzed artifact(s), 8093 LOC.
- **Load-bearing artifact:** `pexpect-4.9.0/pexpect/__init__.py` -- 51 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pexpect-4.9.0/pexpect/pty_spawn.py` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pexpect-4.9.0/pexpect/expect.py` at magnitude 514.24 (structural weight, not risk).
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
| Total Artifacts | 136 |
| Analyzed Artifacts (Scanned) | 110 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 26 |
| Total LOC | 8093 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 80.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2024 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0061 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0015 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 93 | 7527 | 84.5% |
| PLAINTEXT | 7 | 0 | 6.4% |
| MARKDOWN | 3 | 0 | 2.7% |
| C | 2 | 69 | 1.8% |
| MAKEFILE | 1 | 124 | 0.9% |
| CSS | 1 | 92 | 0.9% |
| BATCH | 1 | 166 | 0.9% |
| HTML | 1 | 103 | 0.9% |
| SHELL | 1 | 12 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 110 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 24%, Parameter Forwarders Files 21%, Data / Markup / Trivial 18%, Declarative / Non-Code 15%, Large Core Modules (3) 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 100 | 90.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 10 | 9.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 26*

**Composition by Extension & Reason:**
- `.rst`: 15x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.vt`: 3x Excluded (Unsupported Extension: '.vt')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 252 LOC)
- `.cgi`: 1x Unsupported Format (.undeterminable)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.data`: 1x Excluded (Unsupported Extension: '.data')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 88.2 | 24.0 | 16.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.5 | 55.6 | 56.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 4.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 68.3 | 11.6 | 6.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 5.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 30.3 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.6 | 67.5 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 178 | 37 | 4 | `pexpect-4.9.0/pexpect/pty_spawn.py` |
| cleanup | 169 | 40 | 4 | `pexpect-4.9.0/tests/test_which.py` |
| guards | 624 | 64 | 18 | `pexpect-4.9.0/tests/test_expect.py` |
| danger | 245 | 57 | 7 | `pexpect-4.9.0/pexpect/pxssh.py` |
| concurrency | 136 | 32 | 3 | `pexpect-4.9.0/tests/test_async.py` |
| connectivity | 650 | 78 | 13 | `pexpect-4.9.0/tests/test_expect.py` |
| io | 295 | 51 | 7 | `pexpect-4.9.0/tests/test_misc.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 42 | 7 | 0 | `pexpect-4.9.0/tests/test_expect.py` |
| time | 37 | 12 | 1 | `pexpect-4.9.0/tests/test_performance.py` |
| serialization | 4 | 2 | 0 | `pexpect-4.9.0/examples/topip.py` |
| regex | 25 | 11 | 0 | `pexpect-4.9.0/pexpect/spawnbase.py` |
| events | 42 | 19 | 1 | `pexpect-4.9.0/tests/test_socket.py` |
| tests | 475 | 35 | 13 | `pexpect-4.9.0/tests/test_expect.py` |
| docs | 307 | 77 | 6 | `pexpect-4.9.0/pexpect/screen.py` |
| debt | 327 | 47 | 7 | `pexpect-4.9.0/examples/hive.py` |
| mutation | 3754 | 90 | 103 | `pexpect-4.9.0/tests/test_expect.py` |
| dead_code | 287 | 48 | 7 | `pexpect-4.9.0/tests/test_expect.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 2 | 0 | `pexpect-4.9.0/tests/test_ansi.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 3 | 2 | 0 | `pexpect-4.9.0/examples/table_test.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.55**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pexpect-4.9.0/tests/test_misc.py` (Hits: 27)
- `pexpect-4.9.0/tests/test_which.py` (Hits: 18)
- `pexpect-4.9.0/examples/chess2.py` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pexpect-4.9.0/pexpect/__init__.py`) — 51 inbound connections
2. **pty_spawn.py** (`pexpect-4.9.0/pexpect/pty_spawn.py`) — 49 inbound connections
3. **spawnbase.py** (`pexpect-4.9.0/pexpect/spawnbase.py`) — 39 inbound connections
4. **PexpectTestCase.py** (`pexpect-4.9.0/tests/PexpectTestCase.py`) — 30 inbound connections
5. **exceptions.py** (`pexpect-4.9.0/pexpect/exceptions.py`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **pty_spawn.py** (`pexpect-4.9.0/pexpect/pty_spawn.py`) — 13 outbound dependencies
2. **popen_spawn.py** (`pexpect-4.9.0/pexpect/popen_spawn.py`) — 12 outbound dependencies
3. **test_expect.py** (`pexpect-4.9.0/tests/test_expect.py`) — 11 outbound dependencies
4. **test_unicode.py** (`pexpect-4.9.0/tests/test_unicode.py`) — 11 outbound dependencies
5. **hive.py** (`pexpect-4.9.0/examples/hive.py`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `login` **(Many-Argument Workhorses)** (@ `pexpect-4.9.0/pexpect/pxssh.py`) -> Impact: **256.9** | LOC: 218
  * *Intent:* ### TODO: This is getting messy and I'm pretty sure this isn't perfect. ### TODO: I need to draw a flow chart for this. ### TODO: Unit tests for SSH t...
- `run` **(Many-Argument Workhorses)** (@ `pexpect-4.9.0/pexpect/run.py`) -> Impact: **67.2** | LOC: 142
- `main` **(I/O & Config Routines)** (@ `pexpect-4.9.0/examples/topip.py`) -> Impact: **61.2** | LOC: 164
  * *Intent:* # Parse the options, arguments, etc. try: optlist, args = getopt.getopt(sys.argv[1:], 'h?valqs:u:p:n:', ['help','h','?','ipv6','stddev=']) except Exce...
- `main` **(I/O & Config Routines)** (@ `pexpect-4.9.0/examples/hive.py`) -> Impact: **59.5** | LOC: 170
- `read_nonblocking` **(Many-Argument Workhorses)** (@ `pexpect-4.9.0/pexpect/pty_spawn.py`) -> Impact: **38.8** | LOC: 95
  * *Intent:* '''This reads at most size characters from the child application. It includes a timeout. If the read does not complete within the timeout period then ...
- `_spawn` **(Many-Argument Workhorses)** (@ `pexpect-4.9.0/pexpect/pty_spawn.py`) -> Impact: **33.0** | LOC: 72
  * *Intent:* '''This starts the given command in a child process. This does all the fork/exec type of stuff for a pty. This is called by __init__. If args is empty...
- `main` **(I/O & Config Routines)** (@ `pexpect-4.9.0/examples/monitor.py`) -> Impact: **32.8** | LOC: 155
- `expect_exact` **(Many-Argument Workhorses)** (@ `pexpect-4.9.0/pexpect/spawnbase.py`) -> Impact: **31.5** | LOC: 48
- `__interact_copy` **(Many-Argument Workhorses)** (@ `pexpect-4.9.0/pexpect/pty_spawn.py`) -> Impact: **31.3** | LOC: 44
- `split_command_line` **(Compute Cores)** (@ `pexpect-4.9.0/pexpect/utils.py`) -> Impact: **29.8** | LOC: 59
  * *Intent:* '''This splits a command line into a list of arguments. It splits arguments on spaces, but handles embedded quotes, doublequotes, and escaped characte...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pexpect-4.9.0/pexpect` | 19 | 3934.44 | 40.39% | 23.08% |
| `pexpect-4.9.0/tests` | 55 | 3013.62 | 12.77% | 0.0% |
| `pexpect-4.9.0/examples` | 17 | 1301.12 | 45.0% | 0.0% |
| `pexpect-4.9.0/tests/platform_checks` | 7 | 135.16 | 13.1% | 0.0% |
| `pexpect-4.9.0/tests/fakessh` | 1 | 79.44 | 38.13% | 0.0% |
| `pexpect-4.9.0/doc` | 4 | 50.64 | 0.0% | 0.0% |
| `pexpect-4.9.0/tests/platform_checks/CSIGNALTEST` | 1 | 33.16 | 17.14% | 0.0% |
| `pexpect-4.9.0` | 2 | 27.12 | 8.01% | 0.0% |
| `pexpect-4.9.0/pexpect.egg-info` | 4 | 5.7 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pexpect-4.9.0/pexpect/fdpexpect.py` -> **99.8924%** Exposure
- `pexpect-4.9.0/pexpect/socket_pexpect.py` -> **99.391%** Exposure
- `pexpect-4.9.0/pexpect/replwrap.py` -> **95.5022%** Exposure
- `pexpect-4.9.0/pexpect/pxssh.py` -> **92.2675%** Exposure
- `pexpect-4.9.0/pexpect/pty_spawn.py` -> **18.778%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pexpect-4.9.0/pexpect/FSM.py` -> **100.0%** Exposure
- `pexpect-4.9.0/pexpect/_async_pre_await.py` -> **100.0%** Exposure
- `pexpect-4.9.0/pexpect/_async_w_await.py` -> **100.0%** Exposure
- `pexpect-4.9.0/pexpect/expect.py` -> **100.0%** Exposure
- `pexpect-4.9.0/pexpect/fdpexpect.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pexpect-4.9.0/tests/test_expect.py` -> **40** Orphaned Functions | **0** Duplicates
- `pexpect-4.9.0/tests/test_misc.py` -> **31** Orphaned Functions | **0** Duplicates
- `pexpect-4.9.0/tests/test_pxssh.py` -> **22** Orphaned Functions | **2** Duplicates
- `pexpect-4.9.0/tests/test_replwrap.py` -> **12** Orphaned Functions | **0** Duplicates
- `pexpect-4.9.0/tests/test_popen_spawn.py` -> **11** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `400` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pexpect-4.9.0/pexpect/expect.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.595)
- **Top Global Matches:** file_cluster_12: 7.595, file_cluster_9: 8.156, file_cluster_15: 8.371
- **Magnitude:** 514.24 | **LOC:** 372 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 46.699; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.8%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 56.5217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `search` **(Many-Argument Workhorses)** (Impact: 20.0)
    * *Intent:* '''This searches 'buffer' for the first occurrence of one of the search strings. 'freshlen' must ind...
  * `search` **(Many-Argument Workhorses)** (Impact: 19.5)
    * *Intent:* '''This searches 'buffer' for the first occurrence of one of the regular expressions. 'freshlen' mus...
  * `expect_loop` **(Defensive Guards)** (Impact: 17.2)
    * *Intent:* """Blocking expect"""
  * `do_search` **(Compute Cores)** (Impact: 15.2)
  * `new_data` **(Compute Cores)** (Impact: 15.2)
    * *Intent:* # A subsequent call, after a call to existing_data. spawn = self.spawn freshlen = len(data) spawn._b...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 110 instances
* *State Mutation (weighted view):* 342
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 122`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 46.699
  * `Betweenness (structural):` 0.000595 | `Closeness (structural):` 0.289302
  * `Imports (Out-Degree: 2):` .exceptions, time
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/pexpect/pxssh.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.003)
- **Top Global Matches:** file_cluster_4: 8.003, file_cluster_6: 9.709, file_cluster_12: 12.868
- **Magnitude:** 504.22 | **LOC:** 541 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 8.689; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (92.3%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 17.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `login` **(Many-Argument Workhorses)** (Impact: 256.9)
    * *Intent:* ### TODO: This is getting messy and I'm pretty sure this isn't perfect. ### TODO: I need to draw a f...
  * `levenshtein_distance` **(Compute Cores)** (Impact: 10.9)
    * *Intent:* '''This calculates the Levenshtein distance between a and b. '''
  * `set_unique_prompt` **(Compute Cores)** (Impact: 7.1)
    * *Intent:* '''This sets the remote prompt to something more unique than ``#`` or ``$``. This makes it easier fo...
  * `sync_original_prompt` **(Defensive Guards)** (Impact: 7.0)
    * *Intent:* '''This attempts to find the prompt. Basically, press enter and record the response; press enter aga...
  * `prompt` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* '''Match the next shell prompt. This is little more than a short-cut to the :meth:`~pexpect.spawn.ex...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 73`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.689
  * `Betweenness (structural):` 0.00068 | `Closeness (structural):` 0.036697
  * `Imports (Out-Degree: 3):` os, pexpect, re, shlex, sys, time
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/pexpect/pty_spawn.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.637)
- **Top Global Matches:** file_cluster_12: 6.637, file_cluster_15: 7.583, file_cluster_4: 8.014
- **Magnitude:** 498.56 | **LOC:** 861 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **13**; blast radius 99.418; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 23.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_nonblocking` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* '''This reads at most size characters from the child application. It includes a timeout. If the read...
  * `_spawn` **(Many-Argument Workhorses)** (Impact: 33.0)
    * *Intent:* '''This starts the given command in a child process. This does all the fork/exec type of stuff for a...
  * `__interact_copy` **(Many-Argument Workhorses)** (Impact: 31.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 20.9)
  * `terminate` **(Defensive Guards)** (Impact: 19.3)
    * *Intent:* '''This forces a child process to terminate. It starts nicely with SIGHUP and SIGINT. If "force" is ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 217
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 103`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 30`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 32`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 99.418
  * `Betweenness (structural):` 0.00921 | `Closeness (structural):` 0.449179
  * `Imports (Out-Degree: 3):` .exceptions, .spawnbase, .utils, contextlib, errno, os, pty, ptyprocess...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/pexpect/spawnbase.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.983)
- **Top Global Matches:** file_cluster_16: 6.983, file_cluster_12: 7.035, file_cluster_15: 7.192
- **Magnitude:** 441.56 | **LOC:** 537 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **9**; blast radius 77.075; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 54.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expect_exact` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 24.4)
  * `compile_pattern_list` **(Many-Argument Workhorses)** (Impact: 19.7)
    * *Intent:* '''This compiles a pattern-string or a list of pattern-strings. Patterns must be a StringType, EOF, ...
  * `expect_list` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `expect` **(Many-Argument Workhorses)** (Impact: 13.0)
    * *Intent:* '''This seeks through the stream until a pattern is matched. The pattern is overloaded and may take ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 221
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 97`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 22`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 77.075
  * `Betweenness (structural):` 0.018625 | `Closeness (structural):` 0.396949
  * `Imports (Out-Degree: 3):` ._async, .exceptions, .expect, codecs, errno, io, os, re...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/tests/test_expect.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.79)
- **Top Global Matches:** file_cluster_15: 6.79, file_cluster_16: 7.642, file_cluster_12: 7.874
- **Magnitude:** 422.26 | **LOC:** 718 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (47.4%), Complexity Load (formerly Cognitive Load) (22.1%)
- **Documentation Coverage:** 49.4949% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_select_types` **(Stateful Encapsulated Methods)** (Impact: 12.9)
  * `test_waitnoecho_order` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* ''' This tests that we can wait on a child process to set echo mode. For example, this tests that we...
  * `hex_dump` **(Compute Cores)** (Impact: 5.6)
  * `hex_diff` **(Compute Cores)** (Impact: 5.4)
  * `test_expect_exact` **(Defensive Guards)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 35 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 129`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 26`, Test Assertions `test: 82`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .PexpectTestCase, .utils, multiprocessing, os, pexpect, re, signal, subprocess...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/pexpect/screen.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.791)
- **Top Global Matches:** file_cluster_15: 4.791, file_cluster_16: 6.645, file_cluster_12: 6.765
- **Magnitude:** 412.4 | **LOC:** 432 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 10.844; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.3%)
- **Documentation Coverage:** 24.7191% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill_region` **(Many-Argument Workhorses)** (Impact: 16.7)
  * `get_region` **(Many-Argument Workhorses)** (Impact: 13.2)
    * *Intent:* '''This returns a list of lines representing the region. '''
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.7)
    * *Intent:* '''This initializes a blank screen of the given dimensions.'''
  * `insert_abs` **(Many-Argument Workhorses)** (Impact: 7.4)
    * *Intent:* '''This inserts a character at (r,c). Everything under and to the right is shifted right one charact...
  * `put_abs` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* '''Screen array starts at 1 index.'''
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 210
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 92`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.844
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.036697
  * `Imports (Out-Degree: 0):` codecs, copy, sys, warnings
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/examples/hive.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.619)
- **Top Global Matches:** file_cluster_6: 9.619, file_cluster_8: 13.964, file_cluster_4: 15.386
- **Magnitude:** 275.66 | **LOC:** 467 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.5%), Complexity Load (formerly Cognitive Load) (63.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.8%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 59.5)
  * `login` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* # I have to keep a separate list of host names because Python dicts are not ordered. # I want to kee...
  * `resync` **(Many-Argument Workhorses)** (Impact: 12.0)
    * *Intent:* '''This waits for the shell prompt for each host in an effort to try to get them all to the same sta...
  * `refresh` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* '''This waits for the TIMEOUT on each host. '''
  * `parse_host_connect_string` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* '''This parses a host connection string in the form username:password@hostname:port. All fields are ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 51 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 58`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 5`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, atexit, getpass, optparse, os, pexpect, re, readline...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/tests/test_pxssh.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.782)
- **Top Global Matches:** file_cluster_12: 5.782, file_cluster_7: 7.694, file_cluster_5: 9.101
- **Magnitude:** 260.9 | **LOC:** 305 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.3%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ssh_key_string` **(Defensive Guards)** (Impact: 11.0)
  * `test_custom_ssh_cmd_debug` **(Defensive Guards)** (Impact: 6.4)
  * `test_custom_ssh_cmd_debug` **(Defensive Guards)** (Impact: 6.4)
  * `test_ssh_tunnel_string` **(Defensive Guards)** (Impact: 6.3)
  * `test_remote_ssh_tunnel_string` **(Defensive Guards)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 93`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 26`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .PexpectTestCase, os, pexpect, shutil, sys, tempfile, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/tests/test_misc.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.327)
- **Top Global Matches:** file_cluster_15: 7.327, file_cluster_16: 7.926, file_cluster_12: 8.313
- **Magnitude:** 242.42 | **LOC:** 374 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.2%), Complexity Load (formerly Cognitive Load) (41.0%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_searcher_as` **(Stateful Encapsulated Methods)** (Impact: 19.3)
    * *Intent:* # given, given_words = ['alpha', 'beta', 'gamma', 'delta', ] given_search = given_words if searcher ...
  * `test_sighup` **(Compute Cores)** (Impact: 9.5)
  * `test_isatty` **(Defensive Guards)** (Impact: 6.1)
  * `test_isatty_poll` **(Defensive Guards)** (Impact: 6.1)
  * `test_exception_tb` **(Defensive Guards)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 57`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 32`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 1`, Test Assertions `test: 61`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .PexpectTestCase, os, pexpect, re, signal, sys, tempfile, time...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/examples/topip.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.088)
- **Top Global Matches:** file_cluster_8: 11.088, file_cluster_6: 12.073, file_cluster_4: 19.201
- **Magnitude:** 232.72 | **LOC:** 300 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (84.5%), Complexity Load (formerly Cognitive Load) (78.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 61.2)
    * *Intent:* # Parse the options, arguments, etc. try: optlist, args = getopt.getopt(sys.argv[1:], 'h?valqs:u:p:n...
  * `stats` **(Type Conversions)** (Impact: 3.9)
    * *Intent:* '''This returns a dict of the median, average, standard deviation, min and max of the given sequence...
  * `send_alert` **(Parameter Forwarders)** (Impact: 2.9)
    * *Intent:* '''This sends an email alert. '''
  * `exit_with_usage` **(Interface Declarations)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 50 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 56`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, getopt, getpass, os, pexpect, pickle, pprint, smtplib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/pexpect/ANSI.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.888)
- **Top Global Matches:** file_cluster_15: 4.888, file_cluster_11: 7.54, file_cluster_2: 7.699
- **Magnitude:** 219.38 | **LOC:** 352 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 8.581; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_ch` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* '''This puts a character at the current cursor position. The cursor position is moved forward with w...
  * `DoErase` **(Type Conversions)** (Impact: 6.2)
  * `DoEraseLine` **(Type Conversions)** (Impact: 6.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.9)
  * `write` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """Process text, writing it to the virtual screen while handling ANSI escape codes. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 66`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 34`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.581
  * `Betweenness (structural):` 0.000595 | `Closeness (structural):` 0.036697
  * `Imports (Out-Degree: 2):` .FSM, .screen, string
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/pexpect/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.428)
- **Top Global Matches:** file_cluster_6: 7.428, file_cluster_8: 12.061, file_cluster_4: 14.384
- **Magnitude:** 215.04 | **LOC:** 188 | **CtrlFlow:** 37.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 49.139; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `split_command_line` **(Compute Cores)** (Impact: 29.8)
    * *Intent:* '''This splits a command line into a list of arguments. It splits arguments on spaces, but handles e...
  * `poll_ignore_interrupts` **(Defensive Guards)** (Impact: 18.8)
    * *Intent:* '''Simple wrapper around poll to register file descriptors and ignore signals.'''
  * `select_ignore_interrupts` **(Many-Argument Workhorses)** (Impact: 17.0)
    * *Intent:* '''This is a wrapper around select.select() that ignores signals. If select.select raises a select.e...
  * `which` **(Compute Cores)** (Impact: 13.1)
    * *Intent:* '''This takes a given filename; tries to find it in the environment path; then checks if it is execu...
  * `is_executable_file` **(Compute Cores)** (Impact: 7.0)
    * *Intent:* """Checks that path is an executable regular file, or a symlink towards one. This is roughly ``os.pa...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 42`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.139
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.289066
  * `Imports (Out-Degree: 0):` errno, os, select, stat, sys, time
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/pexpect/popen_spawn.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.361)
- **Top Global Matches:** file_cluster_15: 6.361, file_cluster_16: 7.167, file_cluster_11: 8.768
- **Magnitude:** 207.62 | **LOC:** 189 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 5.108; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (86.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%)
- **Documentation Coverage:** 21.0526% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_nonblocking` **(Stateful Encapsulated Methods)** (Impact: 23.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 22.8)
  * `kill` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* '''Sends a Unix signal to the subprocess. Use constants from the :mod:`signal` module to specify whi...
  * `send` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* '''Send data to the subprocess' stdin. Returns the number of bytes written. '''
  * `_read_incoming` **(Stateful Encapsulated Methods)** (Impact: 5.0)
    * *Intent:* """Run in a thread to move output from a pipe to a queue."""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 33 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 41`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.108
  * `Betweenness (structural):` 7.1e-05 | `Closeness (structural):` 0.009174
  * `Imports (Out-Degree: 3):` .exceptions, .spawnbase, .utils, Queue, os, queue, shlex, signal...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/tests/test_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.201)
- **Top Global Matches:** file_cluster_12: 8.201, file_cluster_13: 9.866, file_cluster_15: 9.87
- **Magnitude:** 201.76 | **LOC:** 88 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_replwrap_multiline` **(Defensive Guards)** (Impact: 3.6)
  * `test_eof` **(Defensive Guards)** (Impact: 1.9)
  * `test_timeout` **(Defensive Guards)** (Impact: 1.8)
  * `test_simple_expect` **(Defensive Guards)** (Impact: 1.7)
  * `test_expect_exact` **(Defensive Guards)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 156
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .PexpectTestCase, asyncio, gc, pexpect, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/tests/test_socket.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.266)
- **Top Global Matches:** file_cluster_12: 7.266, file_cluster_15: 8.437, file_cluster_11: 10.052
- **Magnitude:** 187.78 | **LOC:** 269 | **CtrlFlow:** 6.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 4.929; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (58.8%), Guard Balance (formerly Safety Score) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `socket_server` **(Defensive Guards)** (Impact: 12.0)
  * `test_interrupt` **(Compute Cores)** (Impact: 4.9)
  * `test_multiple_interrupts` **(Compute Cores)** (Impact: 4.9)
  * `socket_fn` **(Defensive Guards)** (Impact: 2.8)
  * `spawn` **(Parameter Forwarders)** (Impact: 2.4)
    * *Intent:* """override me with other ways of spawning on a socket"""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 52`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 2`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.929
  * `Betweenness (structural):` 0.000127 | `Closeness (structural):` 0.009174
  * `Imports (Out-Degree: 5):` .PexpectTestCase, errno, multiprocessing, os, pexpect, signal, socket, time...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/pexpect/_async_w_await.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.132)
- **Top Global Matches:** file_cluster_12: 6.132, file_cluster_15: 8.362, file_cluster_7: 8.755
- **Magnitude:** 165.2 | **LOC:** 119 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 16.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.2%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expect_async` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* # First process data that was previously read - if it maches, we don't need # async stuff. idx = exp...
  * `connection_lost` **(Defensive Guards)** (Impact: 7.2)
  * `repl_run_command_async` **(Compute Cores)** (Impact: 6.8)
  * `data_received` **(Defensive Guards)** (Impact: 6.1)
  * `found` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 64
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 19`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.022
  * `Betweenness (structural):` 0.000849 | `Closeness (structural):` 0.171546
  * `Imports (Out-Degree: 3):` asyncio, errno, pexpect, signal, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/pexpect/FSM.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.688)
- **Top Global Matches:** file_cluster_12: 6.688, file_cluster_15: 8.035, file_cluster_7: 9.341
- **Magnitude:** 165.14 | **LOC:** 335 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 11.441; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Connectivity (formerly Api Exposure) (57.6%)
- **Documentation Coverage:** 44.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_transition` **(Many-Argument Workhorses)** (Impact: 11.6)
    * *Intent:* '''This returns (action, next state) given an input_symbol and state. This does not modify the FSM s...
  * `add_transition_list` **(Many-Argument Workhorses)** (Impact: 8.1)
    * *Intent:* '''This adds the same transition for a list of input symbols. You can pass a list or a string. Note ...
  * `DoOperator` **(Compute Cores)** (Impact: 7.6)
  * `add_transition` **(Many-Argument Workhorses)** (Impact: 5.7)
    * *Intent:* '''This adds a transition that associates: (input_symbol, current_state) --> (action, next_state) Th...
  * `add_transition_any` **(Many-Argument Workhorses)** (Impact: 5.3)
    * *Intent:* '''This adds a transition that associates: (current_state) --> (action, next_state) That is, any inp...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.441
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.033028
  * `Imports (Out-Degree: 0):` string, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/tests/test_which.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.61)
- **Top Global Matches:** file_cluster_15: 7.61, file_cluster_2: 8.075, file_cluster_11: 8.477
- **Magnitude:** 155.46 | **LOC:** 297 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.0%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_which_should_match_other_group_user` **(I/O & Config Routines)** (Impact: 21.1)
  * `test_os_defpath_which` **(Defensive Guards)** (Impact: 9.4)
  * `test_which_follows_symlink` **(Defensive Guards)** (Impact: 7.4)
  * `test_path_search_which` **(Defensive Guards)** (Impact: 6.0)
  * `test_which_should_not_match_folders` **(Defensive Guards)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 17 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 56`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .PexpectTestCase, errno, os, pexpect, pytest, shutil, subprocess, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/pexpect/_async_pre_await.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.975)
- **Top Global Matches:** file_cluster_12: 5.975, file_cluster_15: 8.445, file_cluster_7: 8.489
- **Magnitude:** 135.14 | **LOC:** 112 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 16.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.6%), Guard Balance (formerly Safety Score) (67.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expect_async` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* # First process data that was previously read - if it maches, we don't need # async stuff. idx = exp...
  * `connection_lost` **(Defensive Guards)** (Impact: 7.2)
  * `repl_run_command_async` **(Compute Cores)** (Impact: 6.8)
  * `data_received` **(Defensive Guards)** (Impact: 6.1)
  * `found` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 17`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.022
  * `Betweenness (structural):` 0.000849 | `Closeness (structural):` 0.171546
  * `Imports (Out-Degree: 3):` asyncio, errno, pexpect, signal
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/tests/test_run.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.757)
- **Top Global Matches:** file_cluster_15: 5.757, file_cluster_10: 7.634, file_cluster_16: 7.671
- **Magnitude:** 129.98 | **LOC:** 192 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.5%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_method_events_callback` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `test_run_unicode` **(Defensive Guards)** (Impact: 8.0)
  * `function_events_callback` **(Defensive Guards)** (Impact: 7.8)
  * `callback` **(Compute Cores)** (Impact: 4.5)
  * `timeout_callback` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .PexpectTestCase, os, pexpect, subprocess, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/examples/monitor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.209)
- **Top Global Matches:** file_cluster_3: 8.209, file_cluster_8: 21.052, file_cluster_6: 33.691
- **Magnitude:** 126.48 | **LOC:** 230 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (81.9%), Complexity Load (formerly Cognitive Load) (63.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (4.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 32.8)
  * `exit_with_usage` **(Interface Declarations)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 34`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, getopt, getpass, os, pexpect, re, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/tests/test_screen.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.284)
- **Top Global Matches:** file_cluster_15: 6.284, file_cluster_11: 7.989, file_cluster_2: 8.089
- **Magnitude:** 125.3 | **LOC:** 288 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.7%), Complexity Load (formerly Cognitive Load) (11.9%), Connectivity (formerly Api Exposure) (10.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_screen_with_put` **(Type Conversions)** (Impact: 11.0)
  * `test_unicode_ascii` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* # With the default encoding set to ASCII, we should still be # able to feed in unicode strings and g...
  * `test_no_bytes` **(Defensive Guards)** (Impact: 4.9)
  * `test_decoding_errors` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* # With strict error handling, it should reject bytes it can't decode with self.assertRaises(UnicodeD...
  * `test_unicode_cp437` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* # Verify decoding from and re-encoding to CP437. s = self.make_screen_with_box_cp437('cp437','strict...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 35`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 4`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .PexpectTestCase, pexpect, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/pexpect/run.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.879)
- **Top Global Matches:** file_cluster_3: 7.879, file_cluster_8: 20.876, file_cluster_6: 33.565
- **Magnitude:** 121.06 | **LOC:** 158 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 19.185; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.1%), Complexity Load (formerly Cognitive Load) (51.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 67.2)
  * `runu` **(Parameter Forwarders)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.185
  * `Betweenness (structural):` 0.000977 | `Closeness (structural):` 0.247374
  * `Imports (Out-Degree: 3):` .exceptions, .pty_spawn, sys, types
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pexpect-4.9.0/tests/test_unicode.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.64)
- **Top Global Matches:** file_cluster_15: 6.64, file_cluster_16: 7.461, file_cluster_11: 8.381
- **Magnitude:** 106.44 | **LOC:** 191 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 4.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.2%), Complexity Load (formerly Cognitive Load) (29.4%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_log_unicode` **(Compute Cores)** (Impact: 7.4)
  * `test_expect_setecho_toggle` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* '''This tests that echo may be toggled off. '''
  * `test_expect_setecho_toggle_exact` **(Defensive Guards)** (Impact: 4.8)
  * `open` **(Parameter Forwarders)** (Impact: 4.2)
  * `_expect_echo_toggle_off` **(Stateful Encapsulated Methods)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 13`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 3`, Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .PexpectTestCase, __future__, codecs, io, os, pexpect, platform, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pexpect-4.9.0/pexpect/replwrap.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.549)
- **Top Global Matches:** file_cluster_12: 6.549, file_cluster_16: 7.537, file_cluster_15: 7.74
- **Magnitude:** 99.94 | **LOC:** 137 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 6.123; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.5%), Guard Balance (formerly Safety Score) (72.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 38.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `run_command` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* """Send a command to the REPL, wait for and return output. :param str command: The command to send. ...
  * `_repl_sh` **(Stateful Encapsulated Methods)** (Impact: 2.6)
  * `set_prompt` **(Parameter Forwarders)** (Impact: 2.1)
  * `_expect_prompt` **(Encapsulated Accessors)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.000382 | `Closeness (structural):` 0.018349
  * `Imports (Out-Degree: 3):` ._async, os.path, pexpect, signal, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pexpect-4.9.0/tests/fakessh/ssh` (PYTHON) | Magnitude: 79.44 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Variable Declarations (core_var_decl: 23), Branches & Conditionals (branch: 21), State Mutation (state_mutation: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pexpect-4.9.0/examples/passmass.py` (PYTHON) | Magnitude: 71.76 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), State Mutation (state_mutation: 18), Variable Declarations (core_var_decl: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pexpect-4.9.0/pexpect/spawnbase.py` (PYTHON) | Magnitude: 441.56 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), State Mutation (state_mutation: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 84), Branches & Conditionals (branch: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pexpect-4.9.0/tests/pexpectTest.py` (PYTHON) | Magnitude: 27.82 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), State Mutation (state_mutation: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pexpect-4.9.0/pexpect/spawnbase.py` -> **Severity: 1.862** (Bridge: 0.0186 * Flux: 100.0%)
- `pexpect-4.9.0/pexpect/__init__.py` -> **Severity: 1.214** (Bridge: 0.0126 * Flux: 96.0834%)
- `pexpect-4.9.0/pexpect/pty_spawn.py` -> **Severity: 0.921** (Bridge: 0.0092 * Flux: 100.0%)
- `pexpect-4.9.0/pexpect/run.py` -> **Severity: 0.098** (Bridge: 0.001 * Flux: 100.0%)
- `pexpect-4.9.0/pexpect/_async_pre_await.py` -> **Severity: 0.085** (Bridge: 0.0008 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pexpect-4.9.0/pexpect/pty_spawn.py` -> **Severity: 33.305** (Embedded: 0.4492 * Error Risk: 74.1472%)
- `pexpect-4.9.0/pexpect/spawnbase.py` -> **Severity: 31.976** (Embedded: 0.3969 * Error Risk: 80.5534%)
- `pexpect-4.9.0/pexpect/expect.py` -> **Severity: 26.846** (Embedded: 0.2893 * Error Risk: 92.7963%)
- `pexpect-4.9.0/pexpect/utils.py` -> **Severity: 24.191** (Embedded: 0.2891 * Error Risk: 83.6858%)
- `pexpect-4.9.0/pexpect/__init__.py` -> **Severity: 22.026** (Embedded: 0.4016 * Error Risk: 54.8419%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pexpect-4.9.0/pexpect/exceptions.py` -> **Severity: 5988.36** (Blast Radius: 99.806 * Doc Risk: 60.0%)
- `pexpect-4.9.0/pexpect/spawnbase.py` -> **Severity: 4174.898** (Blast Radius: 77.075 * Doc Risk: 54.1667%)
- `pexpect-4.9.0/tests/PexpectTestCase.py` -> **Severity: 3250.6** (Blast Radius: 32.506 * Doc Risk: 100.0%)
- `pexpect-4.9.0/pexpect/expect.py` -> **Severity: 2639.507** (Blast Radius: 46.699 * Doc Risk: 56.5217%)
- `pexpect-4.9.0/pexpect/pty_spawn.py` -> **Severity: 2294.259** (Blast Radius: 99.418 * Doc Risk: 23.0769%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 306 literal sites + 14 sites through wrappers = 320
- **`panics_and_aborts`:** 110 literal sites + 15 sites through wrappers = 125

- `_wrap_ptyprocess_err` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/pexpect/pty_spawn.py`
- `exit_with_usage` (function, debug_prints, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/examples/astat.py`
- `exit_with_usage` (function, debug_prints, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/examples/monitor.py`
- `exit_with_usage` (function, debug_prints, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/examples/script.py`
- `exit_with_usage` (function, debug_prints, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/examples/topip.py`
- `exit_with_usage` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/examples/astat.py`
- `exit_with_usage` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/examples/monitor.py`
- `exit_with_usage` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/examples/script.py`
- `exit_with_usage` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `pexpect-4.9.0/examples/topip.py`
- `pprint` (function, debug_prints, primitive): 2 call sites in 1 files -- `pexpect-4.9.0/examples/terminal_emulation.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2601 call pairs -- scoped 45.3%, unique 0.0%, ambiguous 8.5%, external 46.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2579 | 45.7% | 0.0% | 8.6% | 45.8% |
| c | 14 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 7 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 77 source files by call graph, 0 headers by include count, 33 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pexpect-4.9.0/pexpect/spawnbase.py` | 60 | 200 | 236 |
| `pexpect-4.9.0/pexpect/pty_spawn.py` | 13 (+37 possible) | 25 | 25 |
| `pexpect-4.9.0/pexpect/screen.py` | 11 | 49 | 79 |
| `pexpect-4.9.0/pexpect/expect.py` | 7 | 9 | 35 |
| `pexpect-4.9.0/pexpect/exceptions.py` | 5 | 8 | 12 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| ptyprocess | 2 | 3 | 0 |
| Queue | 1 | 1 | 0 |
| __builtin__ | 1 | 1 | 0 |
| aiounittest | 1 | 1 | 0 |
| commands | 1 | 1 | 0 |
| coverage | 1 | 1 | 0 |
| pyte | 1 | 1 | 0 |
| pytest | 1 | 1 | 0 |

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
