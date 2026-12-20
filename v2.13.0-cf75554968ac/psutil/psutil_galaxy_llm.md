# ARCHITECTURAL_BRIEF: psutil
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
- **Scope:** 193 analyzed artifact(s), 36033 LOC.
- **Load-bearing artifact:** `psutil-7.2.2/psutil/arch/all/init.h` -- 87 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `psutil-7.2.2/tests/test_process.py` -- pulls in 52 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `psutil-7.2.2/psutil/_pslinux.py` at magnitude 1890.76 (structural weight, not risk).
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
| Total Artifacts | 209 |
| Analyzed Artifacts (Scanned) | 193 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 16 |
| Total LOC | 36033 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5628 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4132 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8271 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 103 | 16237 | 53.4% |
| PYTHON | 71 | 19011 | 36.8% |
| PLAINTEXT | 7 | 0 | 3.6% |
| MARKDOWN | 6 | 0 | 3.1% |
| MAKEFILE | 2 | 452 | 1.0% |
| YAML | 1 | 52 | 0.5% |
| HTML | 1 | 11 | 0.5% |
| BATCH | 1 | 212 | 0.5% |
| SHELL | 1 | 58 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 193 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Compute Cores Files 19%, Many-Argument Workhorses Files 17%, Large Core Modules (2) 15%, Declarative / Non-Code 9%, Large Core Modules (3) 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 180 | 93.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 13 | 6.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 16*

**Composition by Extension & Reason:**
- `no_extension`: 4x Unsupported Format (.undeterminable), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 5x Excluded (Unsupported Extension: '.rst')
- `.jsonc`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 378 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.8 | 43.8 | 43.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.2 | 53.2 | 61.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 23.7 | 13.6 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.0 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.1 | 5.3 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 60.7 | 1.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 70.3 | 100.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 17.4 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 82.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 860 | 108 | 12 | `psutil-7.2.2/psutil/_pslinux.py` |
| cleanup | 844 | 85 | 10 | `psutil-7.2.2/tests/test_linux.py` |
| guards | 3041 | 107 | 30 | `psutil-7.2.2/tests/test_linux.py` |
| danger | 775 | 81 | 10 | `psutil-7.2.2/psutil/__init__.py` |
| concurrency | 91 | 23 | 1 | `psutil-7.2.2/tests/__init__.py` |
| connectivity | 2307 | 176 | 43 | `psutil-7.2.2/tests/test_linux.py` |
| io | 317 | 47 | 4 | `psutil-7.2.2/tests/test_linux.py` |
| crypto | 2 | 2 | 0 | `psutil-7.2.2/scripts/internal/install_pip.py` |
| ipc | 120 | 31 | 2 | `psutil-7.2.2/tests/__init__.py` |
| time | 73 | 20 | 1 | `psutil-7.2.2/tests/test_system.py` |
| serialization | 17 | 6 | 0 | `psutil-7.2.2/tests/test_misc.py` |
| regex | 70 | 13 | 0 | `psutil-7.2.2/psutil/_pslinux.py` |
| events | 2 | 2 | 0 | `psutil-7.2.2/docs/_templates/layout.html` |
| tests | 1507 | 21 | 5 | `psutil-7.2.2/tests/test_linux.py` |
| docs | 558 | 71 | 4 | `psutil-7.2.2/psutil/__init__.py` |
| debt | 339 | 80 | 5 | `psutil-7.2.2/docs/Makefile` |
| mutation | 11997 | 160 | 168 | `psutil-7.2.2/psutil/_pslinux.py` |
| dead_code | 917 | 112 | 8 | `psutil-7.2.2/tests/test_linux.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 10 | 3 | 0 | `psutil-7.2.2/psutil/arch/freebsd/proc_socks.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `psutil-7.2.2/tests/test_linux.py` (Hits: 61)
- `psutil-7.2.2/psutil/_pslinux.py` (Hits: 43)
- `psutil-7.2.2/tests/__init__.py` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **init.h** (`psutil-7.2.2/psutil/arch/all/init.h`) — 87 inbound connections
2. **errors.c** (`psutil-7.2.2/psutil/arch/all/errors.c`) — 64 inbound connections
3. **__init__.py** (`psutil-7.2.2/psutil/__init__.py`) — 56 inbound connections
4. **_common.py** (`psutil-7.2.2/psutil/_common.py`) — 32 inbound connections
5. **str.c** (`psutil-7.2.2/psutil/arch/all/str.c`) — 26 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_process.py** (`psutil-7.2.2/tests/test_process.py`) — 52 outbound dependencies
2. **test_linux.py** (`psutil-7.2.2/tests/test_linux.py`) — 37 outbound dependencies
3. **test_testutils.py** (`psutil-7.2.2/tests/test_testutils.py`) — 34 outbound dependencies
4. **test_system.py** (`psutil-7.2.2/tests/test_system.py`) — 33 outbound dependencies
5. **test_windows.py** (`psutil-7.2.2/tests/test_windows.py`) — 32 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `psutil_net_connections` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/psutil/arch/windows/socks.c`) -> Impact: **139.4** | LOC: 363
  * *Intent:* /* * Return a list of network connections opened by a process */
- `psutil_net_connections` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/psutil/arch/sunos/net.c`) -> Impact: **129.6** | LOC: 306
  * *Intent:* /* * Return TCP and UDP connections opened by process. * UNIX sockets are excluded. * * Thanks to: * https://github.com/DavidGriffith/finx/blob/master...
- `psutil_get_process_data` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/psutil/arch/windows/proc_info.c`) -> Impact: **121.9** | LOC: 336
  * *Intent:* /* * Get data from the process with the given pid. The data is returned * in the pdata output member as a nul terminated string which must be * freed ...
- `run` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/scripts/procinfo.py`) -> Impact: **108.1** | LOC: 187
- `psutil_gather_inet` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/psutil/arch/freebsd/sys_socks.c`) -> Impact: **101.2** | LOC: 171
  * *Intent:* // Reference: // https://github.com/freebsd/freebsd/blob/master/usr.bin/sockstat/sockstat.c
- `psutil_net_if_flags` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/psutil/arch/posix/net.c`) -> Impact: **95.8** | LOC: 183
  * *Intent:* /* * Get all of the NIC flags and return them. */
