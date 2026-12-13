# ARCHITECTURAL_BRIEF: sqitch
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/sqitchers/sqitch.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 285 analyzed artifact(s), 63235 LOC.
- **Load-bearing artifact:** `lib/App/Sqitch/X.pm` -- 49 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `t/engine.t` -- pulls in 43 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/App/Sqitch/Engine.pm` at magnitude 783.16 (structural weight, not risk).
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
| Total Artifacts | 364 |
| Analyzed Artifacts (Scanned) | 285 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 79 |
| Total LOC | 63235 |
| Volatility Index | 0.018 |
| % Scanned of codebase = | 78.3% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.423 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3827 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0892 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 183 | 59404 | 64.2% |
| POSTGRESQL | 40 | 2802 | 14.0% |
| SQLITE | 25 | 55 | 8.8% |
| YAML | 16 | 755 | 5.6% |
| SHELL | 10 | 184 | 3.5% |
| MARKDOWN | 4 | 0 | 1.4% |
| XML | 4 | 0 | 1.4% |
| PLAINTEXT | 2 | 0 | 0.7% |
| DB2_SQL | 1 | 35 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 285 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 53%, Data / Markup / Trivial 23%, Large Core Modules (3) 12%, Parameter Forwarders Files 6%, Interface Declarations Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 279 | 97.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 2.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 79*

**Composition by Extension & Reason:**
- `.tmpl`: 30x Excluded (Unsupported Extension: '.tmpl')
- `.plan`: 15x Excluded (Unsupported Extension: '.plan')
- `.conf`: 12x Excluded (Unsupported Extension: '.conf')
- `.po`: 6x Excluded (Unsupported Extension: '.po')
- `.ini`: 4x Excluded (Unsupported Extension: '.ini')
- `.mo`: 3x Excluded (Unsupported Extension: '.mo')
- `.t`: 3x Excluded (ignored directory: release)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: dist)
- `.skip`: 1x Excluded (Unsupported Extension: '.SKIP')
- `.spec`: 1x Excluded (ignored directory: dist)
- `.pm`: 1x Excluded (ignored directory: Build)
- `.pot`: 1x Excluded (Unsupported Extension: '.pot')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 71.4 | 8.9 | 6.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.4 | 36.8 | 50.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 86.5 | 4.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 28.2 | 1.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.3 | 23.2 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 66.5 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.4 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 14.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 29.3 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 821 | 82 | 7 | `t/engine.t` |
| cleanup | 70 | 40 | 1 | `t/rework.t` |
| guards | 1910 | 165 | 15 | `lib/App/Sqitch/Engine/firebird.sql` |
| danger | 396 | 113 | 5 | `t/engine.t` |
| concurrency | 47 | 31 | 1 | `lib/App/Sqitch/Engine.pm` |
| connectivity | 625 | 83 | 7 | `lib/App/Sqitch/Engine.pm` |
| io | 284 | 82 | 3 | `lib/sqitch-environment.pod` |
| crypto | 0 | 0 | 0 | - |
| ipc | 52 | 21 | 0 | `lib/sqitch-configuration.pod` |
| time | 142 | 45 | 1 | `lib/App/Sqitch/Engine.pm` |
| serialization | 0 | 0 | 0 | - |
| regex | 693 | 101 | 9 | `lib/App/Sqitch/Plan.pm` |
| events | 415 | 63 | 3 | `t/config.t` |
| tests | 1659 | 59 | 18 | `t/engine.t` |
| docs | 148 | 130 | 1 | `.github/workflows/os.yml` |
| debt | 199 | 84 | 2 | `lib/App/Sqitch.pm` |
| mutation | 10495 | 222 | 96 | `t/engine.t` |
| dead_code | 304 | 41 | 1 | `lib/App/Sqitch/Engine/exasol.pm` |
| credential | 6 | 5 | 0 | `.github/ubuntu/clickhouse.sh` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 188 | 37 | 1 | `t/log.t` |
| ui | 12 | 7 | 0 | `lib/App/Sqitch/Command/add.pm` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lib/sqitch-environment.pod` (Hits: 31)
- `lib/App/Sqitch.pm` (Hits: 16)
- `lib/App/Sqitch/Command.pm` (Hits: 14)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **X.pm** (`lib/App/Sqitch/X.pm`) — 49 inbound connections
2. **TestConfig.pm** (`t/lib/TestConfig.pm`) — 48 inbound connections
3. **Sqitch.pm** (`lib/App/Sqitch.pm`) — 46 inbound connections
4. **Types.pm** (`lib/App/Sqitch/Types.pm`) — 33 inbound connections
5. **Target.pm** (`lib/App/Sqitch/Target.pm`) — 32 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **engine.t** (`t/engine.t`) — 43 outbound dependencies
2. **Sqitch.pm** (`lib/App/Sqitch.pm`) — 34 outbound dependencies
3. **clickhouse.t** (`t/clickhouse.t`) — 31 outbound dependencies
4. **command.t** (`t/command.t`) — 31 outbound dependencies
5. **plan.t** (`t/plan.t`) — 31 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_parse` **(Many-Argument Workhorses)** (@ `lib/App/Sqitch/Plan.pm`) -> Impact: **213.7** | LOC: 339
- `run` **(Many-Argument Workhorses)** (@ `t/lib/DBIEngineTest.pm`) -> Impact: **200.0** | LOC: 1830
- `check_changes` **(Many-Argument Workhorses)** (@ `lib/App/Sqitch/Plan.pm`) -> Impact: **61.1** | LOC: 103
- `log_deploy_change` **(Compute Cores)** (@ `lib/App/Sqitch/Engine/firebird.pm`) -> Impact: **56.8** | LOC: 97
- `parse_args` **(Many-Argument Workhorses)** (@ `lib/App/Sqitch/Command.pm`) -> Impact: **55.0** | LOC: 95
- `_log_event` **(Many-Argument Workhorses)** (@ `lib/App/Sqitch/Role/DBIEngine.pm`) -> Impact: **47.3** | LOC: 47
- `write_config` **(Compute Cores)** (@ `lib/App/Sqitch/Command/init.pm`) -> Impact: **46.5** | LOC: 138
- `execute` **(Many-Argument Workhorses)** (@ `lib/App/Sqitch/Command/show.pm`) -> Impact: **45.6** | LOC: 73
- `BUILDARGS` **(Many-Argument Workhorses)** (@ `lib/App/Sqitch/Target.pm`) -> Impact: **43.2** | LOC: 102
- `revert` **(Many-Argument Workhorses)** (@ `lib/App/Sqitch/Engine.pm`) -> Impact: **42.2** | LOC: 128

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `t` | 56 | 3200.72 | 8.8% | 1.49% |
| `lib/App/Sqitch/Engine` | 20 | 2789.74 | 11.26% | 48.92% |
| `lib/App/Sqitch` | 9 | 2073.24 | 18.3% | 4.83% |
| `lib` | 58 | 1731.68 | 10.79% | 0.0% |
| `lib/App/Sqitch/Command` | 20 | 1640.66 | 15.34% | 12.11% |
| `lib/App/Sqitch/Role` | 5 | 857.24 | 24.11% | 20.7% |
| `t/lib/upgradable_registries` | 10 | 736.74 | 9.6% | 0.0% |
| `lib/App/Sqitch/Plan` | 8 | 534.6 | 14.38% | 13.0% |
| `t/lib` | 4 | 461.74 | 19.89% | 0.0% |
| `lib/App` | 1 | 284.58 | 19.9% | 11.23% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/App/Sqitch/Engine/cockroach.pm` -> **99.9874%** Exposure
- `lib/App/Sqitch/Engine/snowflake.pm` -> **99.8388%** Exposure
- `lib/App/Sqitch/Engine/sqlite.pm` -> **99.7725%** Exposure
- `lib/App/Sqitch/Engine/oracle.pm` -> **99.3157%** Exposure
- `lib/App/Sqitch/Engine/pg.pm` -> **99.0137%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/sqitch-check.pod` -> **99.9914%** Exposure
- `lib/sqitch-upgrade.pod` -> **99.9868%** Exposure
- `lib/sqitch-init.pod` -> **99.9465%** Exposure
- `lib/sqitch-rebase-usage.pod` -> **99.9254%** Exposure
- `lib/App/Sqitch/Role/TargetConfigCommand.pm` -> **99.868%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/App/Sqitch/Engine/oracle.pm` -> **32** Orphaned Functions | **0** Duplicates
- `lib/App/Sqitch/Engine/exasol.pm` -> **31** Orphaned Functions | **0** Duplicates
- `lib/App/Sqitch/Engine/pg.pm` -> **30** Orphaned Functions | **0** Duplicates
- `lib/App/Sqitch/Engine/vertica.pm` -> **30** Orphaned Functions | **0** Duplicates
- `lib/App/Sqitch/Engine/firebird.pm` -> **26** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1663` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/App/Sqitch/Engine.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.383)
- **Top Global Matches:** file_cluster_15: 6.383, file_cluster_11: 8.319, file_cluster_4: 8.498
- **Magnitude:** 783.16 | **LOC:** 2795 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 7.662; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (53.7%), Guard Balance (formerly Safety Score) (51.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `revert` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `deploy` **(Many-Argument Workhorses)** (Impact: 38.4)
  * `_verify_changes` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `check_deploy_dependencies` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `_load_changes` **(Compute Cores)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 564`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 45`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 69`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.662
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.06891
  * `Imports (Out-Degree: 2):` Algorithm::Backoff::Exponential, App::Sqitch::Types, App::Sqitch::X, List::MoreUtils, List::Util, Locale::TextDomain, Moo, Path::Class...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/App/Sqitch/Plan.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.936)
