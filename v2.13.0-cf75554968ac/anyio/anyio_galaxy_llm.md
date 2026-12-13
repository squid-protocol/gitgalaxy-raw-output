# ARCHITECTURAL_BRIEF: anyio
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
- **Scope:** 86 analyzed artifact(s), 18342 LOC.
- **Load-bearing artifact:** `anyio-4.13.0/src/anyio/__init__.py` -- 37 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `anyio-4.13.0/src/anyio/_backends/_asyncio.py` -- pulls in 45 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `anyio-4.13.0/src/anyio/_backends/_asyncio.py` at magnitude 3526.92 (structural weight, not risk).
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
| Total Artifacts | 119 |
| Analyzed Artifacts (Scanned) | 86 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 33 |
| Total LOC | 18342 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 72.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2193 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1855 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 29.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4291 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 72 | 17881 | 83.7% |
| YAML | 8 | 461 | 9.3% |
| PLAINTEXT | 5 | 0 | 5.8% |
| MARKDOWN | 1 | 0 | 1.2% |

## 4.1 SOURCE ENCODINGS
All 86 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 24%, Large Core Modules (3) 23%, Large Core Modules (2) 22%, Generic / Templated Code Files 9%, Parameter Forwarders Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 80 | 93.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 7.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 33*

**Composition by Extension & Reason:**
- `.rst`: 24x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.3 | 33.0 | 36.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 45.0 | 49.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 12.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.4 | 28.6 | 13.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 64.9 | 100.0 | 100.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 38.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 66.3 | 87.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 269 | 38 | 9 | `anyio-4.13.0/src/anyio/_backends/_asyncio.py` |
| cleanup | 1004 | 51 | 17 | `anyio-4.13.0/tests/test_taskgroups.py` |
| guards | 2098 | 55 | 48 | `anyio-4.13.0/src/anyio/_backends/_asyncio.py` |
| danger | 937 | 53 | 25 | `anyio-4.13.0/src/anyio/_backends/_asyncio.py` |
| concurrency | 3759 | 60 | 107 | `anyio-4.13.0/tests/test_sockets.py` |
| connectivity | 2073 | 68 | 69 | `anyio-4.13.0/tests/test_sockets.py` |
| io | 227 | 22 | 6 | `anyio-4.13.0/tests/test_fileio.py` |
| crypto | 7 | 5 | 0 | `anyio-4.13.0/src/anyio/streams/tls.py` |
| ipc | 6 | 4 | 0 | `anyio-4.13.0/src/anyio/to_process.py` |
| time | 4 | 2 | 0 | `anyio-4.13.0/tests/test_sockets.py` |
| serialization | 9 | 2 | 0 | `anyio-4.13.0/src/anyio/to_process.py` |
| regex | 2 | 2 | 0 | `anyio-4.13.0/src/anyio/streams/tls.py` |
| events | 235 | 23 | 4 | `anyio-4.13.0/tests/streams/test_memory.py` |
| tests | 1307 | 30 | 33 | `anyio-4.13.0/tests/test_sockets.py` |
| docs | 422 | 57 | 10 | `anyio-4.13.0/src/anyio/_core/_synchronization.py` |
| debt | 169 | 30 | 6 | `anyio-4.13.0/tests/test_sockets.py` |
| mutation | 5116 | 66 | 147 | `anyio-4.13.0/src/anyio/_backends/_asyncio.py` |
| dead_code | 596 | 27 | 19 | `anyio-4.13.0/tests/test_taskgroups.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 1 | 0 | `anyio-4.13.0/tests/streams/test_text.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.8333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.6125**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `anyio-4.13.0/tests/test_fileio.py` (Hits: 50)
- `anyio-4.13.0/tests/test_sockets.py` (Hits: 39)
- `anyio-4.13.0/tests/test_tempfile.py` (Hits: 27)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`anyio-4.13.0/src/anyio/__init__.py`) — 37 inbound connections
2. **__init__.py** (`anyio-4.13.0/src/anyio/abc/__init__.py`) — 29 inbound connections
3. **_tasks.py** (`anyio-4.13.0/src/anyio/_core/_tasks.py`) — 28 inbound connections
4. **_eventloop.py** (`anyio-4.13.0/src/anyio/_core/_eventloop.py`) — 27 inbound connections
5. **_asyncio.py** (`anyio-4.13.0/src/anyio/_backends/_asyncio.py`) — 21 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_asyncio.py** (`anyio-4.13.0/src/anyio/_backends/_asyncio.py`) — 45 outbound dependencies
2. **test_sockets.py** (`anyio-4.13.0/tests/test_sockets.py`) — 40 outbound dependencies
3. **_trio.py** (`anyio-4.13.0/src/anyio/_backends/_trio.py`) — 39 outbound dependencies
4. **_sockets.py** (`anyio-4.13.0/src/anyio/_core/_sockets.py`) — 25 outbound dependencies
5. **test_from_thread.py** (`anyio-4.13.0/tests/test_from_thread.py`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `connect_tcp` **(Many-Argument Workhorses)** (@ `anyio-4.13.0/src/anyio/_core/_sockets.py`) -> Impact: **75.8** | LOC: 135
- `_spawn` **(Many-Argument Workhorses)** (@ `anyio-4.13.0/src/anyio/_backends/_asyncio.py`) -> Impact: **73.5** | LOC: 99
- `create_tcp_listener` **(Many-Argument Workhorses)** (@ `anyio-4.13.0/src/anyio/_core/_sockets.py`) -> Impact: **68.0** | LOC: 135
- `run_process` **(Many-Argument Workhorses)** (@ `anyio-4.13.0/src/anyio/_core/_subprocesses.py`) -> Impact: **50.6** | LOC: 104
- `__exit__` **(Stateful Encapsulated Methods)** (@ `anyio-4.13.0/src/anyio/_backends/_asyncio.py`) -> Impact: **49.6** | LOC: 97
- `_validate_socket` **(Many-Argument Workhorses)** (@ `anyio-4.13.0/src/anyio/abc/_sockets.py`) -> Impact: **45.0** | LOC: 67
- `run_sync` **(Many-Argument Workhorses)** (@ `anyio-4.13.0/src/anyio/to_process.py`) -> Impact: **40.7** | LOC: 144
- `__call__` **(Many-Argument Workhorses)** (@ `anyio-4.13.0/src/anyio/functools.py`) -> Impact: **40.0** | LOC: 80
  * *Intent:* # Easy case first: if maxsize == 0, no caching is done if self._maxsize == 0: value = await self.__wrapped__(*args, **kwargs) self._misses += 1 return...
- `_deliver_cancellation` **(Stateful Encapsulated Methods)** (@ `anyio-4.13.0/src/anyio/_backends/_asyncio.py`) -> Impact: **31.7** | LOC: 45
  * *Intent:* """ Deliver cancellation to directly contained tasks and nested cancel scopes. Schedule another run at the end if we still have tasks eligible for can...
- `__aexit__` **(Stateful Encapsulated Methods)** (@ `anyio-4.13.0/src/anyio/_backends/_asyncio.py`) -> Impact: **29.9** | LOC: 62

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `anyio-4.13.0/tests` | 22 | 12462.52 | 32.32% | 0.0% |
| `anyio-4.13.0/src/anyio/_backends` | 3 | 4660.44 | 64.88% | 58.13% |
| `anyio-4.13.0/src/anyio/_core` | 16 | 2979.06 | 37.24% | 10.89% |
| `anyio-4.13.0/tests/streams` | 7 | 1851.9 | 34.31% | 0.0% |
| `anyio-4.13.0/src/anyio` | 8 | 1502.98 | 54.03% | 1.58% |
| `anyio-4.13.0/src/anyio/streams` | 7 | 951.5 | 49.53% | 43.59% |
| `anyio-4.13.0/src/anyio/abc` | 8 | 636.34 | 13.8% | 12.21% |
| `anyio-4.13.0/.github/ISSUE_TEMPLATE` | 3 | 45.94 | 1.83% | 39.41% |
| `anyio-4.13.0/.github/workflows` | 3 | 44.46 | 2.01% | 33.33% |
| `anyio-4.13.0/docs` | 1 | 34.58 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `anyio-4.13.0/src/anyio/streams/stapled.py` -> **100.0%** Exposure
- `anyio-4.13.0/.github/ISSUE_TEMPLATE/bug_report.yaml` -> **99.9999%** Exposure
- `anyio-4.13.0/.github/workflows/test-downstream.yml` -> **99.9859%** Exposure
- `anyio-4.13.0/src/anyio/_core/_synchronization.py` -> **99.9693%** Exposure
- `anyio-4.13.0/src/anyio/streams/memory.py` -> **99.9572%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `anyio-4.13.0/src/anyio/functools.py` -> **100.0%** Exposure
- `anyio-4.13.0/src/anyio/pytest_plugin.py` -> **100.0%** Exposure
- `anyio-4.13.0/src/anyio/streams/buffered.py` -> **100.0%** Exposure
- `anyio-4.13.0/src/anyio/to_process.py` -> **100.0%** Exposure
- `anyio-4.13.0/src/anyio/_core/_sockets.py` -> **99.9998%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `anyio-4.13.0/tests/test_taskgroups.py` -> **113** Orphaned Functions | **8** Duplicates
- `anyio-4.13.0/tests/test_fileio.py` -> **88** Orphaned Functions | **0** Duplicates
- `anyio-4.13.0/src/anyio/_backends/_trio.py` -> **60** Orphaned Functions | **15** Duplicates
- `anyio-4.13.0/src/anyio/_backends/_asyncio.py` -> **54** Orphaned Functions | **12** Duplicates
- `anyio-4.13.0/tests/test_from_thread.py` -> **51** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `614` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `anyio-4.13.0/src/anyio/_backends/_asyncio.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.024)
- **Top Global Matches:** file_cluster_5: 8.024, file_cluster_12: 8.519, file_cluster_7: 10.629
- **Magnitude:** 3526.92 | **LOC:** 2997 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **45**; blast radius 15.407; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_spawn` **(Many-Argument Workhorses)** (Impact: 73.5)
  * `__exit__` **(Stateful Encapsulated Methods)** (Impact: 49.6)
  * `_deliver_cancellation` **(Stateful Encapsulated Methods)** (Impact: 31.7)
    * *Intent:* """ Deliver cancellation to directly contained tasks and nested cancel scopes. Schedule another run ...
  * `__aexit__` **(Stateful Encapsulated Methods)** (Impact: 29.9)
  * `receive_fds` **(Defensive Guards)** (Impact: 29.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 184 instances
* *Amplified Cascading Flux:* 242 instances
* *Async & Concurrency (weighted view):* 1221
* *State Mutation (weighted view):* 862
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 347`, Structural Keywords (return/def/void/export) `structural_boundaries: 759`, Calls & Signatures With Arguments `args: 224`, Function Declarations `func_start: 219`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 97`, State Mutation `state_mutation: 378`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 54`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 177`, Async & Concurrency `concurrency: 301`, Imports & Includes `import: 63`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 189`, Documentation Blocks `doc: 11`, Locks & Synchronization `sync_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 82`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.407
  * `Betweenness (structural):` 0.032356 | `Closeness (structural):` 0.288401
  * `Imports (Out-Degree: 15):` ..CapacityLimiterStatistics, ..EventStatistics, ..LockStatistics, ..TaskInfo, .._core._eventloop, .._core._exceptions, .._core._sockets, .._core._streams...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/tests/test_sockets.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.91)
- **Top Global Matches:** file_cluster_12: 7.91, file_cluster_15: 9.338, file_cluster_11: 9.829
- **Magnitude:** 3425.5 | **LOC:** 2526 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **40**; blast radius 4.204; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (75.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.7%)
- **Documentation Coverage:** 96.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `factory` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `sock_or_fd_factory` **(Compute Cores)** (Impact: 21.0)
  * `test_tcp_listener_retry_after_partial_failure` **(Defensive Guards)** (Impact: 14.8)
    * *Intent:* """ Simulate a case where the first bind() succeeds with an ephemeral port, the second bind() fails ...
  * `fake_bind` **(Defensive Guards)** (Impact: 12.9)
  * `test_multi_listener` **(Defensive Guards)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 303 instances
* *Amplified Cascading Flux:* 80 instances
* *Async & Concurrency (weighted view):* 2089
* *State Mutation (weighted view):* 418
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 1136`, Calls & Signatures With Arguments `args: 194`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 258`, Duplicated Logic `duplicate_logic: 23`
* *Architecture:* File & Network I/O `io: 39`, Public / Exported Surface `api: 200`, Async & Concurrency `concurrency: 574`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 218`, Documentation Blocks `doc: 10`, Test Assertions `test: 301`, Resource Cleanup (close/free/dispose) `cleanup: 162`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.204
  * `Betweenness (structural):` 0.001835 | `Closeness (structural):` 0.011765
  * `Imports (Out-Degree: 17):` .conftest, __future__, _pytest.fixtures, _pytest.logging, _pytest.monkeypatch, _pytest.tmpdir, _typeshed, anyio...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/tests/test_taskgroups.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.347)
- **Top Global Matches:** file_cluster_12: 8.347, file_cluster_5: 10.167, file_cluster_7: 10.519
- **Magnitude:** 2349.86 | **LOC:** 1943 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.0%), Guard Balance (formerly Safety Score) (37.8%)
- **Documentation Coverage:** 84.4388% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_call_graph` **(Defensive Guards)** (Impact: 8.8)
  * `test_eager_task_factory` **(Annotated & Test Methods)** (Impact: 6.7)
  * `taskfunc` **(Compute Cores)** (Impact: 6.5)
  * `test_start_exception_delivery` **(Parameter Forwarders)** (Impact: 4.8)
  * `test_run_natively` **(Annotated & Test Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 220 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 1575
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 941`, Calls & Signatures With Arguments `args: 195`, Function Declarations `func_start: 194`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 164`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 113`
* *Architecture:* Public / Exported Surface `api: 196`, Async & Concurrency `concurrency: 475`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 217`, Documentation Blocks `doc: 30`, Test Assertions `test: 217`, Resource Cleanup (close/free/dispose) `cleanup: 219`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` .conftest, __future__, anyio, anyio.abc, anyio.lowlevel, asyncio, collections.abc, exceptiongroup...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/tests/test_synchronization.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.006)
- **Top Global Matches:** file_cluster_12: 8.006, file_cluster_15: 9.666, file_cluster_11: 9.72
- **Magnitude:** 1516.08 | **LOC:** 932 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.4%), Guard Balance (formerly Safety Score) (41.5%)
- **Documentation Coverage:** 91.3978% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_increase_tokens_lets_others_acquire` **(Type Conversions)** (Impact: 8.5)
  * `test_bad_init_value` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* # TODO: Remove this once Python 3.9 is dropped if sys.version_info < (3, 10) and anyio_backend_name ...
  * `test_cancel_during_acquire` **(Defensive Guards)** (Impact: 6.4)
  * `test_cancel_during_acquire` **(Defensive Guards)** (Impact: 6.4)
  * `test_statistics` **(Defensive Guards)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 156 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 1036
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 427`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 134`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 98`, Async & Concurrency `concurrency: 256`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 114`, Documentation Blocks `doc: 8`, Test Assertions `test: 86`, Locks & Synchronization `sync_locks: 64`, Resource Cleanup (close/free/dispose) `cleanup: 85`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` .conftest, __future__, anyio, anyio.abc, anyio.lowlevel, asyncio, contextlib, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/tests/test_fileio.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.576)
- **Top Global Matches:** file_cluster_12: 8.576, file_cluster_13: 9.466, file_cluster_15: 9.852
- **Magnitude:** 1344.42 | **LOC:** 771 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.2%), Guard Balance (formerly Safety Score) (32.3%)
- **Documentation Coverage:** 97.8142% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_properties` **(Defensive Guards)** (Impact: 11.1)
    * *Intent:* """ Ensure that all public properties and methods are available on the async Path class. """
  * `test_rglob_case_sensitive` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* # glob added case_sensitive parameter in 3.12 match_glob_uppercase = "*.TXT" # expect no paths with ...
  * `test_glob_case_sensitive` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* # glob added case_sensitive parameter in 3.12 match_glob = "**/DUMMY*.txt" # expect no paths with ca...
  * `test_is_block_device` **(Defensive Guards)** (Impact: 6.1)
  * `test_from_uri` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 138 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 852
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 110`, Unreferenced Definitions `unreferenced_by_name: 88`
* *Architecture:* File & Network I/O `io: 50`, Public / Exported Surface `api: 92`, Async & Concurrency `concurrency: 162`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 152`, Documentation Blocks `doc: 1`, Test Assertions `test: 129`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, _pytest.tmpdir, anyio, collections.abc, grp, os, pathlib, platform...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/src/anyio/_backends/_trio.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.175)
- **Top Global Matches:** file_cluster_5: 7.175, file_cluster_12: 8.815, file_cluster_7: 10.197
- **Magnitude:** 1123.0 | **LOC:** 1344 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **39**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (99.3%), Mutation Surface (formerly State Flux) (98.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open_process` **(Many-Argument Workhorses)** (Impact: 25.8)
  * `receive_fds` **(Defensive Guards)** (Impact: 25.6)
  * `send_fds` **(Defensive Guards)** (Impact: 15.6)
  * `create_udp_socket` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `_convert_socket_error` **(Stateful Encapsulated Methods)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 41 instances
