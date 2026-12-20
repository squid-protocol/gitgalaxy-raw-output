# ARCHITECTURAL_BRIEF: elixir
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/elixir-lang/elixir.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 714 analyzed artifact(s), 241531 LOC.
- **Load-bearing artifact:** `lib/elixir/lib/kernel.ex` -- 250 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/elixir/pages/references/operators.md` -- pulls in 44 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/elixir/lib/module/types/descr.ex` at magnitude 5599.02 (structural weight, not risk).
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
| Total Artifacts | 781 |
| Analyzed Artifacts (Scanned) | 714 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 67 |
| Total LOC | 241531 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 91.4% |
| Dominant Lang | ELIXIR |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4499 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1879 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 17.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.4654 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 44 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ELIXIR | 567 | 228926 | 79.4% |
| MARKDOWN | 62 | 0 | 8.7% |
| ERLANG | 50 | 11787 | 7.0% |
| PLAINTEXT | 20 | 0 | 2.8% |
| SHELL | 4 | 282 | 0.6% |
| BATCH | 4 | 181 | 0.6% |
| YAML | 3 | 66 | 0.4% |
| XML | 2 | 0 | 0.3% |
| MAKEFILE | 1 | 271 | 0.1% |
| POWERSHELL | 1 | 18 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 711 |
| utf-16-be | bom | 1 |
| utf-16-le | bom | 1 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Encapsulated Accessors Files 27%, Data / Markup / Trivial 19%, Large Core Modules (3) 12%, Declarative / Non-Code 11%, Parameter Forwarders Files 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 632 | 88.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 82 | 11.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 67*