- `psutil_proc_net_connections` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/psutil/arch/osx/proc.c`) -> Impact: **84.2** | LOC: 229
  * *Intent:* /* * Return process TCP and UDP connections as a list of tuples. * Raises NSP in case of zombie process. * See lsof source code: * https://github.com/...
- `psutil_search_tcplist` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/psutil/arch/freebsd/proc_socks.c`) -> Impact: **81.1** | LOC: 305
- `psutil_get_nic_speed` **(Compute Cores)** (@ `psutil-7.2.2/psutil/arch/posix/net.c`) -> Impact: **80.4** | LOC: 137
- `process_file` **(Many-Argument Workhorses)** (@ `psutil-7.2.2/psutil/arch/aix/net_connections.c`) -> Impact: **79.8** | LOC: 165

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `psutil-7.2.2/tests` | 21 | 8956.64 | 25.22% | 0.0% |
| `psutil-7.2.2/psutil` | 16 | 7995.78 | 35.47% | 14.46% |
| `psutil-7.2.2/psutil/arch/windows` | 19 | 3484.68 | 55.04% | 39.73% |
| `psutil-7.2.2/psutil/arch/osx` | 12 | 1581.06 | 52.92% | 32.66% |
| `psutil-7.2.2/psutil/arch/freebsd` | 9 | 1453.7 | 58.78% | 36.57% |
| `psutil-7.2.2/psutil/arch/sunos` | 8 | 1306.48 | 57.37% | 41.77% |
| `psutil-7.2.2/scripts/internal` | 20 | 1274.19 | 45.97% | 2.98% |
| `psutil-7.2.2/scripts` | 22 | 1137.08 | 36.35% | 0.0% |
| `psutil-7.2.2/psutil/arch/posix` | 7 | 806.7 | 39.63% | 37.44% |
| `psutil-7.2.2/psutil/arch/netbsd` | 7 | 648.18 | 66.71% | 48.91% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `psutil-7.2.2/Makefile` -> **99.9971%** Exposure
- `psutil-7.2.2/psutil/arch/openbsd/cpu.c` -> **99.9968%** Exposure
- `psutil-7.2.2/psutil/arch/netbsd/cpu.c` -> **99.9901%** Exposure
- `psutil-7.2.2/psutil/arch/windows/mem.c` -> **99.9624%** Exposure
- `psutil-7.2.2/psutil/arch/all/errors.c` -> **99.4995%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `psutil-7.2.2/psutil/__init__.py` -> **100.0%** Exposure
- `psutil-7.2.2/psutil/_common.py` -> **100.0%** Exposure
- `psutil-7.2.2/psutil/_ntuples.py` -> **100.0%** Exposure
- `psutil-7.2.2/psutil/_psaix.py` -> **100.0%** Exposure
- `psutil-7.2.2/psutil/_psbsd.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `psutil-7.2.2/tests/test_linux.py` -> **100** Orphaned Functions | **0** Duplicates
- `psutil-7.2.2/tests/test_process.py` -> **92** Orphaned Functions | **0** Duplicates
- `psutil-7.2.2/tests/test_memleaks.py` -> **70** Orphaned Functions | **0** Duplicates
- `psutil-7.2.2/tests/test_windows.py` -> **52** Orphaned Functions | **6** Duplicates
- `psutil-7.2.2/tests/test_system.py` -> **49** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `954` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `psutil-7.2.2/psutil/_pslinux.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.465)
- **Top Global Matches:** file_cluster_12: 7.465, file_cluster_4: 9.296, file_cluster_5: 10.363
- **Magnitude:** 1890.76 | **LOC:** 2270 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 7.485; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.7%), Connectivity (formerly Api Exposure) (54.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 56.9697% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_inet` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* """Parse /proc/net/tcp* and /proc/net/udp* files."""
  * `disk_io_counters` **(Compute Cores)** (Impact: 27.8)
    * *Intent:* """Return disk I/O statistics for every disk installed on the system as a dict of raw tuples. """
  * `sensors_battery` **(I/O & Config Routines)** (Impact: 25.4)
    * *Intent:* """Return battery information. Implementation note: it appears /sys/class/power_supply/BAT0/ directo...
  * `disk_partitions` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* """Return mounted disk partitions as a list of namedtuples."""
  * `process_unix` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* """Parse /proc/net/unix files."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 335 instances
* *State Mutation (weighted view):* 1164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 385`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 494`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* File & Network I/O `io: 43`, Public / Exported Surface `api: 79`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 120`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.485
  * `Betweenness (structural):` 0.000225 | `Closeness (structural):` 0.151235
  * `Imports (Out-Degree: 4):` ._common, ._ntuples, ._psposix, ._psutil_linux, base64, collections, enum, errno...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/psutil/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.55)
