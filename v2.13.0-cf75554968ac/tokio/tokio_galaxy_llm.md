# ARCHITECTURAL_BRIEF: tokio
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/tokio-rs/tokio` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 801 analyzed artifact(s), 94915 LOC.
- **Load-bearing artifact:** `tokio-test/src/lib.rs` -- 102 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tokio/src/io/mod.rs` -- pulls in 78 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tokio/tests/async_send_sync.rs` at magnitude 1105.26 (structural weight, not risk).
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
| Total Artifacts | 843 |
| Analyzed Artifacts (Scanned) | 801 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 42 |
| Total LOC | 94915 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 95.0% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5611 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2433 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 48.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.8526 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 30 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 768 | 93499 | 95.9% |
| MARKDOWN | 22 | 0 | 2.7% |
| YAML | 10 | 1368 | 1.2% |
| JSON | 1 | 48 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 801 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Generic / Templated Code Files 24%, Declarative / Non-Code 17%, Encapsulated Accessors Files 14%, Large Core Modules (3) 12%, State Mutators Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 779 | 97.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 22 | 2.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 42*

**Composition by Extension & Reason:**
- `.toml`: 13x Unsupported Format (.toml), 5x Excluded (Unsupported Extension: '.toml')
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 7x Excluded (ignored directory: docs)
- `.stderr`: 6x Excluded (Unsupported Extension: '.stderr')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.dic`: 1x Excluded (Unsupported Extension: '.dic')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.1 | 7.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.9 | 35.5 | 47.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 7.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 82.8 | 22.1 | 20.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 51.0 | 53.3 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 15.2 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 6.5 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.6 | 85.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 877 | 219 | 4 | `tokio/src/net/udp.rs` |
| cleanup | 768 | 183 | 2 | `tokio/tests/sync_mpsc.rs` |
| guards | 3235 | 478 | 12 | `tokio/src/runtime/scheduler/multi_thread/worker.rs` |
| danger | 3682 | 368 | 12 | `tokio/tests/io_async_fd.rs` |
| concurrency | 11187 | 604 | 33 | `tokio/tests/async_send_sync.rs` |
| connectivity | 5327 | 555 | 20 | `tokio/src/net/windows/named_pipe.rs` |
| io | 1000 | 241 | 3 | `tokio/tests/async_send_sync.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 169 | 42 | 0 | `tokio/tests/sync_mpsc.rs` |
| time | 663 | 118 | 2 | `tokio-util/tests/time_delay_queue.rs` |
| serialization | 1 | 1 | 0 | `examples/tinyhttp.rs` |
| regex | 0 | 0 | 0 | - |
| events | 525 | 83 | 1 | `tokio/tests/async_send_sync.rs` |
| tests | 5719 | 401 | 17 | `tokio/tests/sync_mpsc.rs` |
| docs | 49226 | 470 | 135 | `tokio/src/net/windows/named_pipe.rs` |
| debt | 582 | 163 | 2 | `tokio/src/net/windows/named_pipe.rs` |
| mutation | 14380 | 664 | 50 | `tokio/tests/macros_select.rs` |
| dead_code | 1588 | 255 | 6 | `tokio/tests/sync_mpsc.rs` |
| credential | 0 | 0 | 0 | - |
| threat | 42 | 3 | 0 | `tokio-util/tests/length_delimited.rs` |
| ml_ai | 40 | 18 | 0 | `tokio/src/runtime/scheduler/multi_thread/stats.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tokio/tests/async_send_sync.rs` (Hits: 113)
- `tokio/tests/udp.rs` (Hits: 43)
- `tokio/tests/net_unix_pipe.rs` (Hits: 40)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`tokio-test/src/lib.rs`) — 102 inbound connections
2. **builder.rs** (`tokio/src/runtime/builder.rs`) — 91 inbound connections
3. **spawn.rs** (`tokio/src/task/spawn.rs`) — 86 inbound connections
4. **async_read.rs** (`tokio/src/io/async_read.rs`) — 70 inbound connections
5. **async_write.rs** (`tokio/src/io/async_write.rs`) — 69 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **mod.rs** (`tokio/src/io/mod.rs`) — 78 outbound dependencies
2. **mod.rs** (`tokio/src/io/util/mod.rs`) — 62 outbound dependencies
3. **mod.rs** (`tokio/src/fs/mod.rs`) — 57 outbound dependencies
4. **mod.rs** (`tokio/src/runtime/mod.rs`) — 57 outbound dependencies
5. **mod.rs** (`tokio/src/loom/std/mod.rs`) — 56 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `test_combination` **(Many-Argument Workhorses)** (@ `tokio/src/runtime/tests/task_combinations.rs`) -> Impact: **174.8** | LOC: 333
- `poll_acquire` **(Many-Argument Workhorses)** (@ `tokio/src/sync/batch_semaphore.rs`) -> Impact: **55.3** | LOC: 126
- `poll_notified` **(Many-Argument Workhorses)** (@ `tokio/src/sync/notify.rs`) -> Impact: **54.2** | LOC: 217
- `test_named_pipe_multi_client_ready` **(I/O & Config Routines)** (@ `tokio/tests/net_named_pipe.rs`) -> Impact: **52.9** | LOC: 178
- `fmt` **(Compute Cores)** (@ `tokio/src/io/interest.rs`) -> Impact: **46.2** | LOC: 58
- `windows_main` **(I/O & Config Routines)** (@ `examples/named-pipe-ready.rs`) -> Impact: **43.2** | LOC: 144
- `parse_knobs` **(Many-Argument Workhorses)** (@ `tokio-macros/src/entry.rs`) -> Impact: **39.8** | LOC: 155
- `poll_next_many` **(Many-Argument Workhorses)** (@ `tokio-stream/src/stream_map.rs`) -> Impact: **39.1** | LOC: 66
  * *Intent:* /// Polls to receive multiple items on this `StreamMap`, extending the provided `buffer`. /// /// This method returns: /// * `Poll::Pending` if no ite...
- `poll_copy` **(Many-Argument Workhorses)** (@ `tokio/src/io/util/copy.rs`) -> Impact: **38.3** | LOC: 140
- `try_read_write` **(I/O & Config Routines)** (@ `tokio/tests/uds_stream.rs`) -> Impact: **37.3** | LOC: 126

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tokio/tests` | 163 | 13251.9 | 17.86% | 0.0% |
| `tokio-util/tests` | 29 | 2653.68 | 16.78% | 0.0% |
| `tokio/src/sync` | 12 | 2185.02 | 14.42% | 34.23% |
| `tokio/src/io/util` | 37 | 1430.96 | 9.54% | 2.51% |
| `tokio/src/io` | 18 | 1219.92 | 12.24% | 23.12% |
| `tokio/src/runtime/tests` | 11 | 1186.04 | 21.65% | 0.0% |
| `benches` | 17 | 1151.88 | 50.11% | 5.81% |
| `tokio/src/runtime/scheduler/multi_thread` | 11 | 1101.32 | 15.03% | 7.29% |
| `tokio/src/runtime` | 13 | 1095.58 | 8.04% | 8.44% |
| `tokio/src/runtime/task` | 11 | 1078.16 | 8.81% | 15.37% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `tokio-util/src/task/abort_on_drop.rs` -> **100.0%** Exposure
- `tokio/src/io/async_write.rs` -> **100.0%** Exposure
- `tokio/src/net/unix/split.rs` -> **100.0%** Exposure
- `tokio/src/net/windows/named_pipe.rs` -> **100.0%** Exposure
- `tokio/src/signal/windows.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `tokio/src/io/util/buf_writer.rs` -> **100.0%** Exposure
- `tokio/src/io/util/read_line.rs` -> **100.0%** Exposure
- `tokio/src/io/util/read_to_end.rs` -> **100.0%** Exposure
- `tokio/src/runtime/scheduler/util/time_alt.rs` -> **100.0%** Exposure
- `tokio/src/util/idle_notified_set.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tokio/tests/sync_mpsc.rs` -> **89** Orphaned Functions | **0** Duplicates
- `tokio/tests/rt_common.rs` -> **46** Orphaned Functions | **0** Duplicates
- `tokio/src/net/windows/named_pipe.rs` -> **0** Orphaned Functions | **44** Duplicates
- `tokio/src/process/mod.rs` -> **32** Orphaned Functions | **5** Duplicates
- `tokio/tests/macros_select.rs` -> **37** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6608` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tokio/tests/async_send_sync.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.299)
- **Top Global Matches:** file_cluster_0: 8.299, file_cluster_13: 11.989, file_cluster_10: 12.608
- **Magnitude:** 1105.26 | **LOC:** 779 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.1%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `as_raw_fd` **(State Mutators)** (Impact: 1.6)
  * `require_send` **(Generic / Templated Code)** (Impact: 1.5)
  * `require_sync` **(Generic / Templated Code)** (Impact: 1.5)
  * `require_unpin` **(Generic / Templated Code)** (Impact: 1.5)
  * `some_item` **(State Mutators)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 113`, Async & Concurrency `concurrency: 1080`, Imports & Includes `import: 22`
* *Defense:* Locks & Synchronization `sync_locks: 28`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` self::*, std::cell::Cell, std::future::Future, std::io::SeekFrom, std::net::SocketAddr, std::pin::Pin, std::rc::Rc, tokio::io::unix::*...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/tests/sync_mpsc.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.024)
- **Top Global Matches:** file_cluster_5: 8.024, file_cluster_12: 9.392, file_cluster_7: 9.492
- **Magnitude:** 691.18 | **LOC:** 1513 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.0%), Guard Balance (formerly Safety Score) (48.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (9.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_reserve_many_full` **(Annotated & Test Methods)** (Impact: 9.1)
  * `drop_all_elements_during_panic` **(Annotated & Test Methods)** (Impact: 5.2)
  * `try_recv_unbounded` **(Annotated & Test Methods)** (Impact: 4.9)
  * `send_recv_many_unbounded` **(Annotated & Test Methods)** (Impact: 4.4)
  * `try_reserve_many_edge_cases` **(Annotated & Test Methods)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 434
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 442`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 9`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 89`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 349`, Imports & Includes `import: 20`
* *Defense:* Test Assertions `test: 292`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` mpsc_stream, futures::future::FutureExt, std::fmt, std::future::Future, std::panic, std::sync::Arc, std::sync::atomic::AtomicUsize, std::sync::atomic::Ordering::Relaxed...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/tests/rt_common.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.773)
- **Top Global Matches:** file_cluster_5: 7.773, file_cluster_7: 8.588, file_cluster_12: 9.123
- **Magnitude:** 671.1 | **LOC:** 1439 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (68.8%), Complexity Load (formerly Cognitive Load) (42.7%)
- **Documentation Coverage:** 95.3125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `yield_defers_until_park_inner` **(Compute Cores)** (Impact: 18.7)
    * *Intent:* /// Implementation of `yield_defers_until_park` test. Returns `true` if the /// test passed.
  * `ping_pong_saturation` **(I/O & Config Routines)** (Impact: 10.1)
    * *Intent:* // Tests that the "next task" scheduler optimization is not able to starve // other tasks.
  * `wake_from_thread_local` **(Callbacks & Closures)** (Impact: 8.1)
  * `spawn_many_from_task` **(Annotated & Test Methods)** (Impact: 6.6)
  * `spawn_many_from_block_on` **(Annotated & Test Methods)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 29 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 411
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 466`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* File & Network I/O `io: 18`, Async & Concurrency `concurrency: 266`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 14`, Test Assertions `test: 82`, Locks & Synchronization `sync_locks: 18`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` std::cell::RefCell, std::future::Future, std::future::poll_fn, std::pin::Pin, std::sync::Arc, std::sync::Barrier, std::sync::atomic::AtomicBool, std::sync::atomic::Ordering...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/tests/macros_select.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.216)
- **Top Global Matches:** file_cluster_12: 7.216, file_cluster_7: 8.499, file_cluster_5: 9.329
- **Magnitude:** 599.32 | **LOC:** 761 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (50.0%), Connectivity (formerly Api Exposure) (2.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `biased_eventually_ready` **(Annotated & Test Methods)** (Impact: 8.8)
  * `join_with_select` **(Annotated & Test Methods)** (Impact: 6.7)
  * `select_streams` **(Annotated & Test Methods)** (Impact: 5.1)
  * `select_is_budget_aware` **(Annotated & Test Methods)** (Impact: 3.2)
  * `deterministic_select_multi_thread` **(Annotated & Test Methods)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 43 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 393
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 50`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 178`, Imports & Includes `import: 18`
* *Defense:* Test Assertions `test: 55`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` futures::future, self::maybe_tokio_test, std::cell::Cell, std::future::poll_fn, std::mem, std::task::Poll::Ready, tokio::runtime::RngSeed, tokio::sync::mpsc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/tests/rt_threaded.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.345)
- **Top Global Matches:** file_cluster_5: 8.345, file_cluster_7: 8.973, file_cluster_12: 9.72
- **Magnitude:** 508.5 | **LOC:** 933 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (72.6%), Complexity Load (formerly Cognitive Load) (44.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.9%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_tuning` **(I/O & Config Routines)** (Impact: 22.7)
    * *Intent:* // Testing the tuning logic is tricky as it is inherently timing based, and more // of a heuristic t...
  * `many_multishot_futures` **(I/O & Config Routines)** (Impact: 13.2)
  * `wake_during_shutdown` **(Generic / Templated Code)** (Impact: 8.1)
    * *Intent:* /// Demonstrates tokio-rs/tokio#3869
  * `blocking` **(Annotated & Test Methods)** (Impact: 7.3)
  * `drop_threadpool_drops_futures` **(Annotated & Test Methods)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Race Conditions:* 32 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 294
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 134`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`, Test Assertions `test: 42`, Locks & Synchronization `sync_locks: 26`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` self::*, std::future::Future, std::future::poll_fn, std::pin::Pin, std::sync::Arc, std::sync::Mutex, std::sync::atomic::AtomicBool, std::sync::atomic::AtomicUsize...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/src/runtime/scheduler/multi_thread/worker.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.614)
- **Top Global Matches:** file_cluster_0: 7.614, file_cluster_12: 8.015, file_cluster_5: 8.47
- **Magnitude:** 489.72 | **LOC:** 1508 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **42**; blast radius 1.585; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.4%), Guard Balance (formerly Safety Score) (52.7%)
- **Documentation Coverage:** 80.8824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `block_in_place` **(Compute Cores)** (Impact: 25.4)
  * `run` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `run_task` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `schedule_local` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `park` **(Defensive Guards)** (Impact: 15.3)
    * *Intent:* /// Parks the worker thread while waiting for tasks to execute. /// /// This function checks if inde...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 172`, Test Assertions `test: 10`, Locks & Synchronization `sync_locks: 20`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.585
  * `Betweenness (structural):` 0.011327 | `Closeness (structural):` 0.197708
  * `Imports (Out-Degree: 37):` metrics, taskdump, taskdump_mock, crate::loom::sync::Arc, crate::loom::sync::Mutex, crate::loom::sync::atomic::AtomicBool, crate::runtime, crate::runtime::Config...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tokio/tests/task_local_set.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.264)