* *Amplified Cascading Flux:* 35 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 332
* *State Mutation (weighted view):* 171
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 499`, Calls & Signatures With Arguments `args: 160`, Function Declarations `func_start: 160`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 101`, Duplicated Logic `duplicate_logic: 15`, Unreferenced Definitions `unreferenced_by_name: 60`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 139`, Async & Concurrency `concurrency: 127`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Locks & Synchronization `sync_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` ..CapacityLimiterStatistics, ..EventStatistics, ..LockStatistics, ..RunFinishedError, ..TaskInfo, ..WouldBlock, .._core._eventloop, .._core._exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/tests/test_from_thread.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.94)
- **Top Global Matches:** file_cluster_5: 7.94, file_cluster_12: 9.564, file_cluster_7: 10.378
- **Magnitude:** 816.2 | **LOC:** 752 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.5%), Complexity Load (formerly Cognitive Load) (43.8%)
- **Documentation Coverage:** 95.8115% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_thread_cancelled` **(Annotated & Test Methods)** (Impact: 8.4)
  * `test_run_sync_from_thread_pooling` **(Defensive Guards)** (Impact: 6.8)
  * `test_from_async` **(Annotated & Test Methods)** (Impact: 6.8)
  * `test_aexit_with_exception` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* """ Test that when the portal exits with an exception, all tasks are cancelled. """
  * `test_aexit_without_exception` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* """Test that when the portal exits, it waits for all tasks to finish."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 58 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 424
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 367`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 65`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 98`, Async & Concurrency `concurrency: 134`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 7`, Test Assertions `test: 80`, Resource Cleanup (close/free/dispose) `cleanup: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` .conftest, __future__, _pytest.logging, anyio, anyio._core._exceptions, anyio.abc, anyio.from_thread, anyio.lowlevel...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/src/anyio/_core/_fileio.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.722)
- **Top Global Matches:** file_cluster_5: 7.722, file_cluster_12: 7.979, file_cluster_0: 8.962
- **Magnitude:** 754.66 | **LOC:** 800 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **12**; blast radius 15.589; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (95.9%), Complexity Load (formerly Cognitive Load) (90.3%), Connectivity (formerly Api Exposure) (85.0%)
- **Documentation Coverage:** 98.3051% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `walk` **(Generic / Templated Code)** (Impact: 7.7)
  * `__aiter__` **(Generic / Templated Code)** (Impact: 6.0)
  * `iterdir` **(Generic / Templated Code)** (Impact: 4.6)
  * `symlink_to` **(Defensive Guards)** (Impact: 4.5)
  * `relative_to` **(Parameter Forwarders)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 34 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 295
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 305`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 37`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 118`, Async & Concurrency `concurrency: 125`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.589
  * `Betweenness (structural):` 0.005173 | `Closeness (structural):` 0.278591
  * `Imports (Out-Degree: 2):` ..abc, ..to_thread, __future__, _typeshed, collections.abc, dataclasses, functools, os...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/src/anyio/_core/_sockets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.63)
- **Top Global Matches:** file_cluster_4: 9.63, file_cluster_5: 10.002, file_cluster_12: 10.284
- **Magnitude:** 713.94 | **LOC:** 1004 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **25**; blast radius 9.31; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (69.0%), Guard Balance (formerly Safety Score) (68.1%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect_tcp` **(Many-Argument Workhorses)** (Impact: 75.8)
  * `create_tcp_listener` **(Many-Argument Workhorses)** (Impact: 68.0)
  * `as_connectable` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `setup_unix_local_socket` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `setup_raw_socket` **(Many-Argument Workhorses)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 61 instances
* *Async & Concurrency (weighted view):* 159
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 79`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.31
  * `Betweenness (structural):` 0.025302 | `Closeness (structural):` 0.284395
  * `Imports (Out-Degree: 13):` ..ConnectionFailed, ..abc, ..streams.stapled, ..streams.tls, ..to_thread, ._eventloop, ._resources, ._synchronization...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/tests/test_functools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.232)
- **Top Global Matches:** file_cluster_12: 8.232, file_cluster_13: 9.445, file_cluster_15: 9.863
- **Magnitude:** 636.9 | **LOC:** 507 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.7%), Guard Balance (formerly Safety Score) (30.8%)
- **Documentation Coverage:** 98.4252% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_lru_eviction` **(Defensive Guards)** (Impact: 6.0)
  * `test_lock_granularity` **(Annotated & Test Methods)** (Impact: 5.2)
    * *Intent:* """ Test that calls to the cached function with different arguments can occur concurrently and do no...
  * `test_caching` **(Defensive Guards)** (Impact: 4.8)
  * `func` **(Type Conversions)** (Impact: 4.5)
  * `test_ttl_contested_lock` **(Defensive Guards)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 47 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 364
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 303`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 38`, Duplicated Logic `duplicate_logic: 18`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 69`, Async & Concurrency `concurrency: 129`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 93`, Documentation Blocks `doc: 1`, Test Assertions `test: 47`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` __future__, anyio, anyio.functools, anyio.lowlevel, collections.abc, decimal, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/tests/streams/test_memory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.575)
- **Top Global Matches:** file_cluster_12: 8.575, file_cluster_5: 10.087, file_cluster_7: 10.735
- **Magnitude:** 611.24 | **LOC:** 525 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.6%), Complexity Load (formerly Cognitive Load) (40.2%)
- **Documentation Coverage:** 81.0811% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_statistics` **(Defensive Guards)** (Impact: 7.9)
  * `test_iterate` **(Defensive Guards)** (Impact: 2.8)
  * `test_send_when_cancelled` **(Interface Declarations)** (Impact: 2.2)
    * *Intent:* """ Test that calling send() in a cancelled scope prevents it from going through with the operation....
  * `test_cancel_during_receive` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* """ Test that cancelling a pending receive() operation does not cause an item in the stream to be lo...
  * `test_cancel_during_receive_buffered` **(Interface Declarations)** (Impact: 2.2)
    * *Intent:* """ Test that sending an item to a memory object stream when the receiver that is next in line has b...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 69 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 452
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 107`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 7`, Test Assertions `test: 49`, Resource Cleanup (close/free/dispose) `cleanup: 79`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` ..conftest, __future__, anyio, anyio.abc, anyio.streams.memory, asyncio, exceptiongroup, gc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/tests/streams/test_tls.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.65)
- **Top Global Matches:** file_cluster_15: 7.65, file_cluster_11: 7.779, file_cluster_12: 8.161
- **Magnitude:** 576.54 | **LOC:** 564 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (45.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ragged_eofs` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `test_send_eof_not_implemented` **(Many-Argument Workhorses)** (Impact: 8.7)
  * `test_extra_attributes` **(Defensive Guards)** (Impact: 8.6)
  * `test_handshake_fail` **(Defensive Guards)** (Impact: 5.9)
  * `test_unwrap` **(Defensive Guards)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 47 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 318
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 81`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 83`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` __future__, anyio, anyio.abc, anyio.streams.stapled, anyio.streams.tls, contextlib, pytest, socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/tests/test_to_thread.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.95)
- **Top Global Matches:** file_cluster_12: 7.95, file_cluster_5: 9.434, file_cluster_11: 9.492
- **Magnitude:** 458.66 | **LOC:** 389 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.7%), Complexity Load (formerly Cognitive Load) (36.9%)
- **Documentation Coverage:** 95.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_asyncio_run_sync_multiple` **(Defensive Guards)** (Impact: 6.3)
  * `test_asyncio_no_root_task` **(Defensive Guards)** (Impact: 5.5)
    * *Intent:* """ Regression test for #264. Ensures that to_thread.run_sync() does not raise an error when there i...
  * `test_multiple_threads` **(Defensive Guards)** (Impact: 5.2)
  * `test_single_thread` **(Defensive Guards)** (Impact: 4.8)
  * `test_run_in_custom_limiter` **(Defensive Guards)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 41 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 290
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 34`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 85`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 7`, Test Assertions `test: 29`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` .conftest, __future__, anyio, anyio._core._eventloop, anyio.from_thread, anyio.to_thread, asyncio, concurrent.futures...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/src/anyio/_core/_synchronization.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.405)
- **Top Global Matches:** file_cluster_15: 8.405, file_cluster_0: 8.542, file_cluster_13: 8.594
- **Magnitude:** 444.4 | **LOC:** 758 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **12**; blast radius 26.005; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Mutation Surface (formerly State Flux) (92.4%), Connectivity (formerly Api Exposure) (76.0%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 14.4)
  * `total_tokens` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `wait` **(Defensive Guards)** (Impact: 5.3)
    * *Intent:* """Wait for a notification."""
  * `__aexit__` **(Generic / Templated Code)** (Impact: 4.9)
  * `_event` **(Encapsulated Accessors)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 26`, Duplicated Logic `duplicate_logic: 18`
* *Architecture:* Public / Exported Surface `api: 78`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 45`, Locks & Synchronization `sync_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.005
  * `Betweenness (structural):` 0.003205 | `Closeness (structural):` 0.362415
  * `Imports (Out-Degree: 5):` ..lowlevel, ._eventloop, ._exceptions, ._tasks, ._testing, __future__, collections, collections.abc...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/src/anyio/_core/_tempfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.804)
- **Top Global Matches:** file_cluster_5: 6.804, file_cluster_12: 7.327, file_cluster_0: 9.651
- **Magnitude:** 382.12 | **LOC:** 614 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 7.234; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (79.3%), Complexity Load (formerly Cognitive Load) (69.6%), Guard Balance (formerly Safety Score) (58.0%)
- **Documentation Coverage:** 88.7324% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.3)
  * `__aexit__` **(Generic / Templated Code)** (Impact: 5.0)
  * `_check` **(Encapsulated Accessors)** (Impact: 4.5)
  * `write` **(Compute Cores)** (Impact: 4.4)
    * *Intent:* """ Asynchronously write data to the spooled temporary file. If the file has not yet been rolled ove...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 153
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 20`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 73`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.234
  * `Betweenness (structural):` 0.001473 | `Closeness (structural):` 0.2482
  * `Imports (Out-Degree: 3):` .._core._fileio, ..lowlevel, ..to_thread, __future__, _typeshed, collections.abc, io, os...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/src/anyio/functools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.982)
- **Top Global Matches:** file_cluster_5: 7.982, file_cluster_7: 10.766, file_cluster_12: 11.411
- **Magnitude:** 356.94 | **LOC:** 410 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 3.836; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (89.8%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* # Easy case first: if maxsize == 0, no caching is done if self._maxsize == 0: value = await self.__w...
  * `reduce` **(Defensive Guards)** (Impact: 24.9)
  * `lru_cache` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `__init__` **(Encapsulated Accessors)** (Impact: 6.1)
  * `__call__` **(Parameter Forwarders)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 44 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 56`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.836
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011765
  * `Imports (Out-Degree: 3):` ._core._eventloop, ._core._synchronization, .lowlevel, __future__, collections, collections.abc, functools, inspect...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/src/anyio/pytest_plugin.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.865)
