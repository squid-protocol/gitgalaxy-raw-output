# ARCHITECTURAL_BRIEF: Rex
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/RexOps/Rex.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 469 analyzed artifact(s), 42571 LOC.
- **Load-bearing artifact:** `lib/Rex/Logger.pm` -- 130 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/Rex.pm` -- pulls in 36 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/Rex/Config.pm` at magnitude 822.82 (structural weight, not risk).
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
| Total Artifacts | 515 |
| Analyzed Artifacts (Scanned) | 469 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 46 |
| Total LOC | 42571 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 91.1% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4619 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1891 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 11.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.0202 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 44 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 437 | 41871 | 93.2% |
| YAML | 11 | 459 | 2.3% |
| PLAINTEXT | 10 | 0 | 2.1% |
| MARKDOWN | 3 | 0 | 0.6% |
| SHELL | 3 | 217 | 0.6% |
| ELIXIR | 2 | 13 | 0.4% |
| XML | 2 | 0 | 0.4% |
| JAVASCRIPT | 1 | 11 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 469 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 18%, Compute Cores Files 17%, Large Core Modules (3) 17%, Type Conversions Files 14%, Parameter Forwarders Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 456 | 97.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 13 | 2.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 46*

**Composition by Extension & Reason:**
- `no_extension`: 11x Unsupported Format (.undeterminable), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2047 LOC)
- `.out1`: 3x Excluded (Unsupported Extension: '.out1')
- `.out2`: 3x Excluded (Unsupported Extension: '.out2')
- `.ini`: 2x Excluded (Unsupported Extension: '.ini')
- `.out3`: 2x Excluded (Unsupported Extension: '.out3')
- `.rex`: 2x Excluded (Unsupported Extension: '.rex')
- `.stderr`: 2x Excluded (Unsupported Extension: '.stderr')
- `.stdout`: 2x Excluded (Unsupported Extension: '.stdout')
- `.skip`: 1x Excluded (Unsupported Extension: '.SKIP')
- `.ppd`: 1x Excluded (Unsupported Extension: '.ppd')
- `.args`: 1x Excluded (Unsupported Extension: '.args')
- `.tpl`: 1x Excluded (Unsupported Extension: '.tpl')
- `.t`: 1x Excluded (Machine-Generated Source Code Signature: 62 LOC)
- `.ex2`: 1x Excluded (Unsupported Extension: '.ex2')
- `.out4`: 1x Excluded (Unsupported Extension: '.out4')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 21.7 | 10.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 83.6 | 37.0 | 49.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 31.5 | 26.6 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.7 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 99.0 | 7.1 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 49.7 | 50.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 82.9 | 0.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 69.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 922 | 262 | 4 | `lib/Rex/Cloud/Amazon.pm` |
| cleanup | 125 | 65 | 1 | `lib/Rex/Hardware/Host.pm` |
| guards | 1038 | 436 | 3 | `lib/Rex/Commands/File.pm` |
| danger | 850 | 211 | 4 | `bin/rexify` |
| concurrency | 48 | 21 | 0 | `lib/Rex/Cloud/OpenStack.pm` |
| connectivity | 1893 | 357 | 9 | `lib/Rex/Config.pm` |
| io | 210 | 102 | 2 | `bin/rexify` |
| crypto | 0 | 0 | 0 | - |
| ipc | 102 | 36 | 0 | `bin/rexify` |
| time | 65 | 27 | 0 | `lib/Rex/Output/JUnit.pm` |
| serialization | 4 | 4 | 0 | `bin/rexify` |
| regex | 1466 | 176 | 9 | `t/file.t` |
| events | 29 | 12 | 0 | `lib/Rex/Interface/Connection/OpenSSH.pm` |
| tests | 1188 | 100 | 5 | `t/cron.t` |
| docs | 521 | 78 | 2 | `lib/Rex/Config.pm` |
| debt | 266 | 41 | 0 | `bin/rexify` |
| mutation | 6442 | 376 | 37 | `lib/Rex/Commands/File.pm` |
| dead_code | 822 | 276 | 5 | `lib/Rex/Interface/Fs/Base.pm` |
| credential | 6 | 4 | 0 | `lib/Rex/Commands/User.pm` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 29 | 12 | 0 | `lib/Rex/Resource/firewall/Provider/ufw.pm` |
| ui | 355 | 16 | 0 | `lib/Rex/Virtualization/LibVirt/create.pm` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `bin/rexify` (Hits: 11)
- `t/network_linux.t` (Hits: 7)
- `lib/Rex/User/Linux.pm` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Logger.pm** (`lib/Rex/Logger.pm`) — 130 inbound connections
2. **Run.pm** (`lib/Rex/Helper/Run.pm`) — 120 inbound connections
3. **Config.pm** (`lib/Rex/Config.pm`) — 83 inbound connections
4. **Commands.pm** (`lib/Rex/Commands.pm`) — 77 inbound connections
5. **Fs.pm** (`lib/Rex/Commands/Fs.pm`) — 53 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Rex.pm** (`lib/Rex.pm`) — 36 outbound dependencies
2. **CLI.pm** (`lib/Rex/CLI.pm`) — 27 outbound dependencies
3. **rexify** (`bin/rexify`) — 25 outbound dependencies
4. **File.pm** (`lib/Rex/Commands/File.pm`) — 24 outbound dependencies
5. **Task.pm** (`lib/Rex/Task.pm`) — 21 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `import` **(Many-Argument Workhorses)** (@ `lib/Rex.pm`) -> Impact: **166.6** | LOC: 411
- `augeas` **(Many-Argument Workhorses)** (@ `lib/Rex/Commands/Augeas.pm`) -> Impact: **152.5** | LOC: 313
- `file` **(Many-Argument Workhorses)** (@ `lib/Rex/Commands/File.pm`) -> Impact: **146.2** | LOC: 361
- `__run__` **(Many-Argument Workhorses)** (@ `lib/Rex/CLI.pm`) -> Impact: **139.3** | LOC: 327
- `run` **(Many-Argument Workhorses)** (@ `lib/Rex/Commands/Run.pm`) -> Impact: **134.3** | LOC: 181
  * *Intent:* # so that it is possible to get for example the output of an apt-get update # that is called through >> install "foo" <<