- **Top Global Matches:** file_cluster_5: 8.264, file_cluster_12: 8.802, file_cluster_7: 9.039
- **Magnitude:** 475.32 | **LOC:** 809 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (62.0%), Complexity Load (formerly Cognitive Load) (44.5%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `local_tasks_are_polled_after_tick_inner` **(I/O & Config Routines)** (Impact: 11.1)
  * `complete` **(Compute Cores)** (Impact: 6.1)
  * `with_timeout` **(Generic / Templated Code)** (Impact: 5.2)
    * *Intent:* /// Runs a test function in a separate thread, and panics if the test does not /// complete within t...
  * `run_until_does_not_get_own_budget` **(Annotated & Test Methods)** (Impact: 5.2)
    * *Intent:* // This test compares that, when the task driving `run_until` has already // consumed budget, the `r...
  * `local_tasks_are_polled_after_tick` **(Annotated & Test Methods)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 33 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 333
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Async & Concurrency `concurrency: 168`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 7`, Test Assertions `test: 64`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 26`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` futures::FutureExt, futures::future, futures::future::join_all, futures::future::pending, futures::future::ready, self::*, std::cell::Cell, std::future::Future...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/tests/udp.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 13.1)
- **Top Global Matches:** file_cluster_7: 13.1, file_cluster_12: 14.041, file_cluster_5: 14.178
- **Magnitude:** 431.22 | **LOC:** 725 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (55.5%), Complexity Load (formerly Cognitive Load) (44.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_to_try_peek_from` **(Annotated & Test Methods)** (Impact: 16.9)
  * `try_send_recv` **(I/O & Config Routines)** (Impact: 14.2)
  * `try_recv_buf` **(I/O & Config Routines)** (Impact: 14.2)
  * `try_send_to_recv_from` **(I/O & Config Routines)** (Impact: 14.1)
  * `try_recv_buf_from` **(I/O & Config Routines)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Async & Concurrency (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 169`, Structural Keywords (return/def/void/export) `structural_boundaries: 360`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 43`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 153`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 87`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` std::future::poll_fn, std::io, std::sync::Arc, tokio::io::ReadBuf, tokio::net::UdpSocket, tokio_test::assert_ok
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/tests/task_join_set.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.035)
- **Top Global Matches:** file_cluster_12: 7.035, file_cluster_7: 8.917, file_cluster_5: 9.385
- **Magnitude:** 410.42 | **LOC:** 663 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.2%), Complexity Load (formerly Cognitive Load) (38.4%)
- **Documentation Coverage:** 65.5172% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_with_sleep` **(Annotated & Test Methods)** (Impact: 10.4)
  * `join_set_coop` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* // This ensures that `join_next` works correctly when the coop budget is // exhausted.
  * `spawn_pending_tasks` **(Many-Argument Workhorses)** (Impact: 7.8)
    * *Intent:* // Spawn `N` “pending” tasks that own a `oneshot::Sender`. // When the task is aborted the sender is...
  * `abort_tasks` **(Annotated & Test Methods)** (Impact: 7.7)
  * `try_join_next_with_id` **(Annotated & Test Methods)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 243
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Async & Concurrency `concurrency: 123`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 11`, Test Assertions `test: 78`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` futures::future::FutureExt, futures::future::pending, self::*, self::spawn_local::*, self::spawn_local_on::*, std::panic, tokio::sync::oneshot, tokio::task::JoinSet...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/src/task/join_set.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.677)
- **Top Global Matches:** file_cluster_0: 6.677, file_cluster_10: 10.892, file_cluster_13: 11.039
- **Magnitude:** 382.74 | **LOC:** 852 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **14**; blast radius 0.797; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.6%), Concurrency Surface (formerly Concurrency) (85.0%), Connectivity (formerly Api Exposure) (59.0%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 14.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll_join_next_with_id` **(Defensive Guards)** (Impact: 12.0)
    * *Intent:* /// * `Poll::Pending` if the `JoinSet` is not empty but there is no task whose output is /// availab...
  * `poll_join_next` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* /// This function returns: /// /// * `Poll::Pending` if the `JoinSet` is not empty but there is no t...
  * `try_join_next` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* /// Tries to join one of the tasks in the set that has completed and return its output. /// /// Retu...
  * `try_join_next_with_id` **(Callbacks & Closures)** (Impact: 6.6)
    * *Intent:* /// Tries to join one of the tasks in the set that has completed and return its output, /// along wi...
  * `join_all` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* /// /// let mut output = Vec::new(); /// while let Some(res) = set.join_next().await{ /// match res ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 29 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 191
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 465`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.797
  * `Betweenness (structural):` 0.005554 | `Closeness (structural):` 0.16049
  * `Imports (Out-Degree: 10):` crate::runtime::Handle, crate::task::AbortHandle, crate::task::Id, crate::task::JoinError, crate::task::JoinHandle, crate::task::LocalSet, crate::task::unconstrained, crate::util::IdleNotifiedSet...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `tokio-util/src/time/delay_queue.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.238)
- **Top Global Matches:** file_cluster_0: 6.238, file_cluster_16: 9.078, file_cluster_15: 9.189
- **Magnitude:** 381.76 | **LOC:** 1355 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **24**; blast radius 0.526; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (45.5%), Connectivity (formerly Api Exposure) (44.8%), Complexity Load (formerly Cognitive Load) (27.8%)
- **Documentation Coverage:** 47.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insert_at` **(Many-Argument Workhorses)** (Impact: 16.1)
    * *Intent:* /// let key = delay_queue.insert_at( /// "foo", Instant::now() + Duration::from_secs(5)); /// /// //...
  * `remove` **(Defensive Guards)** (Impact: 13.9)
  * `poll_idx` **(Defensive Guards)** (Impact: 13.8)
    * *Intent:* /// Polls the queue, returning the index of the next slot in the slab that /// should be returned. /...
  * `remove` **(Defensive Guards)** (Impact: 10.1)
    * *Intent:* /// ```rust /// use tokio_util::time::DelayQueue; /// use std::time::Duration; /// /// # #[tokio::ma...
  * `compact` **(Stateful Encapsulated Methods)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 35 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 628`, Test Assertions `test: 11`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.526
  * `Betweenness (structural):` 0.000624 | `Closeness (structural):` 0.004
  * `Imports (Out-Degree: 6):` core::ops::Index, core::ops::IndexMut, crate::time::wheel, crate::time::wheel::Stack, crate::time::wheel::Wheel, self::wheel::InsertError, self::wheel::Stack, slab::Slab...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tokio-util/tests/task_join_map.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.164)
- **Top Global Matches:** file_cluster_12: 7.164, file_cluster_7: 8.507, file_cluster_5: 8.576
- **Magnitude:** 376.34 | **LOC:** 672 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (38.2%)
- **Documentation Coverage:** 63.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_with_sleep` **(Annotated & Test Methods)** (Impact: 10.6)
  * `join_map_coop` **(I/O & Config Routines)** (Impact: 8.1)
    * *Intent:* // This ensures that `join_next` works correctly when the coop budget is // exhausted.
  * `abort_by_key` **(Annotated & Test Methods)** (Impact: 7.8)
  * `spawn_pending_tasks` **(Many-Argument Workhorses)** (Impact: 7.7)
    * *Intent:* // Spawn `N` “pending” tasks that own a `oneshot::Sender`. // When the task is aborted the sender is...
  * `abort_all` **(Annotated & Test Methods)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 12 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 221
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Async & Concurrency `concurrency: 131`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 12`, Test Assertions `test: 99`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` futures::future::FutureExt, futures::future::pending, self::*, self::spawn_local::*, self::spawn_local_on::*, std::collections::HashSet, std::panic::AssertUnwindSafe, tokio::sync::oneshot...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/src/net/windows/named_pipe.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.757)
- **Top Global Matches:** file_cluster_0: 6.757, file_cluster_15: 9.554, file_cluster_10: 10.073
- **Magnitude:** 345.54 | **LOC:** 2700 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **29**; blast radius 1.345; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (78.7%), Concurrency Surface (formerly Concurrency) (60.2%)
- **Documentation Coverage:** 12.605% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_with_security_attributes_raw` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* /// has not [enabled I/O], or if any OS-specific I/O errors occur. /// /// [Tokio Runtime]: crate::r...
  * `open_with_security_attributes_raw` **(Many-Argument Workhorses)** (Impact: 14.6)
    * *Intent:* /// /// This is the same as [`open`] except that it supports providing the raw /// pointer to a stru...
  * `named_pipe_info` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* /// Internal function to get the info out of a raw named pipe.
  * `connect` **(Callbacks & Closures)** (Impact: 4.8)
    * *Intent:* /// ```no_run /// use tokio::net::windows::named_pipe::ServerOptions; /// /// const PIPE_NAME: &str ...
  * `try_read_buf` **(Type Conversions)** (Impact: 4.4)
    * *Intent:* /// println!("read {} bytes", n); /// } /// Err(ref e) if e.kind() == io::ErrorKind::WouldBlock => {...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 29`, Duplicated Logic `duplicate_logic: 44`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 69`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 2000`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.345
  * `Betweenness (structural):` 0.001527 | `Closeness (structural):` 0.087131
  * `Imports (Out-Degree: 7):` bytes::BufMut, crate::io::AsyncRead, crate::io::AsyncWrite, crate::io::Interest, crate::io::PollEvented, crate::io::ReadBuf, crate::io::Ready, crate::os::windows::ffi::OsStrExt...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `tokio/tests/io_async_fd.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.009)
- **Top Global Matches:** file_cluster_5: 8.009, file_cluster_7: 8.94, file_cluster_12: 10.347
- **Magnitude:** 344.62 | **LOC:** 959 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **31**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (43.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drain` **(Compute Cores)** (Impact: 7.5)
  * `await_error_readiness_invalid_address` **(I/O & Config Routines)** (Impact: 6.5)
  * `send_oob_data` **(Type Conversions)** (Impact: 6.0)
  * `poll_fns` **(Callbacks & Closures)** (Impact: 5.8)
  * `configure_timestamping_socket` **(Type Conversions)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 15