- **Top Global Matches:** file_cluster_12: 6.55, file_cluster_7: 8.796, file_cluster_5: 9.256
- **Magnitude:** 1644.72 | **LOC:** 2485 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **22**; blast radius 48.102; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.6%), Connectivity (formerly Api Exposure) (66.9%), Concurrency Surface (formerly Concurrency) (60.3%)
- **Documentation Coverage:** 22.1675% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wait_procs` **(Many-Argument Workhorses)** (Impact: 42.5)
    * *Intent:* """Convenience function which waits for a list of processes to terminate. Return a (gone, alive) tup...
  * `cpu_percent` **(Many-Argument Workhorses)** (Impact: 27.9)
    * *Intent:* """Return a float representing the current system-wide CPU utilization as a percentage. When *interv...
  * `cpu_times_percent` **(Compute Cores)** (Impact: 27.1)
    * *Intent:* """Same as cpu_percent() but provides utilization percentages for each specific CPU time as is retur...
  * `children` **(Many-Argument Workhorses)** (Impact: 22.7)
    * *Intent:* """Return the children of this process as a list of Process instances, pre-emptively checking whethe...
  * `as_dict` **(Many-Argument Workhorses)** (Impact: 22.3)
    * *Intent:* """Utility method returning process information as a hashable dictionary. If *attrs* is specified it...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 255 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 825
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 241`, Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 315`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 93`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 86`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 83`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.102
  * `Betweenness (structural):` 0.011085 | `Closeness (structural):` 0.291667
  * `Imports (Out-Degree: 8):` ._common, ._ntuples, ._psaix, ._psbsd, ._pslinux, ._psosx, ._pssunos, ._psutil_windows...
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/tests/test_linux.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.252)
- **Top Global Matches:** file_cluster_12: 8.252, file_cluster_15: 8.974, file_cluster_13: 9.577
- **Magnitude:** 1441.58 | **LOC:** 2290 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **37**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.8%), Complexity Load (formerly Cognitive Load) (33.9%), Connectivity (formerly Api Exposure) (13.5%)
- **Documentation Coverage:** 86.0369% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open_mock` **(Compute Cores)** (Impact: 31.5)
  * `test_emulate_multi_cpu` **(Defensive Guards)** (Impact: 29.3)
  * `open_mock` **(Compute Cores)** (Impact: 18.9)
  * `test_emulate_data` **(Defensive Guards)** (Impact: 17.1)
  * `test_comparisons` **(Defensive Guards)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 113 instances
* *State Mutation (weighted view):* 510
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 898`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 154`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 284`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 100`
* *Architecture:* File & Network I/O `io: 61`, Public / Exported Surface `api: 181`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 337`, Documentation Blocks `doc: 7`, Test Assertions `test: 269`, Resource Cleanup (close/free/dispose) `cleanup: 165`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .AARCH64, .GITHUB_ACTIONS, .GLOBAL_TIMEOUT, .HAS_BATTERY, .HAS_CPU_FREQ, .HAS_GETLOADAVG, .HAS_RLIMIT, .PsutilTestCase...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/tests/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.104)
- **Top Global Matches:** file_cluster_12: 6.104, file_cluster_15: 8.872, file_cluster_16: 9.473
- **Magnitude:** 1347.3 | **LOC:** 1737 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **31**; blast radius 20.309; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.1%), Connectivity (formerly Api Exposure) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (25.1%)
- **Documentation Coverage:** 50.2213% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `terminate` **(Defensive Guards)** (Impact: 44.1)
    * *Intent:* """Terminate a process and wait() for it. Process can be a PID or an instance of psutil.Process(), s...
  * `check_connection_ntuple` **(Defensive Guards)** (Impact: 24.9)
    * *Intent:* """Check validity of a connection namedtuple."""
  * `assert_proc_zombie` **(Defensive Guards)** (Impact: 18.3)
  * `copyload_shared_lib` **(Compute Cores)** (Impact: 17.7)
    * *Intent:* """Ctx manager which picks up a random shared DLL lib used by this process, copies it in another loc...
  * `wrapper` **(Defensive Guards)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 185 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 637
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 267`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 92`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 163`, Documentation Blocks `doc: 45`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.309
  * `Betweenness (structural):` 0.000604 | `Closeness (structural):` 0.098958
  * `Imports (Out-Degree: 3):` atexit, contextlib, ctypes, enum, errno, functools, importlib, ipaddress...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/tests/test_process.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.374)
- **Top Global Matches:** file_cluster_12: 7.374, file_cluster_15: 8.672, file_cluster_13: 9.039
- **Magnitude:** 1171.16 | **LOC:** 1843 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **52**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.9%), Complexity Load (formerly Cognitive Load) (31.5%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 88.924% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_memory_maps` **(Defensive Guards)** (Impact: 25.0)
  * `test_nice` **(Defensive Guards)** (Impact: 20.2)
  * `test_open_files` **(Defensive Guards)** (Impact: 17.4)
    * *Intent:* # TODO: #595
  * `test_pid_0` **(Defensive Guards)** (Impact: 16.4)
    * *Intent:* # Process(0) is supposed to work on all platforms except Linux if 0 not in psutil.pids(): with pytes...
  * `test_cmdline` **(Defensive Guards)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 136 instances