- **Top Global Matches:** file_cluster_4: 5.936, file_cluster_15: 10.654, file_cluster_6: 10.659
- **Magnitude:** 727.16 | **LOC:** 1631 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **20**; blast radius 15.754; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.6%), Complexity Load (formerly Cognitive Load) (46.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(Many-Argument Workhorses)** (Impact: 213.7)
  * `check_changes` **(Many-Argument Workhorses)** (Impact: 61.1)
  * `search_changes` **(Compute Cores)** (Impact: 39.4)
  * `write_to` **(Many-Argument Workhorses)** (Impact: 36.6)
  * `_check_dependencies` **(Compute Cores)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 231`, Structural Keywords (return/def/void/export) `structural_boundaries: 319`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 70`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 29`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.754
  * `Betweenness (structural):` 0.005697 | `Closeness (structural):` 0.116294
  * `Imports (Out-Degree: 10):` App::Sqitch::DateTime, App::Sqitch::Plan::Blank, App::Sqitch::Plan::Change, App::Sqitch::Plan::ChangeList, App::Sqitch::Plan::Depend, App::Sqitch::Plan::LineList, App::Sqitch::Plan::Pragma, App::Sqitch::Plan::Tag...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `lib/App/Sqitch/Role/DBIEngine.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.853)
- **Top Global Matches:** file_cluster_4: 5.853, file_cluster_15: 8.647, file_cluster_11: 9.791
- **Magnitude:** 531.3 | **LOC:** 1178 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.2%), Guard Balance (formerly Safety Score) (54.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%), Complexity Load (formerly Cognitive Load) (26.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_log_event` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `change_id_for` **(Compute Cores)** (Impact: 38.1)
  * `search_events` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `log_deploy_change` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `register_project` **(Compute Cores)** (Impact: 27.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 329`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` App::Sqitch::DateTime, App::Sqitch::X, DBI, Locale::TextDomain, Moo::Role, Try::Tiny, namespace::autoclean, strict...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Engine/firebird.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.469)
- **Top Global Matches:** file_cluster_4: 6.469, file_cluster_15: 8.375, file_cluster_11: 9.346
- **Magnitude:** 440.8 | **LOC:** 1024 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (92.4%), Mutation Surface (formerly State Flux) (91.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `log_deploy_change` **(Compute Cores)** (Impact: 56.8)
  * `search_events` **(Many-Argument Workhorses)** (Impact: 40.7)
  * `change_id_for` **(Compute Cores)** (Impact: 36.4)
  * `default_client` **(Defensive Guards)** (Impact: 19.5)
  * `change_offset_from_id` **(Many-Argument Workhorses)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 309`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 33`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 24`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` App::Sqitch::DateTime, App::Sqitch::Plan::Change, App::Sqitch::Types, App::Sqitch::X, File::Basename, File::Temp, Locale::TextDomain, Moo...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Engine/oracle.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.168)
- **Top Global Matches:** file_cluster_15: 5.168, file_cluster_11: 6.353, file_cluster_16: 7.704
- **Magnitude:** 409.34 | **LOC:** 840 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Mutation Surface (formerly State Flux) (97.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_log_event` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `search_events` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* # Override for special handling of regular the expression operator and # LIMIT/OFFSET.
  * `_script` **(Compute Cores)** (Impact: 23.6)
  * `change_offset_from_id` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `_cid` **(Defensive Guards)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 38`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 21`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` App::Sqitch::DateTime, App::Sqitch::Plan::Change, App::Sqitch::Types, App::Sqitch::X, DBI, File::Temp, IPC::Run3, List::Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Engine/clickhouse.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.159)
- **Top Global Matches:** file_cluster_15: 6.159, file_cluster_11: 7.379, file_cluster_16: 8.281
- **Magnitude:** 409.28 | **LOC:** 927 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.3%), Mutation Surface (formerly State Flux) (91.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_log_event` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* # Override to query for existing tags separately.
  * `_setup_uri` **(Compute Cores)** (Impact: 39.0)
  * `_conn_cfg` **(Compute Cores)** (Impact: 25.6)
    * *Intent:* # Connection name defaults to host name from url, or else hostname from config # or else localhost. ...
  * `_load_cli` **(Compute Cores)** (Impact: 22.8)
  * `default_client` **(Defensive Guards)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 264`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 16`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` App::Sqitch::Plan::Change, App::Sqitch::Types, App::Sqitch::X, List::MoreUtils, Locale::TextDomain, Moo, Path::Class, Scalar::Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/engine.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.316)
- **Top Global Matches:** file_cluster_11: 6.316, file_cluster_15: 6.827, file_cluster_2: 7.806
- **Magnitude:** 371.26 | **LOC:** 3749 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **43**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (62.6%), Connectivity (formerly Api Exposure) (52.3%), Guard Balance (formerly Safety Score) (48.2%), Complexity Load (formerly Cognitive Load) (11.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `current_state` **(Annotated & Test Methods)** (Impact: 2.0)
  * `begin_work` **(Compute Cores)** (Impact: 2.0)
  * `finish_work` **(Compute Cores)** (Impact: 2.0)
  * `are_deployed_changes` **(Parameter Forwarders)** (Impact: 1.5)
  * `change_id_for` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 18 instances
* *Manual Memory Allocation (weighted view):* 166
* *State Mutation (weighted view):* 240
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 204`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 28`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 376`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` App::Sqitch, App::Sqitch::DateTime, App::Sqitch::Plan, App::Sqitch::Target, App::Sqitch::X, Clone, ID, List::Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/lib/DBIEngineTest.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.051)
- **Top Global Matches:** file_cluster_4: 7.051, file_cluster_15: 9.248, file_cluster_11: 10.206
- **Magnitude:** 360.76 | **LOC:** 2125 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **24**; blast radius 6.485; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (52.3%), Guard Balance (formerly Safety Score) (47.9%), Mutation Surface (formerly State Flux) (31.8%), Complexity Load (formerly Cognitive Load) (9.1%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 200.0)
  * `dt_for_event` **(Compute Cores)** (Impact: 8.0)
  * `all_events` **(Type Conversions)** (Impact: 6.5)
  * `get_dependencies` **(Parameter Forwarders)** (Impact: 3.9)
  * `all` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 51`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 14`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Test Assertions `test: 132`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.485
  * `Betweenness (structural):` 0.000159 | `Closeness (structural):` 0.035211
  * `Imports (Out-Degree: 2):` Carp, Digest::SHA, File::Temp, Locale::TextDomain, Path::Class, Test::Exception, Test::File, Test::More...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `t/lib/upgradable_registries/firebird.sql` (POSTGRESQL | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.203)
- **Top Global Matches:** file_cluster_2: 4.203, file_cluster_17: 6.016, file_cluster_15: 6.894
- **Magnitude:** 289.92 | **LOC:** 328 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.4%), Guard Balance (formerly Safety Score) (56.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 54`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.888)
- **Top Global Matches:** file_cluster_15: 5.888, file_cluster_12: 7.342, file_cluster_10: 7.66
- **Magnitude:** 284.58 | **LOC:** 929 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **46** in-repo importer(s); it depends on **34**; blast radius 30.607; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (70.8%), Guard Balance (formerly Safety Score) (54.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spool` **(Compute Cores)** (Impact: 19.3)
  * `_find_cmd` **(Compute Cores)** (Impact: 18.6)
  * `_parse_core_opts` **(Compute Cores)** (Impact: 18.0)
  * `prompt` **(Compute Cores)** (Impact: 17.6)
  * `ask_yes_no` **(Compute Cores)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 243`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 21`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 26`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.607
  * `Betweenness (structural):` 0.006645 | `Closeness (structural):` 0.162045
  * `Imports (Out-Degree: 6):` App::Sqitch::Command, App::Sqitch::Command::help, App::Sqitch::Config, App::Sqitch::Plan, App::Sqitch::Types, App::Sqitch::X, Config, Encode...
  * `Imported By (In-Degree: 46):` (Excluded from Brief to save tokens)

### `lib/App/Sqitch/Command/add.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.326)
- **Top Global Matches:** file_cluster_6: 7.326, file_cluster_8: 9.798, file_cluster_4: 15.207
- **Magnitude:** 253.66 | **LOC:** 567 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 2.767; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Many-Argument Workhorses)** (Impact: 39.0)
  * `execute` **(Compute Cores)** (Impact: 30.3)
  * `all_templates` **(Compute Cores)** (Impact: 27.5)
  * `_parse_opts` **(Many-Argument Workhorses)** (Impact: 26.2)
    * *Intent:* # Override to convert multiple vars to an array.
  * `_add` **(Many-Argument Workhorses)** (Impact: 16.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.767
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.003521
  * `Imports (Out-Degree: 2):` App::Sqitch::Types, App::Sqitch::X, Clone, List::Util, Locale::TextDomain, Moo, Path::Class, Template...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/App/Sqitch/Engine/vertica.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.76)