* *Async & Concurrency (weighted view):* 161
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 80`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 11`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 46`, Locks & Synchronization `sync_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` futures::poll, nix::fcntl::F_GETFL, nix::fcntl::F_SETFL, nix::fcntl::OFlag, nix::sys::socket, nix::sys::socket::AddressFamily, nix::sys::socket::SockFlag, nix::sys::socket::SockType...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio-util/tests/time_delay_queue.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.78)
- **Top Global Matches:** file_cluster_13: 6.78, file_cluster_10: 8.451, file_cluster_2: 8.838
- **Magnitude:** 339.74 | **LOC:** 900 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.3%), Complexity Load (formerly Cognitive Load) (41.3%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multi_delay_at_start` **(Annotated & Test Methods)** (Impact: 8.1)
  * `compact_change_deadline` **(I/O & Config Routines)** (Impact: 6.6)
  * `compact_remove_remapped_keys` **(Annotated & Test Methods)** (Impact: 4.0)
  * `insert_after_ready_poll` **(Annotated & Test Methods)** (Impact: 3.6)
  * `multi_immediate_delays` **(Annotated & Test Methods)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 9 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 193
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 34`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Async & Concurrency `concurrency: 113`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 9`, Test Assertions `test: 117`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` futures::StreamExt, tokio::time, tokio::time::Duration, tokio::time::Instant, tokio::time::sleep, tokio::time::sleep_until, tokio_test::assert_pending, tokio_test::assert_ready...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/src/fs/file.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.684)
- **Top Global Matches:** file_cluster_0: 7.684, file_cluster_5: 8.18, file_cluster_12: 8.285
- **Magnitude:** 334.94 | **LOC:** 996 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **38**; blast radius 2.032; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.0%), Mutation Surface (formerly State Flux) (93.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.9%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll_write` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `poll_write_vectored` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `poll_read` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `set_len` **(Compute Cores)** (Impact: 17.7)
    * *Intent:* /// use tokio::io::AsyncWriteExt; /// /// # async fn dox() -> std::io::Result<()> { /// let mut file...
  * `poll_complete` **(Compute Cores)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 18 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 26`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 390`, Test Assertions `test: 9`, Locks & Synchronization `sync_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.032
  * `Betweenness (structural):` 0.090835 | `Closeness (structural):` 0.161016
  * `Imports (Out-Degree: 14):` tests, crate::blocking::JoinHandle, crate::blocking::spawn_blocking, crate::blocking::spawn_mandatory_blocking, crate::fs::OpenOptions, crate::fs::asyncify, crate::io::AsyncRead, crate::io::AsyncSeek...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `tokio-util/tests/task_join_queue.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.332)