- `sync` **(Many-Argument Workhorses)** (@ `lib/Rex/Commands/Rsync.pm`) -> Impact: **121.0** | LOC: 270
- `_parse` **(Many-Argument Workhorses)** (@ `lib/Rex/Template/NG.pm`) -> Impact: **115.9** | LOC: 170
- `create_user` **(Many-Argument Workhorses)** (@ `lib/Rex/User/Linux.pm`) -> Impact: **109.9** | LOC: 198
- `install` **(Many-Argument Workhorses)** (@ `lib/Rex/Commands/Pkg.pm`) -> Impact: **105.9** | LOC: 207
- `create_task` **(Many-Argument Workhorses)** (@ `lib/Rex/TaskList/Base.pm`) -> Impact: **87.6** | LOC: 193

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/Rex/Commands` | 34 | 4638.06 | 22.71% | 1.0% |
| `lib/Rex` | 34 | 3926.4 | 32.9% | 46.35% |
| `t` | 81 | 1659.62 | 7.98% | 0.74% |
| `lib/Rex/User` | 7 | 1083.5 | 45.42% | 52.47% |
| `lib/Rex/Pkg` | 16 | 988.02 | 30.09% | 74.5% |
| `lib/Rex/Virtualization/LibVirt` | 18 | 794.7 | 19.74% | 35.58% |
| `lib/Rex/Hardware/Network` | 6 | 766.76 | 35.59% | 47.46% |
| `lib/Rex/Helper` | 13 | 725.1 | 41.76% | 25.1% |
| `lib/Rex/Interface/Fs` | 6 | 716.8 | 20.69% | 64.95% |
| `lib/Rex/Cloud` | 4 | 617.56 | 32.85% | 69.89% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/Rex/Cloud/Base.pm` -> **100.0%** Exposure
- `lib/Rex/Interface/Connection/Base.pm` -> **100.0%** Exposure
- `lib/Rex/Interface/Connection/Fake.pm` -> **100.0%** Exposure
- `lib/Rex/Helper/File/Stat.pm` -> **99.9999%** Exposure
- `lib/Rex/Helper/File/Stat/Unix.pm` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/Rex/Fork/Manager.pm` -> **100.0%** Exposure
- `lib/Rex/Hardware/Network/Linux.pm` -> **100.0%** Exposure
- `lib/Rex/Hardware/Network/Solaris.pm` -> **100.0%** Exposure
- `lib/Rex/Hardware/VirtInfo.pm` -> **100.0%** Exposure
- `lib/Rex/Helper/DBI.pm` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/Rex/Interface/Fs/Base.pm` -> **21** Orphaned Functions | **0** Duplicates
- `lib/Rex/Cloud/Base.pm` -> **20** Orphaned Functions | **0** Duplicates
- `lib/Rex/Interface/Connection/Base.pm` -> **20** Orphaned Functions | **0** Duplicates
- `lib/Rex/Interface/Fs/HTTP.pm` -> **19** Orphaned Functions | **0** Duplicates
- `lib/Rex/Group/Entry/Server.pm` -> **18** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `lib/Rex/Commands/User.pm` -> **99.9906%** Exposure
- `lib/Rex.pm` -> **32.6362%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2848` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/Rex/Config.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.869)
- **Top Global Matches:** file_cluster_15: 4.869, file_cluster_11: 5.891, file_cluster_16: 7.623
- **Magnitude:** 822.82 | **LOC:** 1940 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **83** in-repo importer(s); it depends on **9**; blast radius 109.539; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.9%), Debt Markers (formerly Tech Debt) (18.9%)
- **Documentation Coverage:** 56.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_template_function` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `set` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `_parse_ssh_config` **(Compute Cores)** (Impact: 17.5)
  * `_register_set_handlers` **(Compute Cores)** (Impact: 15.6)
  * `get_tmp_dir` **(I/O & Config Routines)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 47 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 159`, Structural Keywords (return/def/void/export) `structural_boundaries: 481`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 105`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 128`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 109.539
  * `Betweenness (structural):` 0.026096 | `Closeness (structural):` 0.403724
  * `Imports (Out-Degree: 7):` Data::Dumper, Rex::Helper::File::Spec, Rex::Logger, Rex::Require, Rex::Template, Symbol, YAML, v5...
  * `Imported By (In-Degree: 83):` (Excluded from Brief to save tokens)

### `lib/Rex/Commands.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.89)
- **Top Global Matches:** file_cluster_4: 6.89, file_cluster_15: 7.2, file_cluster_11: 8.159
- **Magnitude:** 737.7 | **LOC:** 1970 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **77** in-repo importer(s); it depends on **17**; blast radius 26.45; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.1%), Complexity Load (formerly Cognitive Load) (27.1%)
- **Documentation Coverage:** 23.2558% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `task` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `needs` **(Compute Cores)** (Impact: 31.3)
  * `evaluate_hostname` **(Compute Cores)** (Impact: 30.5)
    * *Intent:* ######### private functions
  * `auth` **(Many-Argument Workhorses)** (Impact: 29.9)
  * `case` **(Compute Cores)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 202`, Structural Keywords (return/def/void/export) `structural_boundaries: 260`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.45
  * `Betweenness (structural):` 0.029274 | `Closeness (structural):` 0.327596
  * `Imports (Out-Degree: 12):` Carp, Rex, Rex::Config, Rex::Exporter, Rex::Helper::Misc, Rex::Logger, Rex::Profiler, Rex::Report...
  * `Imported By (In-Degree: 77):` (Excluded from Brief to save tokens)

### `lib/Rex/Commands/File.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.635)
- **Top Global Matches:** file_cluster_8: 6.635, file_cluster_6: 10.926, file_cluster_4: 19.412
- **Magnitude:** 730.16 | **LOC:** 1412 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **46** in-repo importer(s); it depends on **24**; blast radius 12.191; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.7%), Complexity Load (formerly Cognitive Load) (46.8%)
- **Documentation Coverage:** 7.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `file` **(Many-Argument Workhorses)** (Impact: 146.2)
  * `_append_or_update` **(Many-Argument Workhorses)** (Impact: 72.8)
  * `template` **(Many-Argument Workhorses)** (Impact: 53.9)
  * `extract` **(Compute Cores)** (Impact: 43.3)
  * `delete_lines_matching` **(Many-Argument Workhorses)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 288
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 102`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 15`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.191
  * `Betweenness (structural):` 0.012029 | `Closeness (structural):` 0.266091
  * `Imports (Out-Degree: 14):` Carp, Data::Dumper, Fcntl, File::Basename, Rex::CMDB, Rex::Commands::MD5, Rex::Commands::Upload, Rex::Config...
  * `Imported By (In-Degree: 46):` (Excluded from Brief to save tokens)