**Composition by Extension & Reason:**
- `.yml`: 16x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 185, Signals: 0)
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Unsupported Format (.undeterminable), 1x Excluded (Binary Format Detected)
- `.txt`: 3x Excluded (ignored directory: LICENSES), 1x Excluded (Lexical Monotony: High structural repetition detected in 5217 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 3232 LOC)
- `.app`: 4x Excluded (ignored directory: _build)
- `.eex`: 3x Excluded (Unsupported Extension: '.eex')
- `.script`: 3x Excluded (Unsupported Extension: '.script')
- `.exs`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cheatmd`: 2x Excluded (Unsupported Extension: '.cheatmd')
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.src`: 2x Unsupported Format (.src)
- `.yrl`: 2x Unsupported Format (.yrl)
- `.jsonc`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.kts`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.nsi`: 1x Unsupported Format (.nsi)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.4 | 5.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.7 | 11.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 24.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 40.5 | 0.3 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 11.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 75.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1253 | 198 | 4 | `lib/elixir/lib/macro.ex` |
| cleanup | 879 | 177 | 3 | `lib/elixir/test/elixir/file_test.exs` |
| guards | 18154 | 478 | 72 | `lib/elixir/lib/module/types/descr.ex` |
| danger | 2254 | 306 | 9 | `lib/elixir/src/elixir_tokenizer.erl` |
| concurrency | 2150 | 156 | 5 | `lib/elixir/test/elixir/registry/duplicate_test.exs` |
| connectivity | 46 | 28 | 0 | `Makefile` |
| io | 5125 | 293 | 13 | `lib/elixir/test/elixir/file_test.exs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 153 | 24 | 0 | `lib/mix/test/test_helper.exs` |
| time | 1005 | 28 | 0 | `lib/elixir/test/elixir/calendar/datetime_test.exs` |
| serialization | 5 | 2 | 0 | `lib/elixir/src/elixir_erl.erl` |
| regex | 2388 | 161 | 5 | `lib/elixir/test/elixir/regex_test.exs` |
| events | 535 | 81 | 1 | `lib/logger/test/logger_test.exs` |
| tests | 28674 | 237 | 114 | `lib/elixir/test/elixir/module/types/descr_test.exs` |
| docs | 3183 | 273 | 14 | `lib/elixir/lib/kernel.ex` |
| debt | 587 | 155 | 2 | `lib/iex/lib/iex/helpers.ex` |
| mutation | 16154 | 499 | 67 | `lib/elixir/test/elixir/file_test.exs` |
| dead_code | 586 | 226 | 3 | `lib/elixir/lib/stream/reducers.ex` |
| credential | 3 | 2 | 0 | `lib/elixir/lib/base.ex` |
| threat | 4 | 2 | 0 | `lib/elixir/test/elixir/string_test.exs` |
| ml_ai | 34 | 10 | 0 | `bin/elixir` |
| ui | 3 | 3 | 0 | `lib/elixir/scripts/elixir_docs.exs` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lib/elixir/test/elixir/file_test.exs` (Hits: 710)
- `lib/elixir/test/elixir/path_test.exs` (Hits: 287)
- `lib/mix/test/mix/tasks/release_test.exs` (Hits: 210)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **kernel.ex** (`lib/elixir/lib/kernel.ex`) — 250 inbound connections
2. **case.ex** (`lib/ex_unit/lib/ex_unit/case.ex`) — 153 inbound connections
3. **enum.ex** (`lib/elixir/lib/enum.ex`) — 108 inbound connections
4. **io.ex** (`lib/elixir/lib/io.ex`) — 101 inbound connections
5. **file.ex** (`lib/elixir/lib/file.ex`) — 85 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **operators.md** (`lib/elixir/pages/references/operators.md`) — 44 outbound dependencies
2. **patterns-and-guards.md** (`lib/elixir/pages/references/patterns-and-guards.md`) — 34 outbound dependencies
3. **basic-types.md** (`lib/elixir/pages/getting-started/basic-types.md`) — 23 outbound dependencies
4. **lists-and-tuples.md** (`lib/elixir/pages/getting-started/lists-and-tuples.md`) — 15 outbound dependencies
5. **alias_test.exs** (`lib/elixir/test/elixir/kernel/alias_test.exs`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `expand` **(Many-Argument Workhorses)** (@ `lib/elixir/src/elixir_expand.erl`) -> Impact: **331.4** | LOC: 587
  * *Intent:* %% =
- `compile` **(Many-Argument Workhorses)** (@ `lib/mix/lib/mix/compilers/elixir.ex`) -> Impact: **164.2** | LOC: 285
- `prewalk_expr_to_string` **(Many-Argument Workhorses)** (@ `lib/elixir/lib/module/types/helpers.ex`) -> Impact: **157.6** | LOC: 208
- `translate` **(Defensive Guards)** (@ `lib/elixir/src/elixir_erl_pass.erl`) -> Impact: **122.5** | LOC: 291
  * *Intent:* %% =
- `do_run` **(Many-Argument Workhorses)** (@ `lib/mix/lib/mix/tasks/test.ex`) -> Impact: **119.6** | LOC: 192
- `call_args_to_algebra_no_blocks` **(Many-Argument Workhorses)** (@ `lib/elixir/lib/code/formatter.ex`) -> Impact: **114.1** | LOC: 112
- `wait_for_messages` **(Many-Argument Workhorses)** (@ `lib/elixir/lib/kernel/parallel_compiler.ex`) -> Impact: **114.0** | LOC: 179
  * *Intent:* # Wait for messages from child processes %{output: output} = state receive do {:async, pid} -> ref = Process.monitor(pid) new_spawned = Map.put(spawne...
- `translate_remote` **(Many-Argument Workhorses)** (@ `lib/elixir/src/elixir_erl_pass.erl`) -> Impact: **107.8** | LOC: 147
  * *Intent:* %% Optimizations that are specific to Erlang and change %% the format of the AST.
- `format_error` **(Compute Cores)** (@ `lib/elixir/src/elixir_expand.erl`) -> Impact: **90.7** | LOC: 201
  * *Intent:* %% Errors
- `do_cp_r` **(Many-Argument Workhorses)** (@ `lib/elixir/lib/file.ex`) -> Impact: **88.7** | LOC: 80

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/elixir/lib` | 54 | 21550.34 | 12.52% | 12.39% |
| `lib/elixir/lib/module/types` | 7 | 10775.54 | 19.33% | 13.96% |
| `lib/elixir/src` | 35 | 10059.36 | 23.99% | 4.12% |
| `lib/mix/lib/mix/tasks` | 55 | 3693.16 | 7.8% | 17.73% |
| `lib/ex_unit/lib/ex_unit` | 18 | 3610.46 | 18.32% | 15.95% |
| `lib/iex/lib/iex` | 12 | 3039.28 | 17.75% | 26.29% |
| `lib/elixir/lib/code` | 5 | 2787.06 | 19.74% | 6.15% |
| `lib/mix/lib/mix` | 21 | 2740.74 | 8.12% | 37.07% |
| `lib/elixir/test/elixir` | 52 | 2431.98 | 9.18% | 0.0% |
| `lib/elixir/lib/kernel` | 8 | 2045.78 | 16.72% | 24.26% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/ex_unit/lib/ex_unit/event_manager.ex` -> **100.0%** Exposure
- `lib/mix/lib/mix/scm/path.ex` -> **99.9995%** Exposure
- `lib/mix/lib/mix/tasks_server.ex` -> **99.9925%** Exposure
- `lib/elixir/lib/io/stream.ex` -> **99.911%** Exposure
- `lib/mix/lib/mix/state.ex` -> **99.9065%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `bin/elixir` -> **100.0%** Exposure
- `bin/mix.ps1` -> **100.0%** Exposure
- `lib/elixir/src/elixir_config.erl` -> **99.714%** Exposure
- `bin/elixirc` -> **99.1837%** Exposure
- `bin/iex` -> **99.1837%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/ex_unit/test/ex_unit/doc_test_test.exs` -> **9** Orphaned Functions | **20** Duplicates
- `lib/elixir/lib/stream/reducers.ex` -> **14** Orphaned Functions | **0** Duplicates
- `lib/elixir/test/elixir/kernel/guard_test.exs` -> **3** Orphaned Functions | **10** Duplicates
- `lib/elixir/test/elixir/module_test.exs` -> **4** Orphaned Functions | **9** Duplicates
- `lib/elixir/test/elixir/calendar/holocene.exs` -> **12** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `937` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/elixir/lib/module/types/descr.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.425)
- **Top Global Matches:** file_cluster_16: 6.425, file_cluster_15: 8.12, file_cluster_4: 8.917
- **Magnitude:** 5599.02 | **LOC:** 8579 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **1**; blast radius 11.743; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.9%), Debt Markers (formerly Tech Debt) (9.2%)
- **Documentation Coverage:** 95.1076% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `map_update_static_dnf` **(Many-Argument Workhorses)** (Impact: 64.7)
  * `opt_map_union_strategy` **(Many-Argument Workhorses)** (Impact: 58.6)
    * *Intent:* # They have the same key but different values case status do :all_equal -> cond do # Don't do differ...
  * `map_update_unchecked` **(Many-Argument Workhorses)** (Impact: 49.0)
  * `map_update_widen` **(Many-Argument Workhorses)** (Impact: 48.3)
    * *Intent:* # When the key may hit several named keys or domains, computing one alternative # per key makes the ...
  * `bdd_difference` **(Compute Cores)** (Impact: 45.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1490`, Structural Keywords (return/def/void/export) `structural_boundaries: 2008`, Calls & Signatures With Arguments `args: 994`, Function Declarations `func_start: 1024`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 143`, Documentation Blocks `doc: 59`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.743
  * `Betweenness (structural):` 0.002539 | `Closeness (structural):` 0.280959
  * `Imports (Out-Degree: 8):` Bitwise
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/kernel.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.86)
- **Top Global Matches:** file_cluster_16: 6.86, file_cluster_15: 7.33, file_cluster_11: 8.205
- **Magnitude:** 2552.46 | **LOC:** 7145 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **250** in-repo importer(s); it depends on **2**; blast radius 135.841; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.4%), Concurrency Surface (formerly Concurrency) (15.7%)
- **Documentation Coverage:** 98.6631% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_exception` **(Defensive Guards)** (Impact: 29.2)
  * `do_at` **(Stateful Encapsulated Methods)** (Impact: 28.3)
    * *Intent:* # @attribute
  * `is_struct` **(Defensive Guards)** (Impact: 27.4)
  * `do_at` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* # @attribute(value)
  * `to_timeout` **(Defensive Guards)** (Impact: 23.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 349`, Structural Keywords (return/def/void/export) `structural_boundaries: 860`, Calls & Signatures With Arguments `args: 335`, Function Declarations `func_start: 373`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 136`, Documentation Blocks `doc: 150`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 135.841
  * `Betweenness (structural):` 0.037014 | `Closeness (structural):` 0.457518
  * `Imports (Out-Degree: 16):` Kernel, Kernel.Utils
  * `Imported By (In-Degree: 250):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/enum.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.164)
- **Top Global Matches:** file_cluster_16: 7.164, file_cluster_15: 7.785, file_cluster_10: 8.233
- **Magnitude:** 1962.78 | **LOC:** 5292 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **108** in-repo importer(s); it depends on **2**; blast radius 55.375; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (8.4%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 96.6135% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aggregate` **(Stateful Encapsulated Methods)** (Impact: 27.4)
  * `slide` **(Compute Cores)** (Impact: 26.9)
    * *Intent:* # Normalize negative input ranges like Enum.slice/2
  * `slice_enum` **(Stateful Encapsulated Methods)** (Impact: 25.5)
  * `min_max_by` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `reverse_slice` **(Defensive Guards)** (Impact: 23.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 382`, Structural Keywords (return/def/void/export) `structural_boundaries: 1015`, Calls & Signatures With Arguments `args: 513`, Function Declarations `func_start: 514`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* TODO / Stub Markers `planned_debt: 9`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 165`, Documentation Blocks `doc: 118`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 55.375
  * `Betweenness (structural):` 0.00195 | `Closeness (structural):` 0.358569
  * `Imports (Out-Degree: 5):` Kernel, Stream.Reducers
  * `Imported By (In-Degree: 108):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/module/types/apply.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.831)
- **Top Global Matches:** file_cluster_4: 6.831, file_cluster_16: 7.49, file_cluster_15: 8.97
- **Magnitude:** 1875.3 | **LOC:** 2648 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **3**; blast radius 5.162; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (24.8%), Concurrency Surface (formerly Concurrency) (14.6%)
- **Documentation Coverage:** 95.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_remote` **(Many-Argument Workhorses)** (Impact: 80.8)
  * `export` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `remote_apply` **(Defensive Guards)** (Impact: 53.3)
  * `custom_compare` **(Many-Argument Workhorses)** (Impact: 53.2)
  * `remote_apply` **(Many-Argument Workhorses)** (Impact: 41.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 512`, Structural Keywords (return/def/void/export) `structural_boundaries: 516`, Calls & Signatures With Arguments `args: 190`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 13`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 185`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.162
  * `Betweenness (structural):` 0.001198 | `Closeness (structural):` 0.205336
  * `Imports (Out-Degree: 9):` Inspect.Algebra, Module.ParallelChecker, Module.Types
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/code/formatter.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.339)
- **Top Global Matches:** file_cluster_16: 7.339, file_cluster_15: 9.443, file_cluster_10: 9.711
- **Magnitude:** 1338.6 | **LOC:** 2729 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 1.441; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.3%), Debt Markers (formerly Tech Debt) (8.3%)
- **Documentation Coverage:** 98.6301% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call_args_to_algebra_no_blocks` **(Many-Argument Workhorses)** (Impact: 114.1)
  * `binary_operand_to_algebra` **(Many-Argument Workhorses)** (Impact: 64.7)
  * `args_to_algebra_with_comments` **(Many-Argument Workhorses)** (Impact: 48.4)
  * `quoted_to_algebra_without_comments` **(Stateful Encapsulated Methods)** (Impact: 38.0)
    * *Intent:* # TODO: Remove this clause on Elixir v2.0 once single-quoted charlists are removed
  * `binary_op_to_algebra` **(Many-Argument Workhorses)** (Impact: 31.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 320`, Structural Keywords (return/def/void/export) `structural_boundaries: 641`, Calls & Signatures With Arguments `args: 262`, Function Declarations `func_start: 288`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 4`, Test Assertions `test: 9`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.441
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.199466
  * `Imports (Out-Degree: 5):` Inspect.Algebra
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/elixir/src/elixir_tokenizer.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.658)
- **Top Global Matches:** file_cluster_6: 8.658, file_cluster_4: 9.132, file_cluster_12: 14.997
- **Magnitude:** 1306.1 | **LOC:** 2047 | **CtrlFlow:** 33.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **2**; blast radius 2.751; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.3%), Complexity Load (formerly Cognitive Load) (15.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `heredoc_type` **(Defensive Guards)** (Impact: 73.8)
  * `handle_strings` **(Many-Argument Workhorses)** (Impact: 67.0)
  * `tokenize` **(Many-Argument Workhorses)** (Impact: 56.7)
  * `prune_tokens` **(Compute Cores)** (Impact: 46.3)
    * *Intent:* %%% Any terminator needs to be closed
  * `add_sigil_token` **(Many-Argument Workhorses)** (Impact: 37.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 490`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 330`, Function Declarations `func_start: 330`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 167`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.751
  * `Betweenness (structural):` 0.000204 | `Closeness (structural):` 0.028728
  * `Imports (Out-Degree: 8):` elixir.hrl, elixir_tokenizer.hrl
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/module/types/pattern.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.566)
- **Top Global Matches:** file_cluster_16: 6.566, file_cluster_15: 8.188, file_cluster_4: 8.387
- **Magnitude:** 1284.7 | **LOC:** 2087 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 2.698; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.9%), Debt Markers (formerly Tech Debt) (11.4%)
- **Documentation Coverage:** 98.4456% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `of_remote` **(Many-Argument Workhorses)** (Impact: 69.7)
  * `of_head` **(Many-Argument Workhorses)** (Impact: 56.3)
  * `badpattern` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `of_pattern_refine` **(Many-Argument Workhorses)** (Impact: 41.1)
  * `of_changed_var` **(Stateful Encapsulated Methods)** (Impact: 40.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 286`, Structural Keywords (return/def/void/export) `structural_boundaries: 436`, Calls & Signatures With Arguments `args: 179`, Function Declarations `func_start: 185`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.698
  * `Betweenness (structural):` 0.000188 | `Closeness (structural):` 0.201992
  * `Imports (Out-Degree: 9):` Module.Types
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/string.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.522)
- **Top Global Matches:** file_cluster_16: 6.522, file_cluster_15: 7.482, file_cluster_13: 8.701
- **Magnitude:** 1211.64 | **LOC:** 3393 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **1**; blast radius 7.292; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (8.0%), Complexity Load (formerly Cognitive Load) (6.4%)
- **Documentation Coverage:** 94.9275% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `invalid_suffix` **(Stateful Encapsulated Methods)** (Impact: 29.4)
  * `replace_guarded` **(Stateful Encapsulated Methods)** (Impact: 23.5)
  * `normalize` **(Stateful Encapsulated Methods)** (Impact: 18.9)
  * `do_chunk` **(Stateful Encapsulated Methods)** (Impact: 18.5)
  * `slice_range` **(Stateful Encapsulated Methods)** (Impact: 16.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 503`, Calls & Signatures With Arguments `args: 278`, Function Declarations `func_start: 281`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 166`, Documentation Blocks `doc: 73`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.292
  * `Betweenness (structural):` 0.001743 | `Closeness (structural):` 0.266855
  * `Imports (Out-Degree: 6):` Kernel
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `lib/elixir/test/elixir/module/types/expr_test.exs` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.849)
- **Top Global Matches:** file_cluster_2: 6.849, file_cluster_15: 7.277, file_cluster_10: 7.649
- **Magnitude:** 1013.58 | **LOC:** 4872 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.9%), Concurrency Surface (formerly Concurrency) (13.8%), Complexity Load (formerly Cognitive Load) (10.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generated_foo_call` **(Parameter Forwarders)** (Impact: 1.7)
  * `domain_key` **(Defensive Guards)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 622`, Structural Keywords (return/def/void/export) `structural_boundaries: 364`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 192`, Test Assertions `test: 651`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` ExUnit.Case, Module.Types.Descr, TypeHelper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/elixir/lib/exception.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.325)
- **Top Global Matches:** file_cluster_16: 6.325, file_cluster_15: 7.221, file_cluster_10: 8.575
- **Magnitude:** 993.98 | **LOC:** 2721 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); blast radius 2.263; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (20.3%), Complexity Load (formerly Cognitive Load) (8.3%)
- **Documentation Coverage:** 94.403% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize` **(Defensive Guards)** (Impact: 29.5)
  * `error_info` **(Stateful Encapsulated Methods)** (Impact: 27.7)
  * `hint_for_behaviour` **(Stateful Encapsulated Methods)** (Impact: 18.8)
  * `format_file_line_column` **(Defensive Guards)** (Impact: 18.3)
  * `did_you_mean` **(Stateful Encapsulated Methods)** (Impact: 16.9)
    * *Intent:* ## Shared helpers across hints
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 242`, Structural Keywords (return/def/void/export) `structural_boundaries: 575`, Calls & Signatures With Arguments `args: 241`, Function Declarations `func_start: 254`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 60`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.263
  * `Betweenness (structural):` 0.001243 | `Closeness (structural):` 0.188784
  * `Imports (Out-Degree: 10):` None
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `lib/elixir/src/elixir_expand.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.562)
- **Top Global Matches:** file_cluster_4: 6.562, file_cluster_15: 9.733, file_cluster_16: 10.731
- **Magnitude:** 985.78 | **LOC:** 1401 | **CtrlFlow:** 35.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 0.391; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.6%), Concurrency Surface (formerly Concurrency) (14.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expand` **(Many-Argument Workhorses)** (Impact: 331.4)
    * *Intent:* %% =
  * `format_error` **(Compute Cores)** (Impact: 90.7)
    * *Intent:* %% Errors
  * `expand_remote` **(Many-Argument Workhorses)** (Impact: 71.0)
  * `expand_aliases` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `validate_for_options` **(Defensive Guards)** (Impact: 24.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 344`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 207`, Function Declarations `func_start: 207`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Async & Concurrency `concurrency: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 93`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.391
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.004202
  * `Imports (Out-Degree: 13):` elixir.hrl, elixir_errors
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/module/types/expr.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.033)
- **Top Global Matches:** file_cluster_16: 7.033, file_cluster_15: 8.35, file_cluster_10: 8.908
- **Magnitude:** 948.72 | **LOC:** 1795 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.7%), Debt Markers (formerly Tech Debt) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `of_expr` **(Many-Argument Workhorses)** (Impact: 78.7)
  * `of_expr` **(Many-Argument Workhorses)** (Impact: 41.6)
  * `of_expr` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `of_expr` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* # left = right
  * `for_into` **(Many-Argument Workhorses)** (Impact: 29.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 279`, Structural Keywords (return/def/void/export) `structural_boundaries: 317`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 7`
* *Architecture:* File & Network I/O `io: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` Module.Types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/elixir/lib/module.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.636)
- **Top Global Matches:** file_cluster_16: 5.636, file_cluster_15: 7.576, file_cluster_13: 8.49
- **Magnitude:** 864.72 | **LOC:** 2472 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); blast radius 16.169; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.9%), Mutation Surface (formerly State Flux) (17.1%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile_doc` **(Many-Argument Workhorses)** (Impact: 59.4)
  * `put_attribute` **(Stateful Encapsulated Methods)** (Impact: 29.6)
  * `put_attribute` **(Stateful Encapsulated Methods)** (Impact: 23.7)
  * `put_attribute` **(Stateful Encapsulated Methods)** (Impact: 23.6)
    * *Intent:* # Optimize some attributes by avoiding writing to the attributes key # in the bag table since we han...
  * `trace_attribute` **(Stateful Encapsulated Methods)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 326`, Calls & Signatures With Arguments `args: 160`, Function Declarations `func_start: 173`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 133`, Documentation Blocks `doc: 40`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.169
  * `Betweenness (structural):` 0.015296 | `Closeness (structural):` 0.311828
  * `Imports (Out-Degree: 6):` None
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/base.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.202)
- **Top Global Matches:** file_cluster_16: 6.202, file_cluster_15: 8.254, file_cluster_10: 8.602
- **Magnitude:** 820.1 | **LOC:** 1609 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **1**; blast radius 3.898; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (81.8%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (29.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unquote` **(Compute Cores)** (Impact: 25.0)
  * `unquote` **(I/O & Config Routines)** (Impact: 23.6)
  * `decode16!` **(Defensive Guards)** (Impact: 12.5)
  * `valid16?` **(Defensive Guards)** (Impact: 12.5)
  * `tail_word` **(Stateful Encapsulated Methods)** (Impact: 11.7)
    * *Intent:* # Turn trailing `=` bytes into `?2`, valid in every alphabet. A padding # suffix can start in the wo...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.898
  * `Betweenness (structural):` 0.000158 | `Closeness (structural):` 0.231447
  * `Imports (Out-Degree: 3):` Bitwise
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/registry.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.059)
- **Top Global Matches:** file_cluster_16: 6.059, file_cluster_15: 7.055, file_cluster_13: 8.919
- **Magnitude:** 753.58 | **LOC:** 2016 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **2**; blast radius 17.483; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.9%), Concurrency Surface (formerly Concurrency) (46.9%)
- **Documentation Coverage:** 83.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start_link` **(Defensive Guards)** (Impact: 28.1)
  * `values` **(Compute Cores)** (Impact: 27.3)
  * `dispatch` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `keys` **(Defensive Guards)** (Impact: 26.2)
  * `update_value` **(Defensive Guards)** (Impact: 25.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 37
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Async & Concurrency `concurrency: 32`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 46`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.483
  * `Betweenness (structural):` 0.003225 | `Closeness (structural):` 0.290715
  * `Imports (Out-Degree: 7):` GenServer, Supervisor
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/code/fragment.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.339)
- **Top Global Matches:** file_cluster_16: 6.339, file_cluster_4: 8.377, file_cluster_15: 8.524
- **Magnitude:** 741.7 | **LOC:** 1387 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.389; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `position_surround_context` **(Many-Argument Workhorses)** (Impact: 76.8)
  * `identifier_to_cursor_context` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `codepoint_cursor_context` **(Stateful Encapsulated Methods)** (Impact: 31.3)
  * `container_cursor_to_quoted` **(Defensive Guards)** (Impact: 30.8)
  * `dot` **(Stateful Encapsulated Methods)** (Impact: 25.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 214`, Structural Keywords (return/def/void/export) `structural_boundaries: 257`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.389
  * `Betweenness (structural):` 1.6e-05 | `Closeness (structural):` 0.003151
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/mix/lib/mix/compilers/elixir.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.87)
- **Top Global Matches:** file_cluster_16: 7.87, file_cluster_4: 7.919, file_cluster_10: 9.669
- **Magnitude:** 738.12 | **LOC:** 1573 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 0.504; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.1%), Concurrency Surface (formerly Concurrency) (17.8%)
- **Documentation Coverage:** 94.9367% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile` **(Many-Argument Workhorses)** (Impact: 164.2)
  * `stale_local_deps` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `each_module` **(Many-Argument Workhorses)** (Impact: 37.9)
    * *Intent:* %{ modules: modules, exports: exports, sources: sources, changed: changed, pending_modules: pending_...
  * `each_cycle` **(Many-Argument Workhorses)** (Impact: 29.8)
    * *Intent:* %{ modules: modules, sources: sources, changed: changed, pending_modules: pending_modules, stale_exp...
  * `compiler_info_from_updated` **(I/O & Config Routines)** (Impact: 26.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 47`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.504
  * `Betweenness (structural):` 0.007907 | `Closeness (structural):` 0.16441
  * `Imports (Out-Degree: 20):` Record
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/calendar/iso.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.877)
- **Top Global Matches:** file_cluster_16: 6.877, file_cluster_15: 7.515, file_cluster_13: 8.759
- **Magnitude:** 735.2 | **LOC:** 2246 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **1**; blast radius 1.26; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (9.2%), Debt Markers (formerly Tech Debt) (8.4%)
- **Documentation Coverage:** 91.1017% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_formatted_utc_datetime` **(Many-Argument Workhorses)** (Impact: 41.0)
  * `parse_duration_time` **(Stateful Encapsulated Methods)** (Impact: 33.0)
  * `parse_formatted_naive_datetime` **(Stateful Encapsulated Methods)** (Impact: 24.9)
  * `parse_offset` **(Stateful Encapsulated Methods)** (Impact: 21.8)
  * `zero_pad` **(Stateful Encapsulated Methods)** (Impact: 16.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 353`, Calls & Signatures With Arguments `args: 200`, Function Declarations `func_start: 214`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 85`, Documentation Blocks `doc: 59`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.26
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.16441
  * `Imports (Out-Degree: 5):` Bitwise
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `lib/ex_unit/lib/ex_unit/diff.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.601)
- **Top Global Matches:** file_cluster_16: 6.601, file_cluster_10: 8.895, file_cluster_15: 9.156
- **Magnitude:** 707.24 | **LOC:** 1263 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.397; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (15.1%)
- **Documentation Coverage:** 99.4595% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diff_guard_clause` **(Stateful Encapsulated Methods)** (Impact: 42.2)
  * `diff_struct` **(Stateful Encapsulated Methods)** (Impact: 24.8)
  * `diff_map_by_key` **(Stateful Encapsulated Methods)** (Impact: 19.9)
  * `diff_value` **(Stateful Encapsulated Methods)** (Impact: 17.1)
    * *Intent:* # If they are local functions in the same module and same name, # then they have different environme...
  * `diff_string` **(Stateful Encapsulated Methods)** (Impact: 17.1)
    * *Intent:* # Strings
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.397
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.060885
  * `Imports (Out-Degree: 8):` Inspect.Algebra
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/file.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.872)
- **Top Global Matches:** file_cluster_16: 7.872, file_cluster_15: 8.128, file_cluster_13: 9.439
- **Magnitude:** 698.84 | **LOC:** 2486 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **85** in-repo importer(s); blast radius 9.694; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (8.4%), Complexity Load (formerly Cognitive Load) (5.2%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 98.9899% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_cp_r` **(Many-Argument Workhorses)** (Impact: 88.7)
  * `do_cp_file` **(Defensive Guards)** (Impact: 39.7)
    * *Intent:* # Both src and dest are files.
  * `do_rm_rf` **(Defensive Guards)** (Impact: 29.6)
  * `do_cp_link` **(Stateful Encapsulated Methods)** (Impact: 28.0)
    * *Intent:* # Both src and dest are files.
  * `cp_r` **(Defensive Guards)** (Impact: 25.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 230`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 183`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 207`, Documentation Blocks `doc: 60`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.694
  * `Betweenness (structural):` 0.003631 | `Closeness (structural):` 0.2541
  * `Imports (Out-Degree: 7):` None
  * `Imported By (In-Degree: 85):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/macro.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.924)