- **Top Global Matches:** file_cluster_5: 7.865, file_cluster_7: 9.354, file_cluster_12: 9.458
- **Magnitude:** 335.58 | **LOC:** 364 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 4.204; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%), Complexity Load (formerly Cognitive Load) (66.7%)
- **Documentation Coverage:** 88.0952% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_fixture_setup` **(Compute Cores)** (Impact: 26.5)
  * `wrapper` **(Compute Cores)** (Impact: 19.1)
    * *Intent:* # Rebind any fixture methods to the request instance if ( request.instance and ismethod(func) and ty...
  * `__call__` **(Defensive Guards)** (Impact: 18.9)
    * *Intent:* """ Return an unbound port for the given address family. :param family: if omitted, both IPv4 and IP...
  * `pytest_collection_finish` **(I/O & Config Routines)** (Impact: 18.4)
  * `pytest_pycollect_makeitem` **(Defensive Guards)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 55`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 21`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 3`, Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.204
  * `Betweenness (structural):` 0.000523 | `Closeness (structural):` 0.011765
  * `Imports (Out-Degree: 7):` ._core._eventloop, ._core._exceptions, .abc, .get_available_backends, __future__, _pytest.fixtures, _pytest.outcomes, _pytest.python...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/tests/test_tempfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.778)