### `lib/Rex/Task.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.937)
- **Top Global Matches:** file_cluster_15: 5.937, file_cluster_4: 6.952, file_cluster_16: 8.158
- **Magnitude:** 519.24 | **LOC:** 1090 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **21**; blast radius 1.193; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.4%), Complexity Load (formerly Cognitive Load) (29.1%)
- **Documentation Coverage:** 3.9604% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 57.1)
  * `connect` **(Many-Argument Workhorses)** (Impact: 43.5)
  * `server` **(Compute Cores)** (Impact: 20.9)
  * `run_hook` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `get_connection_type` **(Compute Cores)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 48 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 64`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 50`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 49`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.193
  * `Betweenness (structural):` 0.000859 | `Closeness (structural):` 0.008547
  * `Imports (Out-Degree: 15):` Carp, Data::Dumper, Rex::Args, Rex::Commands, Rex::Group::Entry::Server, Rex::Hardware, Rex::Helper::Path, Rex::Helper::Run...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Rex.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.541)
- **Top Global Matches:** file_cluster_4: 7.541, file_cluster_15: 7.697, file_cluster_11: 8.672
- **Magnitude:** 505.58 | **LOC:** 1170 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **36**; blast radius 62.221; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (80.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%)
- **Documentation Coverage:** 74.4681% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `import` **(Many-Argument Workhorses)** (Impact: 166.6)
  * `search_module_path` **(Compute Cores)** (Impact: 19.7)
  * `connect` **(I/O & Config Routines)** (Impact: 9.8)
  * `deprecated` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `add_libstruct_to_inc` **(Compute Cores)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 67`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 24`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 62.221
  * `Betweenness (structural):` 0.07734 | `Closeness (structural):` 0.302227
  * `Imports (Out-Degree: 31):` Cwd, Data::Dumper, File::Basename, File::Spec, Rex::CMDB, Rex::Commands, Rex::Commands::Cron, Rex::Commands::Download...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `lib/Rex/Commands/Fs.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.936)