* *State Mutation (weighted view):* 528
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 644`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 256`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 14`, Unreferenced Definitions `unreferenced_by_name: 92`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 103`, Imports & Includes `import: 63`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 317`, Documentation Blocks `doc: 3`, Test Assertions `test: 244`, Resource Cleanup (close/free/dispose) `cleanup: 114`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .CI_TESTING, .GITHUB_ACTIONS, .GLOBAL_TIMEOUT, .HAS_CPU_AFFINITY, .HAS_ENVIRON, .HAS_IONICE, .HAS_MEMORY_MAPS, .HAS_PROC_CPU_NUM...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/_pswindows.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.999)
- **Top Global Matches:** file_cluster_12: 6.999, file_cluster_15: 7.373, file_cluster_11: 7.993
- **Magnitude:** 764.44 | **LOC:** 1097 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **11**; blast radius 6.94; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.9%), Connectivity (formerly Api Exposure) (65.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wait` **(Defensive Guards)** (Impact: 15.9)
  * `cpu_affinity_set` **(Defensive Guards)** (Impact: 11.6)
  * `convert_dos_path` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* # ===================================================================== # --- utils # ==============...
  * `exe` **(Defensive Guards)** (Impact: 7.9)
  * `cmdline` **(Defensive Guards)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 105 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 387
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 177`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 79`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 39`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.94
  * `Betweenness (structural):` 0.000157 | `Closeness (structural):` 0.155556
  * `Imports (Out-Degree: 4):` ._common, ._ntuples, ._psutil_windows, contextlib, enum, functools, os, signal...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/tests/test_system.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.862)
- **Top Global Matches:** file_cluster_12: 7.862, file_cluster_4: 9.212, file_cluster_15: 9.217
- **Magnitude:** 693.12 | **LOC:** 985 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.0%), Guard Balance (formerly Safety Score) (31.9%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 88.924% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_net_if_addrs` **(Defensive Guards)** (Impact: 32.0)
  * `test_disk_partitions` **(Defensive Guards)** (Impact: 26.9)
  * `test_os_constants` **(Defensive Guards)** (Impact: 16.5)
  * `test_wait_procs` **(Defensive Guards)** (Impact: 14.2)
  * `test_disk_io_counters` **(Defensive Guards)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 416`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 111`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 65`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 258`, Documentation Blocks `doc: 1`, Test Assertions `test: 101`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .AARCH64, .ASCII_FS, .CI_TESTING, .GITHUB_ACTIONS, .GLOBAL_TIMEOUT, .HAS_BATTERY, .HAS_CPU_FREQ, .HAS_GETLOADAVG...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/arch/osx/proc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.636)