- **Top Global Matches:** file_cluster_12: 7.778, file_cluster_7: 9.533, file_cluster_11: 10.447
- **Magnitude:** 333.44 | **LOC:** 203 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_mkstemp` **(Defensive Guards)** (Impact: 12.6)
  * `test_mkdtemp` **(Defensive Guards)** (Impact: 4.8)
  * `test_context_manager` **(Defensive Guards)** (Impact: 3.3)
  * `test_exception_handling` **(Defensive Guards)** (Impact: 3.3)
  * `test_writelines` **(Defensive Guards)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 227
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 29`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Test Assertions `test: 21`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, anyio, os, pathlib, pytest, shutil, tempfile, typing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/src/anyio/from_thread.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.159)
- **Top Global Matches:** file_cluster_5: 6.159, file_cluster_12: 8.016, file_cluster_7: 10.143
- **Magnitude:** 296.48 | **LOC:** 579 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **18**; blast radius 12.027; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (60.1%), Complexity Load (formerly Cognitive Load) (54.1%)
- **Documentation Coverage:** 88.6792% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_call_func` **(Stateful Encapsulated Methods)** (Impact: 26.3)
  * `start_task` **(Many-Argument Workhorses)** (Impact: 13.3)
  * `start_blocking_portal` **(Defensive Guards)** (Impact: 10.8)
  * `task_done` **(Compute Cores)** (Impact: 7.6)
  * `__exit__` **(Stateful Encapsulated Methods)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 37`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.027
  * `Betweenness (structural):` 0.004903 | `Closeness (structural):` 0.288401
  * `Imports (Out-Degree: 7):` ._core._eventloop, ._core._exceptions, ._core._synchronization, ._core._tasks, .abc._tasks, .lowlevel, __future__, collections.abc...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/src/anyio/abc/_sockets.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.914)