- **Top Global Matches:** file_cluster_12: 7.332, file_cluster_7: 8.233, file_cluster_5: 9.206
- **Magnitude:** 329.44 | **LOC:** 380 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.1%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_join_queue_with_manual_abort` **(Annotated & Test Methods)** (Impact: 8.0)
  * `test_join_queue_abort_all` **(Annotated & Test Methods)** (Impact: 7.5)
  * `test_join_queue_try_join_next_with_id_disabled_coop` **(Annotated & Test Methods)** (Impact: 6.3)
  * `test_join_queue_join_next_with_id` **(Annotated & Test Methods)** (Impact: 5.8)
  * `test_join_queue_try_join_next_disabled_coop` **(Annotated & Test Methods)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 214
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Async & Concurrency `concurrency: 74`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 55`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` tokio::sync::oneshot, tokio::task::yield_now, tokio::time::Duration, tokio_test::assert_pending, tokio_test::assert_ready, tokio_test::task, tokio_util::task::JoinQueue
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio-stream/tests/stream_stream_map.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.993)
- **Top Global Matches:** file_cluster_10: 7.993, file_cluster_13: 8.134, file_cluster_0: 8.491
- **Magnitude:** 326.38 | **LOC:** 564 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (45.9%), Connectivity (formerly Api Exposure) (1.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll_next_many_correctly_loops_around` **(Callbacks & Closures)** (Impact: 4.1)
  * `next_many_correctly_loops_around` **(Callbacks & Closures)** (Impact: 4.1)
  * `multiple_entries` **(Annotated & Test Methods)** (Impact: 3.9)
  * `single_entry` **(Annotated & Test Methods)** (Impact: 2.9)
  * `one_ready_many_none` **(Annotated & Test Methods)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 188
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 64`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 53`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 116`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` mpsc, futures::stream::iter, std::future::Future, std::future::poll_fn, std::pin::Pin, std::pin::pin, std::task::Poll, support::mpsc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tokio/src/runtime/builder.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.341)
- **Top Global Matches:** file_cluster_0: 6.341, file_cluster_13: 8.637, file_cluster_15: 9.328
- **Magnitude:** 320.2 | **LOC:** 1847 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **91** in-repo importer(s); it depends on **26**; blast radius 9.311; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.0%), Connectivity (formerly Api Exposure) (49.0%), Mutation Surface (formerly State Flux) (48.0%)
- **Documentation Coverage:** 8.642% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_current_thread_runtime_components` **(Compute Cores)** (Impact: 6.2)
  * `unhandled_panic` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* /// rt.spawn(async { panic!("boom"); }); /// rt.spawn(async { /// // This task never completes. /// ...
  * `build_threaded_runtime` **(Compute Cores)** (Impact: 5.4)
  * `metrics_poll_count_histogram_builder` **(Generic / Templated Code)** (Impact: 4.6)
  * `build_local` **(Generic / Templated Code)** (Impact: 4.0)
    * *Intent:* /// /// # Examples /// /// ``` /// use tokio::runtime::{Builder, LocalOptions}; /// /// let rt = Bui...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 112
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1205`, Test Assertions `test: 6`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.311
  * `Betweenness (structural):` 0.052184 | `Closeness (structural):` 0.268042
  * `Imports (Out-Degree: 17):` crate::loom::sys::num_cpus, crate::runtime::Callback, crate::runtime::Config, crate::runtime::HistogramBuilder, crate::runtime::LocalOptions, crate::runtime::LocalRuntime, crate::runtime::Runtime, crate::runtime::TaskCallback...
  * `Imported By (In-Degree: 91):` (Excluded from Brief to save tokens)

### `tokio-macros/src/entry.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.944)
- **Top Global Matches:** file_cluster_4: 7.944, file_cluster_0: 8.01, file_cluster_15: 8.691
- **Magnitude:** 316.9 | **LOC:** 782 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 1.245; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (61.3%), Guard Balance (formerly Safety Score) (51.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.2%)
- **Documentation Coverage:** 89.6552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_knobs` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `build_config` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `parse` **(Compute Cores)** (Impact: 17.9)
  * `is_test_attribute` **(Callbacks & Closures)** (Impact: 13.9)
    * *Intent:* // Check whether given attribute is a test attribute of forms: // * `#[test]` // * `#[core::prelude:...
  * `build` **(Compute Cores)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 17`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 5`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.245
  * `Betweenness (structural):` 0.001355 | `Closeness (structural):` 0.096874
  * `Imports (Out-Degree: 1):` RuntimeFlavor, proc_macro2::Span, proc_macro2::TokenStream, proc_macro2::TokenTree, quote::ToTokens, quote::quote, quote::quote_spanned, syn::Attribute...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tokio/src/sync/broadcast.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_0: 6.669, file_cluster_15: 10.037, file_cluster_13: 10.513