- **Top Global Matches:** file_cluster_15: 4.76, file_cluster_11: 5.619, file_cluster_16: 7.657
- **Magnitude:** 224.14 | **LOC:** 581 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.2%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (54.9%), Guard Balance (formerly Safety Score) (51.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_cid` **(Defensive Guards)** (Impact: 14.3)
  * `_deployed_changes` **(Compute Cores)** (Impact: 10.9)
  * `_dsn` **(Compute Cores)** (Impact: 10.4)
  * `change_offset_from_id` **(Compute Cores)** (Impact: 9.2)
  * `_select_state` **(Compute Cores)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 9 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 19`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` App::Sqitch::DateTime, App::Sqitch::Types, App::Sqitch::X, DBI, File::Temp, Locale::TextDomain, Moo, Path::Class...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Role/TargetConfigCommand.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.893)
- **Top Global Matches:** file_cluster_8: 5.893, file_cluster_6: 12.949, file_cluster_4: 21.631
- **Magnitude:** 223.04 | **LOC:** 554 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `config_target` **(Compute Cores)** (Impact: 34.1)
  * `write_plan` **(Many-Argument Workhorses)** (Impact: 33.1)
  * `directories_for` **(Compute Cores)** (Impact: 17.2)
  * `mkdirs` **(Compute Cores)** (Impact: 11.0)
  * `BUILD` **(Defensive Guards)** (Impact: 10.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` App::Sqitch::Plan, App::Sqitch::Target, App::Sqitch::Types, App::Sqitch::X, File::Path, List::Util, Locale::TextDomain, Moo::Role...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Command.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.986)