- **Top Global Matches:** file_cluster_5: 8.914, file_cluster_12: 9.96, file_cluster_4: 10.886
- **Magnitude:** 269.9 | **LOC:** 400 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **15**; blast radius 16.503; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (58.6%), Connectivity (formerly Api Exposure) (56.1%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_validate_socket` **(Many-Argument Workhorses)** (Impact: 45.0)
  * `extra_attributes` **(Callbacks & Closures)** (Impact: 7.1)
  * `serve` **(Generic / Templated Code)** (Impact: 6.7)
  * `from_socket` **(Parameter Forwarders)** (Impact: 2.7)
  * `from_socket` **(Parameter Forwarders)** (Impact: 2.6)
    * *Intent:* """ Wrap an existing socket object or file descriptor as a connected UDP socket. The newly created s...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 112
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 20`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.503
  * `Betweenness (structural):` 0.034295 | `Closeness (structural):` 0.284395
  * `Imports (Out-Degree: 8):` .._core._eventloop, .._core._sockets, .._core._typedattr, ..create_task_group, ._streams, ._tasks, __future__, abc...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/src/anyio/to_process.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 11.503)
- **Top Global Matches:** file_cluster_12: 11.503, file_cluster_5: 11.544, file_cluster_7: 11.771
- **Magnitude:** 269.12 | **LOC:** 267 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 3.889; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Guard Balance (formerly Safety Score) (77.8%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_sync` **(Many-Argument Workhorses)** (Impact: 40.7)
  * `process_worker` **(Defensive Guards)** (Impact: 14.8)
    * *Intent:* # Redirect standard streams to os.devnull so that user code won't interfere with the # parent-worker...
  * `send_raw_command` **(Defensive Guards)** (Impact: 10.0)
  * `current_default_process_limiter` **(Defensive Guards)** (Impact: 2.7)
    * *Intent:* """ Return the capacity limiter that is used by default to limit the number of worker processes. :re...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 38 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 63
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 53`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.889
  * `Betweenness (structural):` 0.000507 | `Closeness (structural):` 0.011765
  * `Imports (Out-Degree: 11):` ._core._eventloop, ._core._exceptions, ._core._subprocesses, ._core._synchronization, ._core._tasks, .abc, .lowlevel, .streams.buffered...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/src/anyio/streams/tls.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.035)