- **Top Global Matches:** file_cluster_4: 5.936, file_cluster_15: 8.27, file_cluster_11: 9.449
- **Magnitude:** 471.46 | **LOC:** 1211 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **53** in-repo importer(s); it depends on **16**; blast radius 12.311; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.0%), Complexity Load (formerly Cognitive Load) (31.5%)
- **Documentation Coverage:** 3.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mount` **(Many-Argument Workhorses)** (Impact: 68.0)
  * `mkdir` **(Compute Cores)** (Impact: 47.4)
  * `rename` **(Compute Cores)** (Impact: 28.1)
  * `umount` **(Compute Cores)** (Impact: 19.5)
  * `cp` **(Compute Cores)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 64`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 31`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.311
  * `Betweenness (structural):` 0.008098 | `Closeness (structural):` 0.269554
  * `Imports (Out-Degree: 11):` Data::Dumper, Fcntl, File::Basename, Rex::Commands, Rex::Commands::MD5, Rex::Exporter, Rex::Helper::File::Spec, Rex::Helper::Path...
  * `Imported By (In-Degree: 53):` (Excluded from Brief to save tokens)

### `lib/Rex/CLI.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.928)
- **Top Global Matches:** file_cluster_4: 6.928, file_cluster_15: 8.854, file_cluster_12: 10.05
- **Magnitude:** 405.62 | **LOC:** 850 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **27**; blast radius 2.13; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.1%), Complexity Load (formerly Cognitive Load) (52.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__run__` **(Many-Argument Workhorses)** (Impact: 139.3)
  * `load_rexfile` **(Compute Cores)** (Impact: 27.3)
  * `exit_rex` **(Compute Cores)** (Impact: 24.1)
  * `summarize` **(Compute Cores)** (Impact: 13.0)
  * `handle_lock_file` **(Compute Cores)** (Impact: 11.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 36 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 11
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 8`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.13
  * `Betweenness (structural):` 0.001499 | `Closeness (structural):` 0.012821
  * `Imports (Out-Degree: 8):` Cwd, Data::Dumper, English, File::Basename, FindBin, List::Util, Rex, Rex::Args...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `lib/Rex/Template/NG.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.647)
- **Top Global Matches:** file_cluster_8: 6.647, file_cluster_6: 17.062, file_cluster_3: 20.15
- **Magnitude:** 373.3 | **LOC:** 407 | **CtrlFlow:** 30.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 14.086; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(Many-Argument Workhorses)** (Impact: 115.9)
  * `parse` **(Many-Argument Workhorses)** (Impact: 51.1)
  * `_replace_var` **(Compute Cores)** (Impact: 5.7)
  * `__out` **(Parameter Forwarders)** (Impact: 3.7)
  * `new` **(Type Conversions)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 64`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.086
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.264974
  * `Imports (Out-Degree: 0):` v5, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Rex/User/Linux.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.958)
- **Top Global Matches:** file_cluster_4: 5.958, file_cluster_15: 10.301, file_cluster_9: 10.445
- **Magnitude:** 350.46 | **LOC:** 514 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 0.832; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.5%), Complexity Load (formerly Cognitive Load) (53.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_user` **(Many-Argument Workhorses)** (Impact: 109.9)
  * `create_group` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `rm_user` **(Compute Cores)** (Impact: 15.2)
  * `user_groups` **(Compute Cores)** (Impact: 12.2)
  * `unlock_password` **(Compute Cores)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 14`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.832
  * `Betweenness (structural):` 7.7e-05 | `Closeness (structural):` 0.008903
  * `Imports (Out-Degree: 12):` JSON::MaybeXS, Rex::Commands, Rex::Commands::Fs, Rex::Commands::MD5, Rex::Helper::Encode, Rex::Helper::Path, Rex::Helper::Run, Rex::Interface::Exec...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Rex/Commands/Pkg.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.469)