- **Top Global Matches:** file_cluster_4: 5.986, file_cluster_15: 9.183, file_cluster_11: 10.475
- **Magnitude:** 222.54 | **LOC:** 798 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 6.62; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_args` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `_pod2usage` **(Compute Cores)** (Impact: 17.1)
  * `_parse_opts` **(Compute Cores)** (Impact: 11.2)
  * `_mkpath` **(Compute Cores)** (Impact: 5.9)
  * `command` **(Type Conversions)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 11`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.62
  * `Betweenness (structural):` 0.000523 | `Closeness (structural):` 0.084507
  * `Imports (Out-Degree: 3):` App::Sqitch::Target, App::Sqitch::Types, App::Sqitch::X, File::Basename, File::Path, Hash::Merge, Locale::TextDomain, Moo...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `t/plan.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.137)
- **Top Global Matches:** file_cluster_15: 6.137, file_cluster_11: 6.662, file_cluster_2: 7.827
- **Magnitude:** 212.48 | **LOC:** 2062 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **31**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (57.4%), Guard Balance (formerly Safety Score) (52.3%), Connectivity (formerly Api Exposure) (35.8%), Complexity Load (formerly Cognitive Load) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `change` **(Compute Cores)** (Impact: 15.7)
  * `prag` **(I/O & Config Routines)** (Impact: 9.7)
  * `tag` **(Compute Cores)** (Impact: 5.0)
  * `ts` **(Parameter Forwarders)** (Impact: 3.5)
  * `blank` **(I/O & Config Routines)** (Impact: 3.4)
    * *Intent:* # Set up some some utility functions for creating changes.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 14 instances
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 93`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 10`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` App::Sqitch, App::Sqitch::DateTime, App::Sqitch::Target, Encode, File::Path, Locale::TextDomain, MockOutput, Path::Class...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Engine/exasol.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.26)
- **Top Global Matches:** file_cluster_15: 5.26, file_cluster_11: 5.879, file_cluster_16: 7.889
- **Magnitude:** 204.92 | **LOC:** 590 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (70.4%), Guard Balance (formerly Safety Score) (53.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `change_offset_from_id` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* # LIMIT / OFFSET in Exasol doesn't seem to play nice in the original query with # JOIN and GROUP BY;...
  * `_cid` **(Defensive Guards)** (Impact: 14.3)
  * `_file_for_script` **(Compute Cores)** (Impact: 10.9)
  * `_capture` **(Compute Cores)** (Impact: 8.5)
  * `_limit_offset` **(Compute Cores)** (Impact: 8.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 17`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` App::Sqitch::DateTime, App::Sqitch::Plan::Change, App::Sqitch::Types, App::Sqitch::X, DBI, File::Temp, IPC::Run3, List::Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Target.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.03)
- **Top Global Matches:** file_cluster_3: 6.03, file_cluster_8: 20.257, file_cluster_6: 33.199
- **Magnitude:** 190.24 | **LOC:** 869 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **10**; blast radius 18.983; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BUILDARGS` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `all_targets` **(Compute Cores)** (Impact: 35.2)
  * `_fetch` **(Compute Cores)** (Impact: 7.4)
  * `target` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.983
  * `Betweenness (structural):` 0.000952 | `Closeness (structural):` 0.104114
  * `Imports (Out-Degree: 3):` App::Sqitch::Engine, App::Sqitch::Types, App::Sqitch::X, Locale::TextDomain, Moo, Path::Class, URI::db, namespace::autoclean...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `lib/App/Sqitch/Engine/mysql.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.013)