- **Top Global Matches:** file_cluster_3: 10.636, file_cluster_8: 13.327, file_cluster_6: 26.126
- **Magnitude:** 662.6 | **LOC:** 1050 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psutil_proc_net_connections` **(Many-Argument Workhorses)** (Impact: 84.2)
    * *Intent:* /* * Return process TCP and UDP connections as a list of tuples. * Raises NSP in case of zombie proc...
  * `psutil_proc_environ` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* // Return process environment as a python string. // On Big Sur this function returns an empty strin...
  * `psutil_proc_memory_uss` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* /* * Returns the USS (unique set size) of the process. Reference: * https://dxr.mozilla.org/mozilla-...
  * `psutil_proc_threads` **(Many-Argument Workhorses)** (Impact: 33.4)
    * *Intent:* /* * Return process threads */
  * `psutil_proc_open_files` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* /* * Return process open files as a Python tuple. * See lsof source code: * https://github.com/apple...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 93 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 291
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 105`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` init.h, Python.h, inet.h, errno.h, libproc.h, loader.h, mach.h, mach_vm.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/_psbsd.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.0)
- **Top Global Matches:** file_cluster_12: 6.0, file_cluster_7: 8.837, file_cluster_5: 9.234
- **Magnitude:** 645.42 | **LOC:** 905 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 5.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%), Connectivity (formerly Api Exposure) (62.4%)
- **Documentation Coverage:** 60.5263% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `net_connections` **(Compute Cores)** (Impact: 15.0)
  * `cmdline` **(Defensive Guards)** (Impact: 14.0)
  * `exe` **(Compute Cores)** (Impact: 13.9)
  * `cpu_affinity_set` **(Defensive Guards)** (Impact: 11.6)
    * *Intent:* # Pre-emptively check if CPUs are valid because the C # function has a weird behavior in case of inv...
  * `wrapper` **(Defensive Guards)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 337
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 141`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 57`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.923
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.147147
  * `Imports (Out-Degree: 4):` ._common, ._ntuples, ._psposix, ._psutil_bsd, collections, contextlib, errno, functools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/psutil/arch/windows/proc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.145)
- **Top Global Matches:** file_cluster_4: 7.145, file_cluster_6: 7.444, file_cluster_9: 13.499
- **Magnitude:** 643.16 | **LOC:** 1230 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%), Complexity Load (formerly Cognitive Load) (57.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psutil_proc_exe` **(Many-Argument Workhorses)** (Impact: 38.2)
    * *Intent:* /* * Return process executable path. Works for all processes regardless of * privilege. NtQuerySyste...
  * `psutil_proc_threads` **(Many-Argument Workhorses)** (Impact: 34.7)
  * `psutil_proc_username` **(Many-Argument Workhorses)** (Impact: 34.2)
    * *Intent:* /* * Return process username as a "DOMAIN//USERNAME" string. */
  * `psutil_GetProcWsetInformation` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `psutil_proc_memory_maps` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* /* * Return a list of process's memory mappings. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 73 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 25`
* *Risk/State:* State Mutation `state_mutation: 80`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` init.h, Psapi.h, Python.h, signal.h, tlhelp32.h, windows.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/_common.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.768)
- **Top Global Matches:** file_cluster_12: 5.768, file_cluster_7: 7.816, file_cluster_5: 8.776
- **Magnitude:** 600.14 | **LOC:** 862 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **13**; blast radius 195.009; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.2%), Guard Balance (formerly Safety Score) (73.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 38.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `conn_to_ntuple` **(Many-Argument Workhorses)** (Impact: 27.9)
    * *Intent:* """Convert a raw connection tuple to a proper ntuple."""
  * `print_color` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `run` **(Many-Argument Workhorses)** (Impact: 11.9)
    * *Intent:* """Cache dict and sum numbers which overflow and wrap. Return an updated copy of `input_dict`. """
  * `_infodict` **(Stateful Encapsulated Methods)** (Impact: 9.0)
  * `__str__` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* # invoked on `raise Error` info = self._infodict(("pid", "ppid", "name")) if info: details = "({})"....
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 70 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 310
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 170`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 35`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 195.009
  * `Betweenness (structural):` 0.000318 | `Closeness (structural):` 0.215336
  * `Imports (Out-Degree: 1):` ._ntuples, collections, ctypes, enum, functools, inspect, ipaddress, os...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/tests/test_windows.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.504)
- **Top Global Matches:** file_cluster_15: 7.504, file_cluster_13: 8.109, file_cluster_12: 8.549
- **Magnitude:** 586.5 | **LOC:** 948 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.5%), Complexity Load (formerly Cognitive Load) (38.3%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 86.5527% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_disks` **(Defensive Guards)** (Impact: 14.2)
  * `wmic` **(Compute Cores)** (Impact: 12.8)
    * *Intent:* """Currently not used, but available just in case. Usage: >>> wmic("Win32_OperatingSystem", "FreePhy...
  * `test_win_service_iter` **(Defensive Guards)** (Impact: 9.5)
  * `test_disk_partitions` **(Defensive Guards)** (Impact: 9.1)
  * `setUp` **(Compute Cores)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *Api Near Db Sink:* 2 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 166`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 52`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 84`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 134`, Documentation Blocks `doc: 6`, Test Assertions `test: 108`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .GITHUB_ACTIONS, .HAS_BATTERY, .IS_64BIT, .PYPY, .PsutilTestCase, .TOLERANCE_DISK_USAGE, .TOLERANCE_SYS_MEM, .pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/_pssunos.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.255)
- **Top Global Matches:** file_cluster_12: 6.255, file_cluster_15: 8.412, file_cluster_16: 8.632
- **Magnitude:** 556.36 | **LOC:** 705 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 5.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%), Connectivity (formerly Api Exposure) (55.4%)
- **Documentation Coverage:** 65.5914% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_unix_sockets` **(Stateful Encapsulated Methods)** (Impact: 19.0)
    * *Intent:* """Get UNIX sockets used by process by parsing 'pfiles' output."""
  * `net_connections` **(Compute Cores)** (Impact: 17.0)
    * *Intent:* """Return socket connections. If pid == -1 return system-wide connections (as opposed to connections...
  * `memory_maps` **(Defensive Guards)** (Impact: 15.0)
  * `threads` **(Defensive Guards)** (Impact: 11.5)
  * `open_files` **(Defensive Guards)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 307
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 135`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 45`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.923
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.147147
  * `Imports (Out-Degree: 4):` ._common, ._ntuples, ._psposix, ._psutil_sunos, collections, errno, functools, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/psutil/_psutil_aix.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.992)
- **Top Global Matches:** file_cluster_4: 6.992, file_cluster_16: 8.696, file_cluster_9: 9.296
- **Magnitude:** 536.32 | **LOC:** 1074 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.3%), Guard Balance (formerly Safety Score) (65.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyInit__psutil_aix` **(Compute Cores)** (Impact: 26.9)
  * `psutil_proc_environ` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* /* * Return process environment variables as a Python dict */
  * `psutil_proc_threads` **(Many-Argument Workhorses)** (Impact: 22.2)
    * *Intent:* /* * Retrieves all threads used by process returning a list of tuples * including thread id, user ti...
  * `psutil_net_io_counters` **(Many-Argument Workhorses)** (Impact: 20.8)
    * *Intent:* /* * Return a list of tuples for network I/O statistics. */
  * `psutil_per_cpu_times` **(Many-Argument Workhorses)** (Impact: 20.6)
    * *Intent:* /* * Return a Python list of tuple representing per-cpu times */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 78 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 78`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` Python.h, common.h, ifaddrs.h, net_connections.h, init.h, inet.h, fcntl.h, libperfstat.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/arch/windows/proc_info.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.27)