- **Top Global Matches:** file_cluster_6: 6.469, file_cluster_8: 11.956, file_cluster_4: 13.236
- **Magnitude:** 345.12 | **LOC:** 808 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 2.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.0%), Complexity Load (formerly Cognitive Load) (25.9%)
- **Documentation Coverage:** 10.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install` **(Many-Argument Workhorses)** (Impact: 105.9)
  * `pkg` **(Many-Argument Workhorses)** (Impact: 42.5)
  * `repository` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `remove` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `update` **(Many-Argument Workhorses)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 36`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 12`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.318
  * `Betweenness (structural):` 0.002654 | `Closeness (structural):` 0.216466
  * `Imports (Out-Degree: 13):` Data::Dumper, Rex::Commands, Rex::Commands::File, Rex::Commands::Fs, Rex::Commands::Gather, Rex::Commands::MD5, Rex::Commands::Upload, Rex::Config...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Rex/Virtualization/LibVirt/create.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 23.691)
- **Top Global Matches:** file_cluster_3: 23.691, file_cluster_1: 25.349, file_cluster_8: 45.282
- **Magnitude:** 332.52 | **LOC:** 622 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 0.716; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (54.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_set_defaults` **(Many-Argument Workhorses)** (Impact: 65.1)
  * `_set_storage_defaults` **(Many-Argument Workhorses)** (Impact: 55.3)
  * `execute` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `_set_network_defaults` **(Compute Cores)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.716
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.002137
  * `Imports (Out-Degree: 12):` Data::Dumper, Rex::Commands::File, Rex::Commands::Fs, Rex::Commands::Gather, Rex::Commands::Run, Rex::File::Parser::Data, Rex::Hardware, Rex::Helper::Path...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Rex/Resource/firewall/Provider/ufw.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.001)
- **Top Global Matches:** file_cluster_6: 6.001, file_cluster_4: 11.617, file_cluster_8: 13.689
- **Magnitude:** 315.82 | **LOC:** 303 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_ufw_rule` **(Many-Argument Workhorses)** (Impact: 71.0)
  * `_generate_rule_array` **(Compute Cores)** (Impact: 31.8)
  * `_ufw_logging` **(Compute Cores)** (Impact: 20.8)
  * `_ufw_disable_enable` **(Compute Cores)** (Impact: 11.5)
  * `_ufw_exec` **(Compute Cores)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 50`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Data::Dumper, Rex::Commands::Run, Rex::Helper::Run, base, v5, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Rex/Hardware/Network/Linux.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.079)
- **Top Global Matches:** file_cluster_6: 9.079, file_cluster_8: 10.899, file_cluster_4: 16.244
- **Magnitude:** 303.0 | **LOC:** 422 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 1.653; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.9%), Guard Balance (formerly Safety Score) (71.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `netstat` **(I/O & Config Routines)** (Impact: 35.2)
  * `_parse_ip` **(Compute Cores)** (Impact: 28.2)
  * `default_gateway` **(Compute Cores)** (Impact: 20.5)
  * `_parse_ifconfig` **(Compute Cores)** (Impact: 17.9)
  * `get_bridge_devices` **(I/O & Config Routines)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 55`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.653
  * `Betweenness (structural):` 0.001185 | `Closeness (structural):` 0.00641
  * `Imports (Out-Degree: 4):` Data::Dumper, Rex::Commands::Run, Rex::Helper::Array, Rex::Helper::Run, Rex::Logger, v5, warnings
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/Rex/Commands/Augeas.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.076)
- **Top Global Matches:** file_cluster_3: 6.076, file_cluster_8: 20.832, file_cluster_6: 33.807
- **Magnitude:** 300.26 | **LOC:** 425 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.872; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.8%), Complexity Load (formerly Cognitive Load) (54.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `augeas` **(Many-Argument Workhorses)** (Impact: 152.5)
  * `_run_augtool` **(Compute Cores)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 42`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.872
  * `Betweenness (structural):` 0.000171 | `Closeness (structural):` 0.002137
  * `Imports (Out-Degree: 9):` Exporter, Module::Load::Conditional, Rex::Commands, Rex::Commands::File, Rex::Commands::Fs, Rex::Commands::Run, Rex::Helper::Path, Rex::Helper::Run...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Rex/Commands/Iptables.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.28)
- **Top Global Matches:** file_cluster_15: 6.28, file_cluster_9: 6.649, file_cluster_16: 7.878
- **Magnitude:** 291.52 | **LOC:** 656 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.872; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.0%), Complexity Load (formerly Cognitive Load) (28.2%)
- **Documentation Coverage:** 27.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_open_or_close_port` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `iptables` **(Compute Cores)** (Impact: 20.4)
  * `_iptables_list` **(Compute Cores)** (Impact: 18.7)
  * `redirect_port` **(Compute Cores)** (Impact: 17.3)
  * `_rule_exists` **(Compute Cores)** (Impact: 13.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 34`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.872
  * `Betweenness (structural):` 0.000183 | `Closeness (structural):` 0.002137
  * `Imports (Out-Degree: 7):` Data::Dumper, Rex::Commands::Fs, Rex::Commands::Gather, Rex::Commands::Run, Rex::Commands::Sysctl, Rex::Exporter, Rex::Helper::Run, Rex::Logger...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Rex/TaskList/Base.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.829)