- **Top Global Matches:** file_cluster_5: 7.035, file_cluster_12: 7.415, file_cluster_7: 9.461
- **Magnitude:** 262.32 | **LOC:** 422 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 4.513; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.6%), Complexity Load (formerly Cognitive Load) (70.2%), Guard Balance (formerly Safety Score) (58.3%)
- **Documentation Coverage:** 86.2069% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_call_sslobject_method` **(Defensive Guards)** (Impact: 24.2)
  * `wrap` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `handle_handshake_error` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* """ Handle an exception raised during the TLS handshake. This method does 3 things: #. Forcefully cl...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.3)
  * `send_eof` **(Type Conversions)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 85
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 23`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.513
  * `Betweenness (structural):` 0.000251 | `Closeness (structural):` 0.206833
  * `Imports (Out-Degree: 8):` ..BrokenResourceError, ..EndOfStream, .._core._typedattr, ..abc, ..aclose_forcefully, ..fail_after, ..get_cancelled_exc_class, ..to_thread...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `anyio-4.13.0/tests/test_subprocesses.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.757)
- **Top Global Matches:** file_cluster_12: 7.757, file_cluster_11: 8.247, file_cluster_15: 8.384
- **Magnitude:** 255.76 | **LOC:** 394 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.1%), Complexity Load (formerly Cognitive Load) (37.6%)
- **Documentation Coverage:** 62.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_py39_arguments` **(Defensive Guards)** (Impact: 7.0)
  * `test_run_process` **(Defensive Guards)** (Impact: 4.5)
  * `test_exceptions_after_subprocess_closes_standard_streams` **(I/O & Config Routines)** (Impact: 4.0)
  * `test_open_process_connect_to_file` **(Defensive Guards)** (Impact: 3.0)
  * `test_run_process_connect_to_file` **(Defensive Guards)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 165
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 55`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 7`, Test Assertions `test: 45`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, anyio, anyio.streams.buffered, collections.abc, os, pathlib, platform, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/tests/test_debugging.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.833)
- **Top Global Matches:** file_cluster_5: 7.833, file_cluster_12: 9.196, file_cluster_7: 9.612
- **Magnitude:** 234.3 | **LOC:** 161 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (62.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.0%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_main_task_name` **(Defensive Guards)** (Impact: 9.8)
  * `test_get_running_tasks` **(Defensive Guards)** (Impact: 4.3)
  * `test_wait_generator_based_task_blocked` **(Type Conversions)** (Impact: 2.4)
  * `test_non_main_task_name` **(Annotated & Test Methods)** (Impact: 2.2)
  * `inspect` **(Callbacks & Closures)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 163
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 21`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Test Assertions `test: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` .conftest, __future__, anyio, anyio.abc, asyncio, collections.abc, gc, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `anyio-4.13.0/tests/test_contextmanagers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.557)
- **Top Global Matches:** file_cluster_12: 7.557, file_cluster_5: 8.682, file_cluster_7: 8.906
- **Magnitude:** 203.24 | **LOC:** 255 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.468; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.3%), Guard Balance (formerly Safety Score) (40.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_call_superclass_method` **(Defensive Guards)** (Impact: 4.3)
  * `test_call_superclass_method` **(Defensive Guards)** (Impact: 4.3)
  * `test_exception` **(Defensive Guards)** (Impact: 4.0)
  * `test_exception` **(Defensive Guards)** (Impact: 4.0)
  * `__contextmanager__` **(Defensive Guards)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 60
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 22`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Test Assertions `test: 33`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, anyio, collections.abc, contextlib, pytest, sys, typing, typing_extensions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `anyio-4.13.0/src/anyio/__init__.py` (PYTHON) | Magnitude: 9.52 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 253), Imports & Includes (import: 84), Space Indentation (indent_spaces: 13), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `anyio-4.13.0/.github/workflows/test.yml` (YAML) | Magnitude: 20.66 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 160), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 14), Imports & Includes (import: 11)
- `anyio-4.13.0/.github/workflows/test-downstream.yml` (YAML) | Magnitude: 19.44 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 17), Function Declarations (func_start: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `anyio-4.13.0/src/anyio/to_process.py` (PYTHON) | Magnitude: 269.12 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 163), Structural Keywords (return/def/void/export) (structural_boundaries: 71), State Mutation (state_mutation: 53), Variable Declarations (core_var_decl: 48)
- `anyio-4.13.0/src/anyio/streams/buffered.py` (PYTHON) | Magnitude: 185.98 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 57), State Mutation (state_mutation: 21), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `anyio-4.13.0/tests/streams/test_file.py` (PYTHON) | Magnitude: 146.64 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 94), Space Indentation (indent_spaces: 67), Async & Concurrency (concurrency: 40), Test Assertions (test: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `anyio-4.13.0/tests/test_deprecations.py` (PYTHON) | Magnitude: 3.34 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Test Assertions (test: 3), Imports & Includes (import: 3), Space Indentation (indent_spaces: 3)
- `anyio-4.13.0/tests/streams/test_tls.py` (PYTHON) | Magnitude: 576.54 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 473), Structural Keywords (return/def/void/export) (structural_boundaries: 197), Variable Declarations (core_var_decl: 119), snake_case Names (design_snake_case: 118)
- `anyio-4.13.0/src/anyio/_core/_synchronization.py` (PYTHON) | Magnitude: 444.4 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 392), Structural Keywords (return/def/void/export) (structural_boundaries: 199), Calls & Signatures With Arguments (args: 94), Function Declarations (func_start: 94)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `anyio-4.13.0/src/anyio/abc/_sockets.py` -> **Severity: 3.425** (Bridge: 0.0343 * Flux: 99.8676%)
- `anyio-4.13.0/src/anyio/_core/_eventloop.py` -> **Severity: 3.381** (Bridge: 0.0338 * Flux: 99.9968%)
- `anyio-4.13.0/src/anyio/_backends/_asyncio.py` -> **Severity: 3.236** (Bridge: 0.0324 * Flux: 99.9995%)
- `anyio-4.13.0/src/anyio/abc/__init__.py` -> **Severity: 2.958** (Bridge: 0.0606 * Flux: 48.8237%)
- `anyio-4.13.0/src/anyio/_core/_sockets.py` -> **Severity: 2.53** (Bridge: 0.0253 * Flux: 99.9998%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `anyio-4.13.0/src/anyio/_core/_eventloop.py` -> **Severity: 27.898** (Embedded: 0.4266 * Error Risk: 65.3982%)
- `anyio-4.13.0/src/anyio/_core/_testing.py` -> **Severity: 27.531** (Embedded: 0.3441 * Error Risk: 80.0%)
- `anyio-4.13.0/src/anyio/abc/_tasks.py` -> **Severity: 23.692** (Embedded: 0.3385 * Error Risk: 70.0%)
- `anyio-4.13.0/src/anyio/_core/_tasks.py` -> **Severity: 23.308** (Embedded: 0.4266 * Error Risk: 54.6378%)
- `anyio-4.13.0/src/anyio/_core/_exceptions.py` -> **Severity: 23.262** (Embedded: 0.384 * Error Risk: 60.5785%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `anyio-4.13.0/src/anyio/_core/_exceptions.py` -> **Severity: 5487.8** (Blast Radius: 54.878 * Doc Risk: 100.0%)
- `anyio-4.13.0/src/anyio/_core/_eventloop.py` -> **Severity: 4748.118** (Blast Radius: 102.876 * Doc Risk: 46.1538%)
- `anyio-4.13.0/src/anyio/abc/_tasks.py` -> **Severity: 4420.859** (Blast Radius: 61.892 * Doc Risk: 71.4286%)
- `anyio-4.13.0/src/anyio/_core/_tasks.py` -> **Severity: 4305.533** (Blast Radius: 88.981 * Doc Risk: 48.3871%)
- `anyio-4.13.0/src/anyio/abc/_eventloop.py` -> **Severity: 4220.048** (Blast Radius: 50.857 * Doc Risk: 82.9787%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5899 call pairs -- scoped 50.1%, unique 0.0%, ambiguous 10.4%, external 39.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 5899 | 50.1% | 0.0% | 10.4% | 39.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 68 source files by call graph, 0 headers by include count, 18 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `anyio-4.13.0/src/anyio/_core/_eventloop.py` | 23 (+3 possible) | 95 | 186 |
| `anyio-4.13.0/src/anyio/_core/_fileio.py` | 18 (+3 possible) | 156 | 62 |
| `anyio-4.13.0/src/anyio/_core/_tasks.py` | 12 (+10 possible) | 40 | 0 |
| `anyio-4.13.0/src/anyio/lowlevel.py` | 12 (+8 possible) | 35 | 44 |
| `anyio-4.13.0/src/anyio/_core/_typedattr.py` | 7 | 45 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 28 | 28 | 0 |
| typing_extensions | 15 | 15 | 0 |
| exceptiongroup | 9 | 9 | 0 |
| _pytest | 8 | 16 | 0 |
| _typeshed | 8 | 8 | 0 |
| _interpreters | 2 | 2 | 0 |
| trustme | 2 | 2 | 0 |
| uvloop | 2 | 2 | 0 |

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