- **Top Global Matches:** file_cluster_6: 5.27, file_cluster_4: 11.82, file_cluster_8: 13.141
- **Magnitude:** 512.54 | **LOC:** 863 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.575; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psutil_get_process_data` **(Many-Argument Workhorses)** (Impact: 121.9)
    * *Intent:* /* * Get data from the process with the given pid. The data is returned * in the pdata output member...
  * `psutil_proc_cmdline` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* /* * Return a Python list representing the arguments for the process * with given pid or NULL on err...
  * `psutil_cmdline_query_proc` **(Many-Argument Workhorses)** (Impact: 30.2)
    * *Intent:* /* * Get process cmdline by using NtQueryInformationProcess. This is a * method alternative to PEB w...
  * `psutil_get_proc_info` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* /* * Given a process PID and a PSYSTEM_PROCESS_INFORMATION structure * fills the structure with vari...
  * `psutil_proc_info` **(Many-Argument Workhorses)** (Impact: 15.7)
    * *Intent:* /* * Get various process information by using NtQuerySystemInformation. * We use this as a fallback ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 70 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 211
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.575
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.005208
  * `Imports (Out-Degree: 5):` init.h, Python.h, windows.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/psutil/arch/sunos/net.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.32)
- **Top Global Matches:** file_cluster_1: 5.32, file_cluster_3: 48.16, file_cluster_8: 69.995
- **Magnitude:** 494.84 | **LOC:** 567 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psutil_net_connections` **(Many-Argument Workhorses)** (Impact: 129.6)
    * *Intent:* /* * Return TCP and UDP connections opened by process. * UNIX sockets are excluded. * * Thanks to: *...
  * `psutil_net_if_stats` **(Many-Argument Workhorses)** (Impact: 50.2)
    * *Intent:* // Return stats about a particular network interface. Refs: // * https://github.com/dpaleino/wicd/bl...
  * `psutil_net_io_counters` **(Many-Argument Workhorses)** (Impact: 43.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 259
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 93`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 3`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` init.h, Python.h, inet.h, fcntl.h, mib2.h, kstat.h, if.h, in.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/tests/test_process_all.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.327)
- **Top Global Matches:** file_cluster_12: 6.327, file_cluster_15: 8.131, file_cluster_16: 9.387
- **Magnitude:** 473.38 | **LOC:** 542 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.0%), Concurrency Surface (formerly Concurrency) (59.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.8%)
- **Documentation Coverage:** 88.924% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_it` **(Defensive Guards)** (Impact: 23.8)
  * `memory_maps` **(Defensive Guards)** (Impact: 23.2)
  * `exe` **(Defensive Guards)** (Impact: 20.9)
  * `open_files` **(Defensive Guards)** (Impact: 15.2)
  * `check` **(Defensive Guards)** (Impact: 14.1)
    * *Intent:* # In case of failure retry up to 3 times in order to avoid # race conditions, especially when runnin...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 201`, Documentation Blocks `doc: 3`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .CI_TESTING, .PYTEST_PARALLEL, .PsutilTestCase, .VALID_PROC_STATUSES, .check_connection_ntuple, .create_sockets, .is_namedtuple, .is_win_secure_system_proc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/arch/freebsd/proc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.944)
- **Top Global Matches:** file_cluster_4: 6.944, file_cluster_9: 10.366, file_cluster_6: 10.774
- **Magnitude:** 467.76 | **LOC:** 594 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psutil_proc_memory_maps` **(Many-Argument Workhorses)** (Impact: 51.7)
  * `psutil_proc_exe` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* /* * Return process pathname executable. * Thanks to Robert N. M. Watson: * http://fxr.googlebit.com...
  * `psutil_proc_setrlimit` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* /* * An emulation of Linux prlimit() (set). */
  * `psutil_proc_cmdline` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* // ============================================================================ // APIS // =========...
  * `psutil_proc_cwd` **(Compute Cores)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* State Mutation `state_mutation: 82`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` init.h, Python.h, libutil.h, cpuset.h, sysctl.h, user.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/tests/test_bsd.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.555)
- **Top Global Matches:** file_cluster_13: 7.555, file_cluster_12: 8.303, file_cluster_15: 8.889
- **Magnitude:** 465.4 | **LOC:** 588 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.6%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 85.8577% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_disks` **(Type Conversions)** (Impact: 8.4)
    * *Intent:* # test psutil.disk_usage() and psutil.disk_partitions() # against "df -a" def df(path): out = sh(f'd...
  * `test_ctx_switches` **(Defensive Guards)** (Impact: 8.0)
  * `test_cpu_times` **(Defensive Guards)** (Impact: 8.0)
  * `test_sensors_battery` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* # --- sensors_battery
  * `sysctl` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* """Expects a sysctl command with an argument and parse the result returning only the value of intere...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 235
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 113`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 63`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 4`, Test Assertions `test: 74`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .HAS_BATTERY, .PsutilTestCase, .TOLERANCE_SYS_MEM, .pytest, .retry_on_failure, .sh, .spawn_subproc, .terminate...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/tests/test_connections.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.804)
- **Top Global Matches:** file_cluster_12: 6.804, file_cluster_7: 9.02, file_cluster_5: 9.686
- **Magnitude:** 431.34 | **LOC:** 573 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.0%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 82.5723% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_combos` **(Defensive Guards)** (Impact: 25.2)
  * `test_count` **(Defensive Guards)** (Impact: 24.1)
  * `test_unix` **(Defensive Guards)** (Impact: 21.0)
  * `check_conn` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `check_socket` **(Defensive Guards)** (Impact: 13.6)
    * *Intent:* """Given a socket, makes sure it matches the one obtained via psutil. It assumes this process create...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 53 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 80`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 84`, Documentation Blocks `doc: 6`, Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .AF_UNIX, .HAS_NET_CONNECTIONS_UNIX, .PsutilTestCase, .ROOT_DIR, .SKIP_SYSCONS, .bind_socket, .bind_unix_socket, .check_connection_ntuple...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/arch/posix/net.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 5.775)
- **Top Global Matches:** file_cluster_3: 5.775, file_cluster_8: 20.393, file_cluster_6: 33.372
- **Magnitude:** 430.64 | **LOC:** 680 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%), Guard Balance (formerly Safety Score) (61.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psutil_net_if_flags` **(Many-Argument Workhorses)** (Impact: 95.8)
    * *Intent:* /* * Get all of the NIC flags and return them. */
  * `psutil_get_nic_speed` **(Compute Cores)** (Impact: 80.4)
  * `psutil_net_if_addrs` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* /* * Return NICs information a-la ifconfig as a list of tuples. * TODO: on Solaris we won't get any ...
  * `psutil_convert_ipaddr` **(Compute Cores)** (Impact: 33.0)
    * *Intent:* /* * Translate a sockaddr struct into a Python string. * Return None if address family is not AF_INE...
  * `psutil_net_if_duplex_speed` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* /* * Return stats about a particular network interface. * References: * http://www.i-scream.org/libs...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 41`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 7`, Imports & Includes `import: 23`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` init.h, Python.h, ifaddrs.h, errno.h, ifaddrs.h, if_packet.h, types.h, if.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/tests/test_misc.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.517)