- **Top Global Matches:** file_cluster_16: 7.924, file_cluster_15: 8.841, file_cluster_10: 9.66
- **Magnitude:** 680.36 | **LOC:** 3214 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **2**; blast radius 12.961; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.0%), Debt Markers (formerly Tech Debt) (14.3%)
- **Documentation Coverage:** 98.1618% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dbg_ast_to_debuggable` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `to_string` **(Defensive Guards)** (Impact: 16.6)
  * `pipe` **(Type Conversions)** (Impact: 14.8)
  * `dbg_ast_to_debuggable` **(Stateful Encapsulated Methods)** (Impact: 13.1)
  * `escape` **(Defensive Guards)** (Impact: 12.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 257`, Structural Keywords (return/def/void/export) `structural_boundaries: 664`, Calls & Signatures With Arguments `args: 347`, Function Declarations `func_start: 357`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 12`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 146`, Documentation Blocks `doc: 46`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.961
  * `Betweenness (structural):` 0.002367 | `Closeness (structural):` 0.280489
  * `Imports (Out-Degree: 10):` Code.Identifier, Kernel
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/stream.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.011)
- **Top Global Matches:** file_cluster_16: 7.011, file_cluster_10: 7.421, file_cluster_15: 8.169
- **Magnitude:** 666.64 | **LOC:** 1832 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 0.605; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (9.2%), Complexity Load (formerly Cognitive Load) (7.8%)
- **Documentation Coverage:** 95.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_transform_inner_enum` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `do_resource` **(Stateful Encapsulated Methods)** (Impact: 25.8)
  * `do_transform_inner_list` **(Stateful Encapsulated Methods)** (Impact: 23.8)
  * `do_list_resource` **(Stateful Encapsulated Methods)** (Impact: 22.1)
  * `do_enum_resource` **(Stateful Encapsulated Methods)** (Impact: 22.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 144`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 134`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 52`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.605
  * `Betweenness (structural):` 9.3e-05 | `Closeness (structural):` 0.005602
  * `Imports (Out-Degree: 4):` Inspect.Algebra, Stream.Reducers
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/iex/lib/iex/introspection.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.031)
- **Top Global Matches:** file_cluster_16: 7.031, file_cluster_15: 8.313, file_cluster_10: 9.172
- **Magnitude:** 613.5 | **LOC:** 966 | **CtrlFlow:** 34.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.401; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.3%)
- **Documentation Coverage:** 92.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `h` **(Defensive Guards)** (Impact: 30.7)
  * `source_abstract_code_reduce` **(Stateful Encapsulated Methods)** (Impact: 30.1)
  * `h_mod_fun_arity` **(Stateful Encapsulated Methods)** (Impact: 23.4)
  * `open_location` **(Defensive Guards)** (Impact: 22.0)
  * `decompose` **(Compute Cores)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 214`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* File & Network I/O `io: 16`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 93`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.401
  * `Betweenness (structural):` 9.1e-05 | `Closeness (structural):` 0.003735
  * `Imports (Out-Degree: 15):` Code.Typespec, IEx
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/kernel/typespec.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.697)
- **Top Global Matches:** file_cluster_16: 5.697, file_cluster_10: 7.788, file_cluster_15: 7.943
- **Magnitude:** 599.92 | **LOC:** 1117 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 7.508; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.3%), Debt Markers (formerly Tech Debt) (34.3%)
- **Documentation Coverage:** 94.4828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deftypespec` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `typespec` **(Stateful Encapsulated Methods)** (Impact: 19.2)
  * `translate_type` **(Stateful Encapsulated Methods)** (Impact: 18.0)
  * `translate_spec` **(Many-Argument Workhorses)** (Impact: 16.4)
  * `typespec` **(Stateful Encapsulated Methods)** (Impact: 15.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 120`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.508
  * `Betweenness (structural):` 0.001501 | `Closeness (structural):` 0.274511
  * `Imports (Out-Degree: 10):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/elixir/lib/module/types/of.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.686)
- **Top Global Matches:** file_cluster_16: 6.686, file_cluster_4: 7.475, file_cluster_15: 7.709
- **Magnitude:** 586.92 | **LOC:** 1013 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **1**; blast radius 9.213; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (31.0%), Complexity Load (formerly Cognitive Load) (14.5%)
- **Documentation Coverage:** 84.9462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `refine_body_var` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `closed_map` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `bitstring_segment` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `struct_info` **(Many-Argument Workhorses)** (Impact: 30.3)
  * `reduce_conditional_vars` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* %{vars: context_vars} = context context = Enum.reduce(vars_conds, context, &merge_conditional_vars(e...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 195`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.213
  * `Betweenness (structural):` 0.002754 | `Closeness (structural):` 0.277009
  * `Imports (Out-Degree: 8):` Module.Types
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `lib/elixir/test/elixir/fixtures/dialyzer/opaqueness.ex` (ELIXIR) | Magnitude: 0.01 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Function Declarations (func_start: 5), Global State (globals: 3)
- `lib/elixir/test/elixir/version_test.exs` (ELIXIR) | Magnitude: 7.44 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 304), Test Assertions (test: 238), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Defensive Checks (assert/try/guards) (safety: 11)
- `lib/elixir/test/elixir/base_test.exs` (ELIXIR) | Magnitude: 18.6 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 862), Test Assertions (test: 529), Structural Keywords (return/def/void/export) (structural_boundaries: 257), Defensive Checks (assert/try/guards) (safety: 64)
- `lib/mix/test/mix/tasks/escript_test.exs` (ELIXIR) | Magnitude: 31.08 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 311), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Test Assertions (test: 43), File & Network I/O (io: 23)
- `lib/mix/test/mix/tasks/compile_test.exs` (ELIXIR) | Magnitude: 24.42 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 428), Test Assertions (test: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 62), File & Network I/O (io: 54)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib/elixir/lib/io/ansi.ex` (ELIXIR) | Magnitude: 72.22 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 314), Global State (globals: 119), Documentation Blocks (doc: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 47)
- `lib/mix/test/fixtures/escript_test/lib/escript_test.ex` (ELIXIR) | Magnitude: 0.01 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Function Declarations (func_start: 7), File & Network I/O (io: 7)
- `lib/mix/test/mix/tasks/deps.tree_test.exs` (ELIXIR) | Magnitude: 9.2 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 172), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Test Assertions (test: 20), Closures & Lambdas (closures: 14)
- `lib/elixir/test/elixir/kernel/warning_test.exs` (ELIXIR) | Magnitude: 77.56 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2135), Test Assertions (test: 203), Structural Keywords (return/def/void/export) (structural_boundaries: 197), Function Declarations (func_start: 130)
- `lib/mix/test/mix/tasks/app.tree_test.exs` (ELIXIR) | Magnitude: 9.64 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Test Assertions (test: 16), Branches & Conditionals (branch: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `lib/elixir/test/elixir/kernel/quote_test.exs` (ELIXIR) | Magnitude: 68.62 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 735), Structural Keywords (return/def/void/export) (structural_boundaries: 295), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 279), Test Assertions (test: 212)
- `lib/elixir/src/elixir_code_server.erl` (ERLANG) | Magnitude: 127.32 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Calls & Signatures With Arguments (args: 27), Function Declarations (func_start: 27)
- `lib/elixir/test/elixir/regex_test.exs` (ELIXIR) | Magnitude: 15.86 | Delta: **0.17** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 290), Regex & String Matching (regex_execution: 252), Test Assertions (test: 194), Structural Keywords (return/def/void/export) (structural_boundaries: 64)
- `lib/elixir/test/erlang/test_helper.erl` (ERLANG) | Magnitude: 17.22 | Delta: **0.174** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 5), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `lib/mix/lib/mix/tasks/iex.ex` (ELIXIR) | Magnitude: 1.8 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Global State (globals: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/mix/lib/mix/pubsub/subscriber.ex` (ELIXIR) | Magnitude: 26.3 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Function Declarations (func_start: 7), Global State (globals: 7)
- `lib/elixir/test/elixir/kernel/guard_test.exs` (ELIXIR) | Magnitude: 175.04 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 459), Structural Keywords (return/def/void/export) (structural_boundaries: 279), Test Assertions (test: 77), Function Declarations (func_start: 71)
- `lib/elixir/test/elixir/kernel/errors_test.exs` (ELIXIR) | Magnitude: 133.66 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1025), Structural Keywords (return/def/void/export) (structural_boundaries: 140), Test Assertions (test: 96), Function Declarations (func_start: 81)
- `lib/logger/lib/logger.ex` (ELIXIR) | Magnitude: 260.4 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 993), Structural Keywords (return/def/void/export) (structural_boundaries: 133), Global State (globals: 102), Branches & Conditionals (branch: 76)
- `lib/iex/lib/iex.ex` (ELIXIR) | Magnitude: 58.12 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 694), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Global State (globals: 31), Function Declarations (func_start: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `lib/logger/test/logger/utils_test.exs` (ELIXIR) | Magnitude: 3.22 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Test Assertions (test: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 1)
- `lib/mix/test/mix/tasks/compile.elixir_test.exs` (ELIXIR) | Magnitude: 71.84 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1794), Test Assertions (test: 279), File & Network I/O (io: 209), Structural Keywords (return/def/void/export) (structural_boundaries: 190)
- `lib/mix/lib/mix/tasks/compile.yecc.ex` (ELIXIR) | Magnitude: 13.26 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Global State (globals: 9), Variable Declarations (core_var_decl: 6)
- `lib/mix/lib/mix/tasks/compile.leex.ex` (ELIXIR) | Magnitude: 13.24 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Global State (globals: 9), Variable Declarations (core_var_decl: 6)
- `lib/mix/lib/mix/compilers/elixir.ex` (ELIXIR) | Magnitude: 738.12 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1169), Structural Keywords (return/def/void/export) (structural_boundaries: 242), Branches & Conditionals (branch: 190), Variable Declarations (core_var_decl: 150)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `lib/iex/test/iex/info_test.exs` (ELIXIR) | Magnitude: 9.42 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 208), Test Assertions (test: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Variable Declarations (core_var_decl: 33)
- `lib/elixir/lib/string/chars.ex` (ELIXIR) | Magnitude: 15.32 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Explicit Casts & Conversions (explicit_casts: 14), Calls & Signatures With Arguments (args: 8)
- `lib/elixir/test/elixir/module/types/descr_test.exs` (ELIXIR) | Magnitude: 109.22 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4214), Test Assertions (test: 1564), Variable Declarations (core_var_decl: 335), snake_case Names (design_snake_case: 335)
- `lib/elixir/test/elixir/fixtures/dialyzer/try.ex` (ELIXIR) | Magnitude: 0.0 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 3), Defensive Checks (assert/try/guards) (safety: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `lib/elixir/test/elixir/kernel/string_tokenizer_test.exs` (ELIXIR) | Magnitude: 7.62 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 163), Test Assertions (test: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Defensive Checks (assert/try/guards) (safety: 14)
- `lib/elixir/test/elixir/calendar/time_test.exs` (ELIXIR) | Magnitude: 4.4 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 145), Test Assertions (test: 89), Time & Date Logic (time_date_logic: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `lib/ex_unit/lib/ex_unit/capture_log.ex` (ELIXIR) | Magnitude: 21.34 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10), Branches & Conditionals (branch: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/elixir/lib/module/types/descr.ex` -> **José Valim** (100.0% isolated ownership) | Magnitude: 5599.02
- `lib/elixir/lib/kernel.ex` -> **José Valim** (100.0% isolated ownership) | Magnitude: 2552.46
- `lib/elixir/lib/enum.ex` -> **José Valim** (100.0% isolated ownership) | Magnitude: 1962.78
- `lib/elixir/lib/module/types/apply.ex` -> **José Valim** (100.0% isolated ownership) | Magnitude: 1875.3
- `lib/elixir/lib/code/formatter.ex` -> **José Valim** (100.0% isolated ownership) | Magnitude: 1338.6

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/elixir/lib/module.ex` -> **Severity: 0.262** (Bridge: 0.0153 * Flux: 17.1499%)
- `lib/mix/lib/mix/tasks/xref.ex` -> **Severity: 0.162** (Bridge: 0.012 * Flux: 13.4994%)
- `lib/elixir/lib/code.ex` -> **Severity: 0.086** (Bridge: 0.0096 * Flux: 8.906%)
- `lib/elixir/lib/registry.ex` -> **Severity: 0.054** (Bridge: 0.0032 * Flux: 16.7694%)
- `lib/elixir/lib/module/parallel_checker.ex` -> **Severity: 0.047** (Bridge: 0.0015 * Flux: 30.4206%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/elixir/lib/inspect/algebra.ex` -> **Severity: 13.922** (Embedded: 0.2907 * Error Risk: 47.8874%)
- `lib/elixir/lib/system.ex` -> **Severity: 13.718** (Embedded: 0.2982 * Error Risk: 45.9986%)
- `lib/elixir/lib/module.ex` -> **Severity: 13.684** (Embedded: 0.3118 * Error Risk: 43.8822%)
- `lib/elixir/lib/registry.ex` -> **Severity: 13.648** (Embedded: 0.2907 * Error Risk: 46.9479%)
- `lib/elixir/lib/code.ex` -> **Severity: 13.471** (Embedded: 0.2988 * Error Risk: 45.09%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/elixir/lib/kernel.ex` -> **Severity: 13402.494** (Blast Radius: 135.841 * Doc Risk: 98.6631%)
- `lib/elixir/lib/enum.ex` -> **Severity: 5349.973** (Blast Radius: 55.375 * Doc Risk: 96.6135%)
- `lib/elixir/lib/io.ex` -> **Severity: 5008.009** (Blast Radius: 53.026 * Doc Risk: 94.4444%)
- `lib/elixir/lib/list.ex` -> **Severity: 4187.6** (Blast Radius: 42.959 * Doc Risk: 97.479%)
- `lib/elixir/lib/inspect/algebra.ex` -> **Severity: 3505.209** (Blast Radius: 37.015 * Doc Risk: 94.697%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 257 literal sites + 98 sites through wrappers = 355
- **`panics_and_aborts`:** 1504 literal sites + 60 sites through wrappers = 1564

- `compile_error` (function, panics_and_aborts, primitive): 26 call sites in 1 files -- `lib/elixir/lib/kernel/typespec.ex`
- `puts_error` (function, debug_prints, primitive): 24 call sites in 1 files -- `lib/iex/lib/iex/introspection.ex`
- `flunk` (function, panics_and_aborts, primitive): 12 call sites in 5 files -- `lib/ex_unit/lib/ex_unit/assertions.ex`
- `print_pane` (function, debug_prints, primitive): 10 call sites in 1 files -- `lib/iex/lib/iex/helpers.ex`
- `newline_after_block` (function, debug_prints, primitive): 7 call sites in 1 files -- `lib/elixir/lib/io/ansi/docs.ex`
- `raise_with_shell` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `lib/mix/lib/mix/tasks/test.ex`
- `print_memory` (function, debug_prints, primitive): 6 call sites in 1 files -- `lib/iex/lib/iex/helpers.ex`
- `io_error` (function, debug_prints, primitive): 5 call sites in 1 files -- `lib/iex/lib/iex/server.ex`
- `abort` (function, debug_prints, primitive): 4 call sites in 1 files -- `lib/elixir/lib/config/provider.ex`
- `abort` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `lib/elixir/lib/config/provider.ex`
- `print_percentage` (function, debug_prints, primitive): 4 call sites in 1 files -- `lib/iex/lib/iex/helpers.ex`
- `print_row` (function, debug_prints, primitive): 4 call sites in 1 files -- `lib/mix/lib/mix/tasks/profile.cprof.ex`
*(+24 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 28616 call pairs -- scoped 40.3%, unique 23.3%, ambiguous 25.9%, external 10.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| elixir | 25730 | 40.3% | 24.0% | 28.4% | 7.4% |
| erlang | 2839 | 40.5% | 17.9% | 4.2% | 37.4% |
| shell | 30 | 16.7% | 0.0% | 0.0% | 83.3% |
| makefile | 17 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 517 source files by call graph, 0 headers by include count, 197 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/elixir/lib/kernel.ex` | 247 (+2 possible) | 2540 | 2078 |
| `lib/elixir/lib/enum.ex` | 107 (+1 possible) | 303 | 404 |
| `lib/elixir/lib/io.ex` | 101 | 358 | 567 |
| `lib/elixir/lib/file.ex` | 85 (+13 possible) | 188 | 256 |
| `lib/elixir/lib/list.ex` | 76 (+4 possible) | 190 | 207 |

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