- **Top Global Matches:** file_cluster_4: 6.829, file_cluster_15: 7.579, file_cluster_16: 9.349
- **Magnitude:** 276.56 | **LOC:** 444 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.687; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.8%), Debt Markers (formerly Tech Debt) (82.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (58.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_task` **(Many-Argument Workhorses)** (Impact: 87.6)
  * `modify` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `build_child_coderef` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `run` **(Many-Argument Workhorses)** (Impact: 11.6)
  * `get_thread_count` **(Compute Cores)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.687
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.002137
  * `Imports (Out-Degree: 8):` Data::Dumper, POSIX, Rex::Config, Rex::Fork::Manager, Rex::Group, Rex::Interface::Executor, Rex::Logger, Rex::Report...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `bin/rexify` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.918)
- **Top Global Matches:** file_cluster_4: 6.918, file_cluster_6: 9.823, file_cluster_15: 12.285
- **Magnitude:** 274.3 | **LOC:** 1402 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%), Complexity Load (formerly Cognitive Load) (17.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_deps` **(Compute Cores)** (Impact: 48.7)
  * `download_recipe` **(Compute Cores)** (Impact: 18.5)
  * `install_perl_module` **(Compute Cores)** (Impact: 17.9)
  * `get` **(Compute Cores)** (Impact: 11.1)
  * `upload_rexfile` **(Compute Cores)** (Impact: 6.7)
    * *Intent:* # upload rexfile to rex-jobcontrol (the complete directory)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 52`, State Mutation `state_mutation: 42`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 10`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` Carp, Cwd, Data::Dumper, File::Basename, File::Spec, HTTP::Request, HTTP::Request::Common, JSON::MaybeXS...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Rex/Commands/Sync.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.583)
- **Top Global Matches:** file_cluster_6: 7.583, file_cluster_8: 12.041, file_cluster_4: 14.438
- **Magnitude:** 252.16 | **LOC:** 414 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 2.385; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.3%), Complexity Load (formerly Cognitive Load) (62.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sync_up` **(Many-Argument Workhorses)** (Impact: 84.2)
  * `sync_down` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `_get_local_files` **(Compute Cores)** (Impact: 15.8)
  * `_get_remote_files` **(Compute Cores)** (Impact: 15.7)
  * `_diff_files` **(Compute Cores)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 31`, Commented-Out Code `dead_code: 6`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.385
  * `Betweenness (structural):` 0.002049 | `Closeness (structural):` 0.21699
  * `Imports (Out-Degree: 8):` Data::Dumper, File::Basename, JSON::MaybeXS, Rex::Commands, Rex::Commands::Download, Rex::Commands::File, Rex::Commands::Fs, Rex::Commands::MD5...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Rex/Group/Entry/Server.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.604)
- **Top Global Matches:** file_cluster_15: 4.604, file_cluster_16: 7.471, file_cluster_11: 7.8
- **Magnitude:** 244.42 | **LOC:** 387 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 1.717; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (97.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_auth_type` **(Compute Cores)** (Impact: 21.4)
  * `new` **(Compute Cores)** (Impact: 19.9)
  * `merge_auth` **(Compute Cores)** (Impact: 13.5)
  * `get_public_key` **(Compute Cores)** (Impact: 9.7)
  * `get_private_key` **(Compute Cores)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.717
  * `Betweenness (structural):` 0.000761 | `Closeness (structural):` 0.02035
  * `Imports (Out-Degree: 4):` Data::Dumper, List::Util, Rex::Config, Rex::Helper::System, Rex::Interface::Exec, Rex::Logger, Sort::Naturally, Symbol...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Rex/Cloud/Amazon.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.923)
- **Top Global Matches:** file_cluster_15: 6.923, file_cluster_4: 7.303, file_cluster_11: 8.774
- **Magnitude:** 236.36 | **LOC:** 541 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (60.0%), Guard Balance (formerly Safety Score) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_instance` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `_sign` **(Many-Argument Workhorses)** (Impact: 16.3)
  * `list_instances` **(Type Conversions)** (Impact: 14.4)
  * `_make_instance_map` **(Compute Cores)** (Impact: 12.5)
  * `_request` **(Many-Argument Workhorses)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 24`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 20`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` AWS::Signature4, Carp, Data::Dumper, Digest::HMAC_SHA1, HTTP::Request::Common, LWP::UserAgent, Rex::Cloud::Base, Rex::Logger...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Rex/Resource/firewall/Provider/iptables.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.095)
- **Top Global Matches:** file_cluster_3: 7.095, file_cluster_8: 20.585, file_cluster_6: 33.388
- **Magnitude:** 233.14 | **LOC:** 174 | **CtrlFlow:** 36.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Guard Balance (formerly Safety Score) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `absent` **(Compute Cores)** (Impact: 48.3)
  * `present` **(Compute Cores)** (Impact: 48.2)
  * `_version` **(Parameter Forwarders)** (Impact: 3.5)
  * `new` **(Type Conversions)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 43`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Data::Dumper, Rex::Commands::Iptables, Rex::Helper::Run, base, v5, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Rex/Commands/Service.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.43)
- **Top Global Matches:** file_cluster_3: 15.43, file_cluster_1: 33.701, file_cluster_8: 36.716
- **Magnitude:** 232.4 | **LOC:** 412 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 2.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.5%), Complexity Load (formerly Cognitive Load) (53.8%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `old_service` **(Many-Argument Workhorses)** (Impact: 77.8)
  * `service` **(Many-Argument Workhorses)** (Impact: 50.9)
  * `service_provider_for` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.318
  * `Betweenness (structural):` 0.001806 | `Closeness (structural):` 0.216641
  * `Imports (Out-Degree: 5):` Carp, Rex::Config, Rex::Exporter, Rex::Hook, Rex::Logger, Rex::Service, base, v5...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Rex/Hardware/Network/Solaris.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.962)