- **Top Global Matches:** file_cluster_15: 6.013, file_cluster_11: 6.524, file_cluster_10: 7.501
- **Magnitude:** 174.84 | **LOC:** 638 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (93.6%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (58.4%), Guard Balance (formerly Safety Score) (50.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_cid` **(Defensive Guards)** (Impact: 16.6)
  * `_prepare_to_log` **(Compute Cores)** (Impact: 9.1)
  * `_prepare_registry_file` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* # Prepares $file for execution, editing its contents for various MySQL # configurations.
  * `_create_check_function` **(Defensive Guards)** (Impact: 7.1)
  * `run_upgrade` **(Compute Cores)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 14`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` App::Sqitch::Plan::Change, App::Sqitch::Types, App::Sqitch::X, File::Temp, List::MoreUtils, Locale::TextDomain, Moo, MySQL::Config...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Command/config.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.264)
- **Top Global Matches:** file_cluster_15: 5.264, file_cluster_16: 7.776, file_cluster_2: 8.115
- **Magnitude:** 171.86 | **LOC:** 667 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.7%), Guard Balance (formerly Safety Score) (48.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%), Mutation Surface (formerly State Flux) (15.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_regex` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `configure` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `_set` **(Many-Argument Workhorses)** (Impact: 13.4)
  * `rename_section` **(Defensive Guards)** (Impact: 12.9)
  * `get` **(Defensive Guards)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` App::Sqitch::Types, App::Sqitch::X, File::Basename, File::Path, List::Util, Locale::TextDomain, Moo, Path::Class...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/sqitch-configuration.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.713)
- **Top Global Matches:** file_cluster_2: 4.713, file_cluster_13: 4.987, file_cluster_17: 6.48
- **Magnitude:** 170.88 | **LOC:** 1038 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Guard Balance (formerly Safety Score) (61.5%), Complexity Load (formerly Cognitive Load) (23.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 123`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Engine/snowflake.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.272)
- **Top Global Matches:** file_cluster_15: 5.272, file_cluster_11: 5.696, file_cluster_10: 7.589
- **Magnitude:** 158.72 | **LOC:** 777 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_cid` **(Defensive Guards)** (Impact: 14.3)
  * `_limit_offset` **(Compute Cores)** (Impact: 8.4)
  * `_host` **(Compute Cores)** (Impact: 7.4)
  * `destination` **(Compute Cores)** (Impact: 6.3)
  * `run_upgrade` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* # Determines whether we can create a schema and, if so, executes $file. # Otherwise creates and exec...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 12`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` App::Sqitch::DateTime, App::Sqitch::Types, App::Sqitch::X, DBI, File::Temp, Locale::TextDomain, Moo, Path::Class...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/config.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.887)
- **Top Global Matches:** file_cluster_2: 4.887, file_cluster_10: 6.033, file_cluster_17: 6.285
- **Magnitude:** 157.82 | **LOC:** 1162 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.6%), Guard Balance (formerly Safety Score) (50.7%), Complexity Load (formerly Cognitive Load) (9.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 6`
* *Risk/State:* State Mutation `state_mutation: 124`
* *Architecture:* Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 106`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` App::Sqitch, File::Path, File::Spec, Locale::TextDomain, Path::Class, Test::Exception, Test::MockModule, Test::More...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Plan/ChangeList.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.43)
- **Top Global Matches:** file_cluster_15: 5.43, file_cluster_13: 7.738, file_cluster_16: 7.867
- **Magnitude:** 155.62 | **LOC:** 434 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.621; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_index_of` **(Compute Cores)** (Impact: 14.2)
  * `first_index_of` **(Compute Cores)** (Impact: 12.6)
  * `index_of` **(Compute Cores)** (Impact: 11.0)
  * `_first_index_of` **(Compute Cores)** (Impact: 6.8)
  * `_offset` **(Compute Cores)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.621
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.077071
  * `Imports (Out-Degree: 1):` App::Sqitch::X, List::Util, Locale::TextDomain, strict, utf8
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/App/Sqitch/Engine/pg.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.346)
- **Top Global Matches:** file_cluster_15: 5.346, file_cluster_11: 5.79, file_cluster_16: 7.879
- **Magnitude:** 153.74 | **LOC:** 574 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 2.282; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_run_registry_file` **(Compute Cores)** (Impact: 14.6)
  * `destination` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* # VERSION
  * `wait_lock` **(Compute Cores)** (Impact: 6.8)
    * *Intent:* # Override to try to acquire a lock on a constant number, waiting for the lock # until timeout.
  * `_no_table_error` **(Compute Cores)** (Impact: 6.8)
  * `log_revert_change` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* # Override to take advantage of the RETURNING expression, and to save tags as # an array rather than...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 5 instances
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` App::Sqitch::DateTime, App::Sqitch::Plan::Change, App::Sqitch::Types, App::Sqitch::X, DBI, File::Temp, List::Util, Locale::TextDomain...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Sqitch/Plan/Change.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.877)
- **Top Global Matches:** file_cluster_15: 4.877, file_cluster_10: 6.587, file_cluster_2: 7.063
- **Magnitude:** 134.5 | **LOC:** 671 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 7.339; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.0%), Mutation Surface (formerly State Flux) (32.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `note_prompt` **(Compute Cores)** (Impact: 6.1)
  * `script_file` **(Parameter Forwarders)** (Impact: 3.9)
  * `format_content` **(Parameter Forwarders)** (Impact: 3.3)
  * `deploy_dir` **(Parameter Forwarders)** (Impact: 3.2)
  * `_deploy_hash` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.339
  * `Betweenness (structural):` 0.000647 | `Closeness (structural):` 0.086822
  * `Imports (Out-Degree: 3):` App::Sqitch::DateTime, App::Sqitch::Plan::Depend, App::Sqitch::Types, Digest::SHA, Encode, Locale::TextDomain, Moo, namespace::autoclean...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `t/vertica.t` (PERL) | Magnitude: 66.36 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 183), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Variable Declarations (core_var_decl: 24), Global State (globals: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `t/x.t` (PERL) | Magnitude: 26.48 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Defensive Checks (assert/try/guards) (safety: 9), Global State (globals: 8)
- `t/firebird.t` (PERL) | Magnitude: 69.06 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 260), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Variable Declarations (core_var_decl: 34), Global State (globals: 33)
- `xt/locale/test-cli.t` (PERL) | Magnitude: 0.02 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Process Exit, Eval & Shell Execution (high_risk_execution: 7), Bitwise Operations (bitwise_ops: 6)
- `lib/sqitch-log.pod` (PERL) | Magnitude: 42.64 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 73), Space Indentation (indent_spaces: 52), Branches & Conditionals (branch: 28), Math & Scientific Calls (scientific: 16)
- `t/dbiengine_role.t` (PERL) | Magnitude: 23.22 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 27), State Mutation (state_mutation: 6), Imports & Includes (import: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/App/Sqitch/Engine.pm` -> **David E. Wheeler** (100.0% isolated ownership) | Magnitude: 783.16
- `lib/App/Sqitch/Plan.pm` -> **David E. Wheeler** (100.0% isolated ownership) | Magnitude: 727.16
- `lib/App/Sqitch/Role/DBIEngine.pm` -> **David E. Wheeler** (100.0% isolated ownership) | Magnitude: 531.3
- `lib/App/Sqitch/Engine/firebird.pm` -> **David E. Wheeler** (100.0% isolated ownership) | Magnitude: 440.8
- `lib/App/Sqitch/Engine/oracle.pm` -> **David E. Wheeler** (100.0% isolated ownership) | Magnitude: 409.34

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/App/Sqitch/Plan.pm` -> **Severity: 0.556** (Bridge: 0.0057 * Flux: 97.5479%)
- `lib/App/Sqitch.pm` -> **Severity: 0.47** (Bridge: 0.0066 * Flux: 70.792%)
- `lib/App/Sqitch/Target.pm` -> **Severity: 0.092** (Bridge: 0.001 * Flux: 97.0578%)
- `lib/App/Sqitch/Command.pm` -> **Severity: 0.051** (Bridge: 0.0005 * Flux: 97.5084%)
- `lib/App/Sqitch/Plan/Depend.pm` -> **Severity: 0.028** (Bridge: 0.0006 * Flux: 46.609%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/App/Sqitch/X.pm` -> **Severity: 11.286** (Embedded: 0.2301 * Error Risk: 49.0534%)
- `t/lib/TestConfig.pm` -> **Severity: 9.353** (Embedded: 0.169 * Error Risk: 55.3367%)
- `lib/App/Sqitch.pm` -> **Severity: 8.802** (Embedded: 0.162 * Error Risk: 54.317%)
- `lib/App/Sqitch/Config.pm` -> **Severity: 7.181** (Embedded: 0.1461 * Error Risk: 49.1399%)
- `lib/App/Sqitch/Plan.pm` -> **Severity: 6.586** (Embedded: 0.1163 * Error Risk: 56.6301%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/App/Sqitch/X.pm` -> **Severity: 12375.0** (Blast Radius: 123.75 * Doc Risk: 100.0%)
- `t/lib/TestConfig.pm` -> **Severity: 3172.2** (Blast Radius: 31.722 * Doc Risk: 100.0%)
- `lib/App/Sqitch.pm` -> **Severity: 3060.7** (Blast Radius: 30.607 * Doc Risk: 100.0%)
- `lib/App/Sqitch/Config.pm` -> **Severity: 2702.2** (Blast Radius: 27.022 * Doc Risk: 100.0%)
- `lib/App/Sqitch/Target.pm` -> **Severity: 1898.3** (Blast Radius: 18.983 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4438 call pairs -- scoped 1.3%, unique 0.0%, ambiguous 4.3%, external 94.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 4271 | 1.4% | 0.0% | 4.1% | 94.5% |
| postgresql | 102 | 0.0% | 0.0% | 16.7% | 83.3% |
| shell | 64 | 0.0% | 0.0% | 0.0% | 100.0% |
| db2_sql | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 83 source files by call graph, 0 headers by include count, 202 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/App/Sqitch/Target.pm` | 20 | 23 | 0 |
| `lib/App/Sqitch/DateTime.pm` | 3 | 3 | 3 |
| `lib/App/Sqitch/Command.pm` | 1 | 1 | 0 |
| `lib/App/Sqitch/Command/help.pm` | 1 | 1 | 0 |
| `lib/App/Sqitch/Config.pm` | 1 | 1 | 0 |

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