- **Top Global Matches:** file_cluster_12: 7.517, file_cluster_15: 8.364, file_cluster_13: 8.888
- **Magnitude:** 422.56 | **LOC:** 868 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (32.1%), Complexity Load (formerly Cognitive Load) (25.3%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 82.9957% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_against` **(Defensive Guards)** (Impact: 17.4)
    * *Intent:* # no args for _ in range(2): ret = obj() assert self.calls == [((), {})] if expected_retval is not N...
  * `test__all__` **(Defensive Guards)** (Impact: 14.4)
  * `test_serialization` **(Defensive Guards)** (Impact: 12.3)
  * `test_cache_clear_public_apis` **(Defensive Guards)** (Impact: 8.0)
  * `test_original` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* # This was the original test before I made it dynamic to test it # against different types. Keeping ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 24 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 346`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 117`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 67`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 184`, Documentation Blocks `doc: 6`, Test Assertions `test: 78`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .HAS_NET_IO_COUNTERS, .PsutilTestCase, .process_namespace, .pytest, .reload_module, .system_namespace, collections, contextlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/arch/freebsd/sys_socks.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.541)
- **Top Global Matches:** file_cluster_3: 6.541, file_cluster_8: 20.498, file_cluster_6: 33.363
- **Magnitude:** 415.66 | **LOC:** 469 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psutil_gather_inet` **(Many-Argument Workhorses)** (Impact: 101.2)
    * *Intent:* // Reference: // https://github.com/freebsd/freebsd/blob/master/usr.bin/sockstat/sockstat.c
  * `psutil_gather_unix` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `psutil_net_connections` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `psutil_populate_xfiles` **(C Struct Operations)** (Impact: 11.6)
  * `psutil_get_file_from_sock` **(C Struct Operations)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 195
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 69`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 14`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` init.h, Python.h, inet.h, in.h, in_pcb.h, ip.h, tcp_var.h, file.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psutil-7.2.2/psutil/_psaix.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.39)
- **Top Global Matches:** file_cluster_12: 6.39, file_cluster_15: 9.027, file_cluster_13: 9.31
- **Magnitude:** 410.76 | **LOC:** 547 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 5.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.7%), Connectivity (formerly Api Exposure) (60.0%)
- **Documentation Coverage:** 69.7674% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exe` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* # there is no way to get executable path in AIX other than to guess, # and guessing is more complex ...
  * `net_connections` **(Compute Cores)** (Impact: 9.9)
    * *Intent:* """Return socket connections. If pid == -1 return system-wide connections (as opposed to connections...
  * `open_files` **(Type Conversions)** (Impact: 9.7)
    * *Intent:* # TODO rewrite without using procfiles (stat /proc/pid/fd/* and then # find matching name of the ino...
  * `disk_partitions` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* """Return system disk partitions."""
  * `net_if_stats` **(I/O & Config Routines)** (Impact: 7.8)
    * *Intent:* """Get NIC stats (isup, duplex, speed, mtu)."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 221
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 101`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 43`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.923
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.147147
  * `Imports (Out-Degree: 4):` ._common, ._ntuples, ._psposix, ._psutil_aix, functools, glob, os, re...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psutil-7.2.2/tests/test_posix.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.621)