- **Magnitude:** 315.48 | **LOC:** 1760 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **30**; blast radius 1.335; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.3%), Connectivity (formerly Api Exposure) (59.8%), Debt Markers (formerly Tech Debt) (48.1%), Guard Balance (formerly Safety Score) (41.5%)
- **Documentation Coverage:** 30.7692% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recv_ref` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* /// Locks the next value if there is one.
  * `notify_rx` **(Many-Argument Workhorses)** (Impact: 13.5)
  * `drop` **(Compute Cores)** (Impact: 8.4)
  * `upgrade` **(Compute Cores)** (Impact: 6.9)
    * *Intent:* /// Tries to convert a `WeakSender` into a [`Sender`]. /// /// This will return `Some` if there are ...
  * `len` **(Type Conversions)** (Impact: 6.6)
    * *Intent:* /// tx.send(30).unwrap(); /// /// assert_eq!(tx.len(), 3); /// /// rx1.recv().await.unwrap(); /// //...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 34`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 859`, Test Assertions `test: 15`, Locks & Synchronization `sync_locks: 25`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.335
  * `Betweenness (structural):` 0.002449 | `Closeness (structural):` 0.155294
  * `Imports (Out-Degree: 9):` crate::loom::cell::UnsafeCell, crate::loom::sync::Arc, crate::loom::sync::Mutex, crate::loom::sync::MutexGuard, crate::loom::sync::atomic::AtomicBool, crate::loom::sync::atomic::AtomicUsize, crate::task::coop::cooperative, crate::util::WakeList...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `tokio/src/runtime/scheduler/current_thread/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.29)