- **Top Global Matches:** file_cluster_6: 7.962, file_cluster_8: 12.612, file_cluster_4: 14.266
- **Magnitude:** 231.24 | **LOC:** 322 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.612; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%), Complexity Load (formerly Cognitive Load) (69.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `netstat` **(I/O & Config Routines)** (Impact: 44.8)
  * `default_gateway` **(Compute Cores)** (Impact: 20.5)
  * `route` **(I/O & Config Routines)** (Impact: 11.1)
  * `get_network_configuration` **(I/O & Config Routines)** (Impact: 3.2)
  * `get_network_devices` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.612
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Rex::Helper::Array, Rex::Helper::Run, Rex::Logger, v5, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Rex/Commands/Run.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.041)
- **Top Global Matches:** file_cluster_8: 6.041, file_cluster_6: 17.157, file_cluster_3: 19.599
- **Magnitude:** 221.1 | **LOC:** 497 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **17**; blast radius 10.969; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.4%), Complexity Load (formerly Cognitive Load) (32.5%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 134.3)
    * *Intent:* # so that it is possible to get for example the output of an apt-get update # that is called through...
  * `sudo` **(Compute Cores)** (Impact: 13.2)
  * `can_run` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 20 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.969
  * `Betweenness (structural):` 0.010019 | `Closeness (structural):` 0.262205
  * `Imports (Out-Degree: 9):` Data::Dumper, English, Expect, Net::OpenSSH::ShellQuoter, Rex, Rex::Config, Rex::Exporter, Rex::Helper::Run...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `lib/Rex/User/OpenBSD.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.566)
- **Top Global Matches:** file_cluster_6: 6.566, file_cluster_4: 11.319, file_cluster_8: 14.937
- **Magnitude:** 212.6 | **LOC:** 314 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 0.664; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (55.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_user` **(Many-Argument Workhorses)** (Impact: 79.8)
  * `rm_user` **(Compute Cores)** (Impact: 21.6)
  * `lock_password` **(Compute Cores)** (Impact: 11.6)
  * `unlock_password` **(Compute Cores)** (Impact: 11.6)
  * `get_user` **(Compute Cores)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 7`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.664
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.002137
  * `Imports (Out-Degree: 10):` JSON::MaybeXS, Rex::Commands::Fs, Rex::Commands::MD5, Rex::Helper::Encode, Rex::Helper::Path, Rex::Helper::Run, Rex::Interface::Exec, Rex::Interface::File...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `t/resource.t` (PERL) | Magnitude: 17.24 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 7), Test Assertions (test: 6)
- `lib/Rex/Shared/Var/Array.pm` (PERL) | Magnitude: 59.58 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Explicit Casts & Conversions (explicit_casts: 35), Calls & Signatures With Arguments (args: 23)
- `t/symlinks.t` (PERL) | Magnitude: 6.38 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Test Assertions (test: 25), Imports & Includes (import: 8)
- `t/file.t` (PERL) | Magnitude: 66.06 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Test Assertions (test: 67), Regex & String Matching (regex_execution: 66), Variable Declarations (core_var_decl: 49)
- `lib/Rex/Commands/Sysctl.pm` (PERL) | Magnitude: 50.36 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 18), Imports & Includes (import: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `.github/workflows/build_and_test.yml` (YAML) | Magnitude: 50.0 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 260), Calls & Signatures With Arguments (args: 33), Function Declarations (func_start: 30), Imports & Includes (import: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `t/ini.t` (PERL) | Magnitude: 18.64 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Test Assertions (test: 35), Global State (globals: 29), Comprehensions & Collection Pipelines (comprehensions: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/Rex/Cron/Linux.pm` (PERL) | Magnitude: 5.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 5), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 2)
- `lib/Rex/Pkg/Ubuntu.pm` (PERL) | Magnitude: 5.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 5), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 2)
- `lib/Rex/Service/ALT/systemd.pm` (PERL) | Magnitude: 5.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 5), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 2)
- `lib/Rex/Service/Arch/systemd.pm` (PERL) | Magnitude: 5.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 5), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 2)
- `lib/Rex/Service/Debian/systemd.pm` (PERL) | Magnitude: 5.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 5), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `lib/Rex/Inventory/DMIDecode/Bios.pm` (PERL) | Magnitude: 5.62 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 5), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 2)
- `lib/Rex/PkgConf/Base.pm` (PERL) | Magnitude: 4.54 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 5), Defensive Checks (assert/try/guards) (safety: 2), Imports & Includes (import: 2)
- `lib/Rex/Inventory/DMIDecode/BaseBoard.pm` (PERL) | Magnitude: 5.64 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 6), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 2)
- `t/cron.ex` (ELIXIR) | Magnitude: 1.66 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 4), UPPER_CASE Names (design_upper_case: 4), Closures & Lambdas (closures: 1)
- `lib/Rex/Service/OpenBSD.pm` (PERL) | Magnitude: 7.3 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/build_and_test.yml` -> Churn: **100.0%** | Cog Load: 6.3295% | Debt: 99.9943%

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/Rex.pm` -> **Severity: 7.725** (Bridge: 0.0773 * Flux: 99.8794%)
- `lib/Rex/Helper/Run.pm` -> **Severity: 3.335** (Bridge: 0.0333 * Flux: 100.0%)
- `lib/Rex/Commands.pm` -> **Severity: 2.873** (Bridge: 0.0293 * Flux: 98.1372%)
- `lib/Rex/Config.pm` -> **Severity: 2.536** (Bridge: 0.0261 * Flux: 97.1691%)
- `lib/Rex/Helper/Path.pm` -> **Severity: 2.17** (Bridge: 0.0217 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/Rex/Config.pm` -> **Severity: 22.98** (Embedded: 0.4037 * Error Risk: 56.9208%)
- `lib/Rex/Logger.pm` -> **Severity: 22.899** (Embedded: 0.4086 * Error Risk: 56.0383%)
- `lib/Rex/Template/NG.pm` -> **Severity: 20.389** (Embedded: 0.265 * Error Risk: 76.9457%)
- `lib/Rex/Helper/Run.pm` -> **Severity: 19.607** (Embedded: 0.2814 * Error Risk: 69.6802%)
- `lib/Rex/Commands.pm` -> **Severity: 19.03** (Embedded: 0.3276 * Error Risk: 58.0895%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/Rex/Logger.pm` -> **Severity: 8068.4** (Blast Radius: 80.684 * Doc Risk: 100.0%)
- `lib/Rex/Config.pm` -> **Severity: 6235.299** (Blast Radius: 109.539 * Doc Risk: 56.9231%)
- `lib/Rex.pm` -> **Severity: 4633.48** (Blast Radius: 62.221 * Doc Risk: 74.4681%)
- `lib/Rex/Exporter.pm` -> **Severity: 3255.5** (Blast Radius: 32.555 * Doc Risk: 100.0%)
- `lib/Rex/Helper/Run.pm` -> **Severity: 3234.3** (Blast Radius: 32.343 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 564 literal sites + 7 sites through wrappers = 571

- `chgrp` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `lib/Rex/Commands/Fs.pm`
- `chmod` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `lib/Rex/Commands/Fs.pm`
- `chown` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `lib/Rex/Commands/Fs.pm`
- `xml_validate` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/Rex/Group/Lookup/XML.pm`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6270 call pairs -- scoped 24.6%, unique 0.0%, ambiguous 4.7%, external 70.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 6239 | 24.7% | 0.0% | 4.7% | 70.5% |
| shell | 31 | 3.2% | 0.0% | 0.0% | 96.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 357 source files by call graph, 0 headers by include count, 112 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/Rex/Logger.pm` | 93 (+5 possible) | 183 | 206 |
| `lib/Rex/Config.pm` | 49 (+43 possible) | 98 | 195 |
| `lib/Rex/Commands.pm` | 15 (+7 possible) | 34 | 12 |
| `lib/Rex.pm` | 10 | 22 | 36 |
| `lib/Rex/Commands/Gather.pm` | 10 (+3 possible) | 13 | 7 |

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