- **Top Global Matches:** file_cluster_12: 7.621, file_cluster_15: 8.076, file_cluster_13: 8.765
- **Magnitude:** 408.68 | **LOC:** 472 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 1.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.5%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 85.9599% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ps` **(Many-Argument Workhorses)** (Impact: 21.1)
    * *Intent:* """Wrapper for calling the ps command with a little bit of cross-platform support for a narrow range...
  * `test_users` **(Defensive Guards)** (Impact: 19.8)
  * `test_users_started` **(Compute Cores)** (Impact: 18.7)
  * `test_pids` **(Compute Cores)** (Impact: 13.5)
    * *Intent:* # Note: this test might fail if the OS is starting/killing # other processes in the meantime pids_ps...
  * `test_disk_usage` **(Defensive Guards)** (Impact: 9.6)
    * *Intent:* # AIX can return '-' in df output instead of numbers, e.g. for /proc
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 223
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 103`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 4`, Test Assertions `test: 50`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.38
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .AARCH64, .HAS_NET_IO_COUNTERS, .PYTHON_EXE, .PsutilTestCase, .pytest, .retry_on_failure, .sh, .skip_on_access_denied...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `psutil-7.2.2/scripts/internal/print_announce.py` (PYTHON) | Magnitude: 66.02 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Variable Declarations (core_var_decl: 28), State Mutation (state_mutation: 26), snake_case Names (design_snake_case: 18)
- `psutil-7.2.2/Makefile` (MAKEFILE) | Magnitude: 95.0 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 174), Function Declarations (func_start: 71), Documentation Blocks (doc: 65), Global State (globals: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `psutil-7.2.2/tests/test_sudo.py` (PYTHON) | Magnitude: 58.08 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Test Assertions (test: 19), State Mutation (state_mutation: 16)
- `psutil-7.2.2/scripts/pmap.py` (PYTHON) | Magnitude: 24.34 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 6), Print / Console Output (debug_prints: 5)
- `psutil-7.2.2/psutil/arch/osx/sys.c` (C) | Magnitude: 8.36 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 3), Pointers & Addressing (pointers: 3)
- `psutil-7.2.2/psutil/arch/all/errors.c` (C) | Magnitude: 22.64 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Calls & Signatures With Arguments (args: 20), Pointers & Addressing (pointers: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `psutil-7.2.2/tests/test_contracts.py` (PYTHON) | Magnitude: 232.52 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 211), Structural Keywords (return/def/void/export) (structural_boundaries: 200), Defensive Checks (assert/try/guards) (safety: 184), Test Assertions (test: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `psutil-7.2.2/psutil/arch/osx/init.h` (C) | Magnitude: 53.9 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 97), Public / Exported Surface (api: 38), Calls & Signatures With Arguments (args: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `psutil-7.2.2/psutil/__init__.py` -> **Severity: 1.109** (Bridge: 0.0111 * Flux: 100.0%)
- `psutil-7.2.2/psutil/arch/posix/sysctl.c` -> **Severity: 0.057** (Bridge: 0.0006 * Flux: 99.95%)
- `psutil-7.2.2/psutil/_common.py` -> **Severity: 0.032** (Bridge: 0.0003 * Flux: 100.0%)
- `psutil-7.2.2/psutil/_pslinux.py` -> **Severity: 0.022** (Bridge: 0.0002 * Flux: 100.0%)
- `psutil-7.2.2/psutil/arch/windows/init.c` -> **Severity: 0.021** (Bridge: 0.0002 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `psutil-7.2.2/psutil/__init__.py` -> **Severity: 23.226** (Embedded: 0.2917 * Error Risk: 79.6309%)
- `psutil-7.2.2/psutil/arch/all/errors.c` -> **Severity: 17.502** (Embedded: 0.3395 * Error Risk: 51.5459%)
- `psutil-7.2.2/psutil/_common.py` -> **Severity: 15.806** (Embedded: 0.2153 * Error Risk: 73.4005%)
- `psutil-7.2.2/psutil/arch/all/str.c` -> **Severity: 15.237** (Embedded: 0.2369 * Error Risk: 64.3244%)
- `psutil-7.2.2/psutil/_ntuples.py` -> **Severity: 12.059** (Embedded: 0.1715 * Error Risk: 70.3145%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `psutil-7.2.2/psutil/_common.py` -> **Severity: 7500.339** (Blast Radius: 195.009 * Doc Risk: 38.4615%)
- `psutil-7.2.2/psutil/arch/all/errors.c` -> **Severity: 3156.0** (Blast Radius: 31.56 * Doc Risk: 100.0%)
- `psutil-7.2.2/psutil/arch/all/str.c` -> **Severity: 2615.1** (Blast Radius: 26.151 * Doc Risk: 100.0%)
- `psutil-7.2.2/psutil/__init__.py` -> **Severity: 1066.301** (Blast Radius: 48.102 * Doc Risk: 22.1675%)
- `psutil-7.2.2/psutil/arch/posix/sysctl.c` -> **Severity: 1050.8** (Blast Radius: 10.508 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 205 literal sites + 7 sites through wrappers = 212
- **`memory_alloc`:** 68 literal sites + 4 sites through wrappers = 72
- **`panics_and_aborts`:** 280 literal sites + 2 sites through wrappers = 282

- `sa_dup` (function, memory_alloc, primitive): 4 call sites in 1 files -- `psutil-7.2.2/psutil/arch/aix/ifaddrs.c`
- `exit_with` (function, debug_prints, primitive): 2 call sites in 1 files -- `psutil-7.2.2/scripts/internal/git_pre_commit.py`
- `exit_with` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `psutil-7.2.2/scripts/internal/git_pre_commit.py`
- `print_header` (function, debug_prints, primitive): 2 call sites in 1 files -- `psutil-7.2.2/scripts/internal/print_api_speed.py`
- `safe_print` (function, debug_prints, primitive): 2 call sites in 1 files -- `psutil-7.2.2/scripts/pmap.py`
- `print_header` (function, debug_prints, primitive): 1 call sites in 1 files -- `psutil-7.2.2/scripts/internal/print_downloads.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 8808 call pairs -- scoped 29.3%, unique 4.5%, ambiguous 2.0%, external 64.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6472 | 37.0% | 0.0% | 2.7% | 60.3% |
| c | 2329 | 7.7% | 17.1% | 0.3% | 74.9% |
| shell | 4 | 25.0% | 0.0% | 0.0% | 75.0% |
| html | 3 | 33.3% | 0.0% | 0.0% | 66.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 162 source files by call graph, 15 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `psutil-7.2.2/psutil/arch/all/errors.c` | 64 | 171 | 124 |
| `psutil-7.2.2/psutil/__init__.py` | 30 (+24 possible) | 92 | 73 |
| `psutil-7.2.2/psutil/_common.py` | 30 (+1 possible) | 188 | 129 |
| `psutil-7.2.2/psutil/arch/all/str.c` | 26 | 50 | 121 |
| `psutil-7.2.2/psutil/arch/posix/sysctl.c` | 22 | 39 | 8 |

| Header | Files that include it |
|---|---|
| `psutil-7.2.2/psutil/arch/all/init.h` | 87 |
| `psutil-7.2.2/psutil/arch/aix/common.h` | 3 |
| `psutil-7.2.2/psutil/arch/aix/ifaddrs.h` | 3 |
| `psutil-7.2.2/psutil/arch/osx/init.h` | 3 |
| `psutil-7.2.2/psutil/arch/windows/ntextapi.h` | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 3 | 3 | 0 |
| win32api | 3 | 3 | 0 |
| pip | 2 | 2 | 0 |
| requests | 2 | 2 | 0 |
| win32con | 2 | 2 | 0 |
| win32process | 2 | 2 | 0 |
| psleak | 1 | 1 | 0 |
| pyperf | 1 | 1 | 0 |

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