- **Top Global Matches:** file_cluster_0: 7.29, file_cluster_5: 7.896, file_cluster_12: 8.775
- **Magnitude:** 309.28 | **LOC:** 878 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **47**; blast radius 1.598; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.1%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (66.4%), Guard Balance (formerly Safety Score) (52.0%)
- **Documentation Coverage:** 77.4194% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `block_on` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `block_on` **(Stateful Encapsulated Methods)** (Impact: 16.1)
  * `dump` **(Stateful Encapsulated Methods)** (Impact: 10.9)
    * *Intent:* /// Capture a snapshot of this runtime's state.
  * `shutdown` **(Stateful Encapsulated Methods)** (Impact: 10.2)
  * `park` **(Defensive Guards)** (Impact: 9.4)
    * *Intent:* /// Blocks the current thread until an event is received by the driver, /// including I/O events, ti...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 60`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.598
  * `Betweenness (structural):` 0.008292 | `Closeness (structural):` 0.228579
  * `Imports (Out-Degree: 24):` crate::loom::sync::Arc, crate::loom::sync::atomic::AtomicBool, crate::runtime::Config, crate::runtime::MetricsBatch, crate::runtime::SchedulerMetrics, crate::runtime::TaskHooks, crate::runtime::TaskMeta, crate::runtime::UnhandledPanic...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tokio/src/net/udp.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.6)
- **Top Global Matches:** file_cluster_0: 6.6, file_cluster_10: 8.678, file_cluster_13: 9.361
- **Magnitude:** 307.56 | **LOC:** 2334 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **27**; blast radius 1.41; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (90.1%), Connectivity (formerly Api Exposure) (65.6%), Guard Balance (formerly Safety Score) (26.4%), Mutation Surface (formerly State Flux) (15.0%)
- **Documentation Coverage:** 8.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* /// # #[tokio::main] /// # async fn main() -> io::Result<()> { /// let sock = UdpSocket::bind("0.0.0...
  * `bind` **(Generic / Templated Code)** (Impact: 6.6)
    * *Intent:* /// /// ```no_run /// use tokio::net::UdpSocket; /// use std::io; /// /// #[tokio::main] /// async f...
  * `send_to` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* /// ```no_run /// use tokio::net::UdpSocket; /// use std::io; /// /// #[tokio::main] /// async fn ma...
  * `poll_recv_from` **(Generic / Templated Code)** (Impact: 5.1)
    * *Intent:* /// * `Poll::Ready(Err(e))` if an error is encountered. /// /// # Errors /// /// This function may e...
  * `poll_peek_from` **(Generic / Templated Code)** (Impact: 5.1)
    * *Intent:* /// # Return value /// /// The function returns: /// /// * `Poll::Pending` if the socket is not read...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1604`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.41
  * `Betweenness (structural):` 0.003201 | `Closeness (structural):` 0.097611
  * `Imports (Out-Degree: 7):` bytes::BufMut, crate::io::Interest, crate::io::PollEvented, crate::io::ReadBuf, crate::io::Ready, crate::net::ToSocketAddrs, crate::net::to_socket_addrs, crate::os::windows::io::AsRawSocket...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `tokio/src/sync/notify.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.001)
- **Top Global Matches:** file_cluster_0: 7.001, file_cluster_15: 9.54, file_cluster_12: 9.942
- **Magnitude:** 307.28 | **LOC:** 1410 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **22**; blast radius 2.037; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Debt Markers (formerly Tech Debt) (70.4%), Guard Balance (formerly Safety Score) (49.0%), Connectivity (formerly Api Exposure) (42.4%)
- **Documentation Coverage:** 48.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll_notified` **(Many-Argument Workhorses)** (Impact: 54.2)
  * `inner_notify_waiters` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `notify_locked` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `drop_notified` **(Compute Cores)** (Impact: 10.7)
  * `notify_with_strategy` **(Defensive Guards)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 42`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 528`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 13`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.037
  * `Betweenness (structural):` 0.006479 | `Closeness (structural):` 0.204919
  * `Imports (Out-Degree: 6):` crate::loom::cell::UnsafeCell, crate::loom::sync::Mutex, crate::loom::sync::atomic::AtomicUsize, crate::util::WakeList, crate::util::linked_list, crate::util::linked_list::GuardedLinkedList, crate::util::linked_list::LinkedList, std::future::Future...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `tokio/src/runtime/tests/loom_multi_thread.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.449)
- **Top Global Matches:** file_cluster_0: 7.449, file_cluster_13: 8.787, file_cluster_10: 8.833
- **Magnitude:** 288.8 | **LOC:** 462 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 0.358; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.5%), Connectivity (formerly Api Exposure) (42.9%), Complexity Load (formerly Cognitive Load) (40.1%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gated2` **(Compute Cores)** (Impact: 10.3)
  * `blocking_and_regular_inner` **(Callbacks & Closures)** (Impact: 7.5)
  * `multi_gated` **(I/O & Config Routines)** (Impact: 5.5)
  * `pool_multi_notify` **(Annotated & Test Methods)** (Impact: 4.7)
  * `pool_multi_spawn` **(Annotated & Test Methods)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 169
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 64`, Imports & Includes `import: 21`
* *Defense:* Documentation Blocks `doc: 7`, Test Assertions `test: 13`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.358
  * `Betweenness (structural):` 0.002905 | `Closeness (structural):` 0.166656
  * `Imports (Out-Degree: 14):` queue, shutdown, yield_now, crate::runtime, crate::runtime::Runtime, crate::runtime::tests::loom_oneshot, crate::spawn, crate::sync::oneshot...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tokio/src/runtime/scheduler/defer.rs` (RUST) | Magnitude: 34.08 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), State Mutation (state_mutation: 6)
- `tokio/src/runtime/metrics/scheduler.rs` (RUST) | Magnitude: 10.92 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Documentation Blocks (doc: 10), Public / Exported Surface (api: 6), Private Scope (private/static/_name) (encapsulation: 6)
- `tokio/src/runtime/time/wheel/level.rs` (RUST) | Magnitude: 59.74 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Documentation Blocks (doc: 19), Calls & Signatures With Arguments (args: 13)
- `tokio/src/io/ready.rs` (RUST) | Magnitude: 132.46 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 137), Documentation Blocks (doc: 106), Bitwise Operations (bitwise_ops: 32), Public / Exported Surface (api: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `examples/proxy.rs` (RUST) | Magnitude: 14.12 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Documentation Blocks (doc: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Async & Concurrency (concurrency: 7)
- `tokio-stream/tests/stream_stream_map.rs` (RUST) | Magnitude: 326.38 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 317), Structural Keywords (return/def/void/export) (structural_boundaries: 166), Test Assertions (test: 116), State Mutation (state_mutation: 64)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tokio/tests/macros_test.rs` (RUST) | Magnitude: 69.04 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Async & Concurrency (concurrency: 29), Decorators, Annotations & Attributes (decorators: 24), Calls & Signatures With Arguments (args: 20)
- `tokio/src/runtime/io/driver/uring.rs` (RUST) | Magnitude: 117.88 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Branches & Conditionals (branch: 29), Documentation Blocks (doc: 29)
- `tokio/src/runtime/scheduler/multi_thread/park.rs` (RUST) | Magnitude: 114.48 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Branches & Conditionals (branch: 24), Documentation Blocks (doc: 22)
- `tokio/tests/rt_handle.rs` (RUST) | Magnitude: 28.2 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 29)
- `tokio/tests/io_read_to_end.rs` (RUST) | Magnitude: 48.0 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tokio/tests/io_read_buf.rs` (RUST) | Magnitude: 15.3 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Test Assertions (test: 25), Variable Declarations (core_var_decl: 11)
- `tokio/src/runtime/metrics/io.rs` (RUST) | Magnitude: 12.5 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 7), Private Scope (private/static/_name) (encapsulation: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `tokio/src/util/metric_atomics.rs` (RUST) | Magnitude: 42.26 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Public / Exported Surface (api: 14), Private Scope (private/static/_name) (encapsulation: 14), Calls & Signatures With Arguments (args: 12)
- `tokio/src/util/error.rs` (RUST) | Magnitude: 16.64 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Documentation Blocks (doc: 5), Public / Exported Surface (api: 3), Global State (globals: 3), Immutability (const/readonly/final) (immutability_locks: 3)
- `tokio/src/runtime/time_alt/cancellation_queue/tests.rs` (RUST) | Magnitude: 45.16 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 12), Decorators, Annotations & Attributes (decorators: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `tokio/tests/fs_remove_dir_all.rs` (RUST) | Magnitude: 10.62 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Async & Concurrency (concurrency: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `tokio/src/util/rand.rs` (RUST) | Magnitude: 28.76 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Documentation Blocks (doc: 14), Bitwise Operations (bitwise_ops: 9)
- `tokio/src/runtime/scheduler/mod.rs` (RUST) | Magnitude: 145.2 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 257), Public / Exported Surface (api: 42), Private Scope (private/static/_name) (encapsulation: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tokio/src/macros/pin.rs` (RUST) | Magnitude: 15.36 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 123), Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Decorators, Annotations & Attributes (decorators: 2)
- `tokio-util/src/tracing.rs` (RUST) | Magnitude: 13.12 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Decorators, Annotations & Attributes (decorators: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Preprocessor Directives & Macros (macros: 1)
- `tokio/src/sync/tests/mod.rs` (RUST) | Magnitude: 15.34 | Delta: **0.169** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tokio/src/macros/loom.rs` (RUST) | Magnitude: 14.16 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Decorators, Annotations & Attributes (decorators: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Preprocessor Directives & Macros (macros: 1)
- `tokio/src/net/tcp/mod.rs` (RUST) | Magnitude: 21.2 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 6), Private Scope (private/static/_name) (encapsulation: 4), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `tokio-macros/src/entry.rs` (RUST) | Magnitude: 316.9 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 594), Structural Keywords (return/def/void/export) (structural_boundaries: 139), Branches & Conditionals (branch: 89), Variable Declarations (core_var_decl: 85)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tokio/src/sync/tests/loom_semaphore_batch.rs` (RUST) | Magnitude: 77.32 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Locks & Synchronization (sync_locks: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Variable Declarations (core_var_decl: 41)
- `tokio/src/time/interval.rs` (RUST) | Magnitude: 58.04 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 454), Space Indentation (indent_spaces: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 21)
- `tokio-test/src/task.rs` (RUST) | Magnitude: 79.76 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Documentation Blocks (doc: 57), Generics & Type Parameters (generics: 37)
- `tokio/tests/sync_mutex.rs` (RUST) | Magnitude: 44.46 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 29)
- `tokio/tests/sync_set_once.rs` (RUST) | Magnitude: 45.06 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Test Assertions (test: 30), Variable Declarations (core_var_decl: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tokio-stream/tests/stream_timeout.rs` (RUST) | Magnitude: 29.42 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Async & Concurrency (concurrency: 16), Variable Declarations (core_var_decl: 9)
- `tokio/tests/tcp_into_split.rs` (RUST) | Magnitude: 53.94 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 24)
- `tests-integration/tests/process_stdio.rs` (RUST) | Magnitude: 84.98 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Variable Declarations (core_var_decl: 48), snake_case Names (design_snake_case: 45)
- `tokio/tests/tcp_into_std.rs` (RUST) | Magnitude: 20.52 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), Space Indentation (indent_spaces: 26), Async & Concurrency (concurrency: 10), Variable Declarations (core_var_decl: 9)
- `tokio/tests/task_abort.rs` (RUST) | Magnitude: 112.32 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Structural Keywords (return/def/void/export) (structural_boundaries: 105), Async & Concurrency (concurrency: 63), Variable Declarations (core_var_decl: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `examples/named-pipe.rs` (RUST) | Magnitude: 28.72 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Async & Concurrency (concurrency: 12), Branches & Conditionals (branch: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `tokio/src/runtime/mod.rs` -> Churn: **91.13%** | Cog Load: 4.4923% | Debt: 85.5459%
- `tokio/src/lib.rs` -> Churn: **77.24%** | Cog Load: 0.0% | Debt: 66.8458%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tokio/tests/sync_mpsc.rs` -> **KR-bluejay** (100.0% isolated ownership) | Magnitude: 691.18
- `tokio/tests/rt_threaded.rs` -> **ADD-SP** (100.0% isolated ownership) | Magnitude: 508.5
- `tokio/tests/udp.rs` -> **Jan Tojnar** (100.0% isolated ownership) | Magnitude: 431.22
- `tokio/src/net/udp.rs` -> **Jan Tojnar** (100.0% isolated ownership) | Magnitude: 307.56
- `tokio/tests/net_unix_pipe.rs` -> **n4n5** (100.0% isolated ownership) | Magnitude: 243.6

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `tokio/src/fs/file.rs` -> **Severity: 8.479** (Bridge: 0.0908 * Flux: 93.3432%)
- `tokio/src/util/idle_notified_set.rs` -> **Severity: 2.542** (Bridge: 0.0254 * Flux: 100.0%)
- `tokio/src/runtime/builder.rs` -> **Severity: 2.505** (Bridge: 0.0522 * Flux: 48.0011%)
- `tokio/src/io/blocking.rs` -> **Severity: 2.232** (Bridge: 0.0224 * Flux: 99.7042%)
- `tokio/src/runtime/task/trace/mod.rs` -> **Severity: 1.913** (Bridge: 0.0196 * Flux: 97.4246%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `tokio/src/runtime/scheduler/mod.rs` -> **Severity: 16.543** (Embedded: 0.2659 * Error Risk: 62.222%)
- `tokio/src/loom/mocked.rs` -> **Severity: 16.299** (Embedded: 0.2939 * Error Risk: 55.4659%)
- `tokio/src/future/try_join.rs` -> **Severity: 15.299** (Embedded: 0.1912 * Error Risk: 80.0%)
- `tokio/src/runtime/park.rs` -> **Severity: 13.914** (Embedded: 0.2246 * Error Risk: 61.9563%)
- `tokio/src/util/trace.rs` -> **Severity: 13.893** (Embedded: 0.2743 * Error Risk: 50.6557%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tokio/src/loom/mocked.rs` -> **Severity: 2297.7** (Blast Radius: 22.977 * Doc Risk: 100.0%)
- `tokio/src/fs/mod.rs` -> **Severity: 1799.9** (Blast Radius: 17.999 * Doc Risk: 100.0%)
- `tokio/src/loom/std/unsafe_cell.rs` -> **Severity: 1795.0** (Blast Radius: 17.95 * Doc Risk: 100.0%)
- `tokio/src/loom/std/mod.rs` -> **Severity: 1463.3** (Blast Radius: 14.633 * Doc Risk: 100.0%)
- `tokio/src/runtime/context.rs` -> **Severity: 998.19** (Blast Radius: 11.091 * Doc Risk: 90.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 451 literal sites + 10 sites through wrappers = 461

- `drop` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `tokio-util/tests/task_join_map.rs`
- `drop` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tokio/tests/join_handle_panic.rs`
- `exhausted` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tokio/src/runtime/thread_id.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 32247 call pairs -- scoped 37.4%, unique 0.0%, ambiguous 17.3%, external 45.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 32247 | 37.4% | 0.0% | 17.3% | 45.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 717 source files by call graph, 0 headers by include count, 84 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tokio/src/runtime/builder.rs` | 68 (+24 possible) | 135 | 104 |
| `tokio/src/io/read_buf.rs` | 51 (+10 possible) | 78 | 61 |
| `tokio-test/src/task.rs` | 34 (+27 possible) | 135 | 112 |
| `tokio-stream/src/stream_ext.rs` | 29 (+82 possible) | 38 | 13 |
| `tokio/src/runtime/time/entry.rs` | 29 (+1 possible) | 47 | 17 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pin_project_lite | 77 | 77 | 0 |
| futures | 69 | 106 | 0 |
| bytes | 57 | 84 | 0 |
| wasm_bindgen_test | 24 | 24 | 0 |
| futures_core | 21 | 21 | 0 |
| criterion | 17 | 73 | 0 |
| tempfile | 17 | 17 | 0 |
| mio | 12 | 16 | 0 |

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
