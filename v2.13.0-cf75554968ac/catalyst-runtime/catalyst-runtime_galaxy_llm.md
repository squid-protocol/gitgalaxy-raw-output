# ARCHITECTURAL_BRIEF: catalyst-runtime
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/perl-catalyst/catalyst-runtime.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 485 analyzed artifact(s), 31103 LOC.
- **Load-bearing artifact:** `lib/Catalyst/Test.pm` -- 130 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/Catalyst.pm` -- pulls in 60 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/Catalyst/UTF8.pod` at magnitude 4536.23 (structural weight, not risk).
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
| Total Artifacts | 493 |
| Analyzed Artifacts (Scanned) | 485 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 8 |
| Total LOC | 31103 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 98.4% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5138 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3474 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.8959 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 21 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 472 | 30950 | 97.3% |
| PLAINTEXT | 11 | 0 | 2.3% |
| M4 | 1 | 27 | 0.2% |
| JSON | 1 | 126 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 485 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 44%, Parameter Forwarders Files 16%, Data / Markup / Trivial 11%, Interface Declarations Files 8%, Compute Cores Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 474 | 97.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 11 | 2.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 8*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.rc`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mkdn`: 1x Excluded (Unsupported Extension: '.mkdn')
- `.pod`: 1x Excluded (Saturation: Line 18 exceeds 500 chars)
- `.include`: 1x Excluded (Unsupported Extension: '.include')
- `.gif`: 1x Excluded (Explicitly Denied Extension: '.gif')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.5 | 5.9 | 3.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 79.3 | 20.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 23.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 92.9 | 6.2 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 32.4 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 376 | 96 | 1 | `lib/Catalyst.pm` |
| cleanup | 48 | 29 | 0 | `t/unit_utils_load_class.t` |
| guards | 820 | 364 | 3 | `lib/Catalyst.pm` |
| danger | 290 | 114 | 2 | `t/aggregate/live_engine_request_uploads.t` |
| concurrency | 19 | 9 | 0 | `t/optional_http-server-restart.t` |
| connectivity | 1370 | 311 | 6 | `t/lib/TestApp/Controller/Action/Chained.pm` |
| io | 38 | 24 | 0 | `t/unit_core_script_test.t` |
| crypto | 0 | 0 | 0 | - |
| ipc | 37 | 12 | 0 | `t/live_fork.t` |
| time | 30 | 8 | 0 | `lib/Catalyst/Stats.pm` |
| serialization | 0 | 0 | 0 | - |
| regex | 535 | 109 | 3 | `lib/Catalyst.pm` |
| events | 154 | 23 | 0 | `lib/Catalyst.pm` |
| tests | 2095 | 216 | 9 | `t/aggregate/live_component_controller_action_chained.t` |
| docs | 257 | 60 | 1 | `lib/Catalyst.pm` |
| debt | 228 | 71 | 1 | `lib/Catalyst.pm` |
| mutation | 2313 | 309 | 10 | `lib/Catalyst.pm` |
| dead_code | 412 | 175 | 3 | `t/lib/TestApp/Controller/Root.pm` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 1 | 0 | `t/unicode_plugin_live.t` |
| ml_ai | 251 | 40 | 0 | `lib/Catalyst.pm` |
| ui | 3 | 2 | 0 | `lib/Catalyst/Engine.pm` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `t/unit_core_script_test.t` (Hits: 4)
- `lib/Catalyst/Delta.pod` (Hits: 3)
- `t/aggregate/unit_core_script_run_options.t` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Test.pm** (`lib/Catalyst/Test.pm`) — 130 inbound connections
2. **Catalyst.pm** (`lib/Catalyst.pm`) — 86 inbound connections
3. **Utils.pm** (`lib/Catalyst/Utils.pm`) — 25 inbound connections
4. **Request.pm** (`lib/Catalyst/Request.pm`) — 17 inbound connections
5. **TestAppClassExceptionSimpleTest.pm** (`t/lib/TestAppClassExceptionSimpleTest.pm`) — 12 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Catalyst.pm** (`lib/Catalyst.pm`) — 60 outbound dependencies
2. **arg_constraints.t** (`t/arg_constraints.t`) — 18 outbound dependencies
3. **Dispatcher.pm** (`lib/Catalyst/Dispatcher.pm`) — 17 outbound dependencies
4. **Utils.pm** (`lib/Catalyst/Utils.pm`) — 16 outbound dependencies
5. **utf_incoming.t** (`t/utf_incoming.t`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `uri_for` **(Many-Argument Workhorses)** (@ `lib/Catalyst.pm`) -> Impact: **192.9** | LOC: 238
- `recurse_match` **(Many-Argument Workhorses)** (@ `lib/Catalyst/DispatchType/Chained.pm`) -> Impact: **79.0** | LOC: 104
- `setup` **(Many-Argument Workhorses)** (@ `lib/Catalyst.pm`) -> Impact: **77.9** | LOC: 173
- `run_tests` **(I/O & Config Routines)** (@ `t/aggregate/live_component_controller_action_chained.t`) -> Impact: **68.7** | LOC: 1147
- `list` **(Compute Cores)** (@ `lib/Catalyst/DispatchType/Chained.pm`) -> Impact: **67.5** | LOC: 103
- `finalize_body` **(Many-Argument Workhorses)** (@ `lib/Catalyst/Engine.pm`) -> Impact: **43.6** | LOC: 109
- `resolve_type_constraint` **(Compute Cores)** (@ `lib/Catalyst/Action.pm`) -> Impact: **39.2** | LOC: 56
- `view` **(Many-Argument Workhorses)** (@ `lib/Catalyst.pm`) -> Impact: **34.3** | LOC: 46
- `inject_component` **(Defensive Guards)** (@ `lib/Catalyst/Utils.pm`) -> Impact: **33.1** | LOC: 39
- `mk_classdata` **(Defensive Guards)** (@ `lib/Catalyst/ClassData.pm`) -> Impact: **32.9** | LOC: 57

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/Catalyst` | 28 | 11965.35 | 14.99% | 13.16% |
| `t/aggregate` | 119 | 1919.18 | 6.22% | 4.75% |
| `t` | 87 | 1812.8 | 7.83% | 15.42% |
| `lib` | 1 | 905.02 | 17.53% | 8.84% |
| `t/lib/TestApp/Controller/Action` | 22 | 683.9 | 4.37% | 64.35% |
| `t/lib` | 44 | 554.12 | 2.31% | 15.8% |
| `lib/Catalyst/DispatchType` | 4 | 489.98 | 16.27% | 16.24% |
| `t/lib/TestApp/Controller` | 17 | 368.46 | 8.61% | 60.75% |
| `lib/Catalyst/ActionRole` | 4 | 320.19 | 9.18% | 0.0% |
| `lib/Catalyst/Exception` | 4 | 175.18 | 7.49% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `t/lib/TestApp/Controller/Action/Inheritance.pm` -> **100.0%** Exposure
- `t/lib/TestApp/Controller/HTTPMethods.pm` -> **100.0%** Exposure
- `t/lib/TestApp/Controller/Root.pm` -> **100.0%** Exposure
- `t/lib/TestContentNegotiation/Controller/Root.pm` -> **100.0%** Exposure
- `t/unit_core_methodattributes_method_metaclass_on_subclasses.t` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `t/lib/TestApp/Controller/Fork.pm` -> **100.0%** Exposure
- `t/lib/TestApp/View/Dump.pm` -> **100.0%** Exposure
- `t/aggregate/live_component_controller_args.t` -> **99.9998%** Exposure
- `Makefile.PL` -> **99.9649%** Exposure
- `t/unit_stats.t` -> **99.9294%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `t/lib/TestApp/Controller/Root.pm` -> **19** Orphaned Functions | **0** Duplicates
- `t/lib/TestApp/Controller/HTTPMethods.pm` -> **16** Orphaned Functions | **0** Duplicates
- `t/lib/TestApp/Controller/Action/Go.pm` -> **12** Orphaned Functions | **0** Duplicates
- `t/lib/TestApp/Controller/Action/Inheritance.pm` -> **0** Orphaned Functions | **12** Duplicates
- `t/lib/TestApp/Controller/Action/Visit.pm` -> **12** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2312` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/Catalyst/UTF8.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.722)
- **Top Global Matches:** file_cluster_2: 3.722, file_cluster_13: 5.236, file_cluster_17: 5.652
- **Magnitude:** 4536.23 | **LOC:** 654 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (10.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Upgrading.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.513)
- **Top Global Matches:** file_cluster_2: 3.513, file_cluster_13: 5.383, file_cluster_17: 5.625
- **Magnitude:** 2224.21 | **LOC:** 984 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (8.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/RouteMatching.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.657)
- **Top Global Matches:** file_cluster_2: 4.657, file_cluster_13: 4.988, file_cluster_17: 6.266
- **Magnitude:** 1217.13 | **LOC:** 394 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (7.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Delta.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.36)
- **Top Global Matches:** file_cluster_2: 3.36, file_cluster_13: 5.19, file_cluster_17: 5.205
- **Magnitude:** 956.0 | **LOC:** 553 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Debt Markers (formerly Tech Debt) (21.4%), Complexity Load (formerly Cognitive Load) (9.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.951)
- **Top Global Matches:** file_cluster_4: 5.951, file_cluster_15: 9.624, file_cluster_16: 11.025
- **Magnitude:** 905.02 | **LOC:** 5088 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **86** in-repo importer(s); it depends on **60**; blast radius 85.665; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (87.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.4%), Mutation Surface (formerly State Flux) (49.7%)
- **Documentation Coverage:** 37.037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `uri_for` **(Many-Argument Workhorses)** (Impact: 192.9)
  * `setup` **(Many-Argument Workhorses)** (Impact: 77.9)
  * `view` **(Many-Argument Workhorses)** (Impact: 34.3)
  * `model` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `_comp_names_search_prefixes` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* # search components given a name and some prefixes
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 68 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 698`, Structural Keywords (return/def/void/export) `structural_boundaries: 578`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 79`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 96`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 85.665
  * `Betweenness (structural):` 0.01192 | `Closeness (structural):` 0.212191
  * `Imports (Out-Degree: 12):` Carp, Catalyst::Controller, Catalyst::Devel, Catalyst::EngineLoader, Catalyst::Exception, Catalyst::Exception::Detach, Catalyst::Exception::Go, Catalyst::Log...
  * `Imported By (In-Degree: 86):` (Excluded from Brief to save tokens)

### `lib/Catalyst/Dispatcher.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.189)
- **Top Global Matches:** file_cluster_15: 6.189, file_cluster_16: 8.155, file_cluster_12: 8.16
- **Magnitude:** 449.3 | **LOC:** 817 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (30.1%)
- **Documentation Coverage:** 27.907% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_display_action_tables` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `register` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `_command2action` **(Many-Argument Workhorses)** (Impact: 26.7)
    * *Intent:* # $self->_command2action( $c, $command [, \@arguments ] ) # $self->_command2action( $c, $command [, ...
  * `prepare_action` **(Compute Cores)** (Impact: 22.7)
  * `_invoke_as_component` **(Many-Argument Workhorses)** (Impact: 19.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 43`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` Catalyst::Action, Catalyst::ActionContainer, Catalyst::DispatchType::Default, Catalyst::DispatchType::Index, Catalyst::Exception, Catalyst::Utils, Chained, Class::Load...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Controller.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.429)
- **Top Global Matches:** file_cluster_15: 5.429, file_cluster_11: 7.094, file_cluster_16: 7.895
- **Magnitude:** 416.4 | **LOC:** 1089 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 7.036; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.7%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_attrs` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `register_action_methods` **(Compute Cores)** (Impact: 26.0)
  * `_parse_Chained_attr` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `_parse_attr` **(Many-Argument Workhorses)** (Impact: 20.7)
  * `_parse_attr_key_value` **(Compute Cores)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 316`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 30`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.036
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.145085
  * `Imports (Out-Degree: 2):` Catalyst::Exception, Catalyst::Utils, Class::Load, Class::MOP, List::Util, Moose, Moose::Util, MooseX::MethodAttributes...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Catalyst/Engine.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.929)
- **Top Global Matches:** file_cluster_4: 6.929, file_cluster_15: 7.022, file_cluster_16: 8.911
- **Magnitude:** 379.62 | **LOC:** 858 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 2.208; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.8%), Debt Markers (formerly Tech Debt) (42.0%)
- **Documentation Coverage:** 10.4167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finalize_body` **(Many-Argument Workhorses)** (Impact: 43.6)
  * `prepare_uploads` **(Compute Cores)** (Impact: 24.9)
  * `prepare_query_parameters` **(Many-Argument Workhorses)** (Impact: 24.4)
  * `run` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `prepare_path` **(Compute Cores)** (Impact: 23.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 43`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.208
  * `Betweenness (structural):` 7.4e-05 | `Closeness (structural):` 0.004132
  * `Imports (Out-Degree: 1):` CGI::Simple::Cookie, Catalyst::EngineLoader, Data::Dump, Encode, Errno, HTML::Entities, HTTP::Headers, Hash::MultiValue...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Catalyst/DispatchType/Chained.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.763)
- **Top Global Matches:** file_cluster_6: 7.763, file_cluster_8: 9.919, file_cluster_4: 15.501
- **Magnitude:** 362.56 | **LOC:** 806 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.0%), Connectivity (formerly Api Exposure) (33.1%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recurse_match` **(Many-Argument Workhorses)** (Impact: 79.0)
  * `list` **(Compute Cores)** (Impact: 67.5)
  * `register` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `uri_for_action` **(Compute Cores)** (Impact: 27.8)
  * `match` **(Compute Cores)** (Impact: 13.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Catalyst::ActionChain, Catalyst::Utils, Encode, Moose, Scalar::Util, Text::SimpleTable, URI
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Request.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.605)
- **Top Global Matches:** file_cluster_15: 6.605, file_cluster_4: 6.953, file_cluster_16: 8.604
- **Magnitude:** 344.68 | **LOC:** 1169 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **15**; blast radius 13.361; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (65.4%), Debt Markers (formerly Tech Debt) (57.4%), Guard Balance (formerly Safety Score) (53.2%)
- **Documentation Coverage:** 75.5102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_body_parameters` **(Compute Cores)** (Impact: 32.2)
  * `mangle_params` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `upload` **(Compute Cores)** (Impact: 28.1)
  * `prepare_body` **(Compute Cores)** (Impact: 24.7)
  * `param` **(Compute Cores)** (Impact: 18.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.361
  * `Betweenness (structural):` 0.001402 | `Closeness (structural):` 0.155807
  * `Imports (Out-Degree: 3):` Carp, Catalyst::Exception, Catalyst::Request::PartData, HTTP::Body, HTTP::Headers, Hash::MultiValue, Moose, Scalar::Util...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `lib/Catalyst/Utils.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.267)
- **Top Global Matches:** file_cluster_4: 7.267, file_cluster_15: 7.39, file_cluster_11: 9.216
- **Magnitude:** 296.82 | **LOC:** 743 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **16**; blast radius 87.876; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.0%), Complexity Load (formerly Cognitive Load) (15.6%)
- **Documentation Coverage:** 4.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inject_component` **(Defensive Guards)** (Impact: 33.1)
  * `term_width` **(Compute Cores)** (Impact: 17.8)
  * `home` **(Compute Cores)** (Impact: 16.5)
  * `ensure_class_loaded` **(Defensive Guards)** (Impact: 15.7)
  * `merge_hashes` **(Type Conversions)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 24 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 190`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 32`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 87.876
  * `Betweenness (structural):` 0.000961 | `Closeness (structural):` 0.237633
  * `Imports (Out-Degree: 2):` Carp, Catalyst::Exception, Class::Load, Cwd, Devel::InnerPackage, File::Spec, HTTP::Request, Moose::Util...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `lib/Catalyst/ActionRole/Scheme.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.94)
- **Top Global Matches:** file_cluster_2: 3.94, file_cluster_10: 4.129, file_cluster_13: 4.392
- **Magnitude:** 254.81 | **LOC:** 96 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.97; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (6.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Moose::Role
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Action.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.761)
- **Top Global Matches:** file_cluster_4: 6.761, file_cluster_6: 9.004, file_cluster_12: 13.051
- **Magnitude:** 250.1 | **LOC:** 627 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 1.501; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.0%), Connectivity (formerly Api Exposure) (46.6%), Mutation Surface (formerly State Flux) (21.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_type_constraint` **(Compute Cores)** (Impact: 39.2)
  * `match_args` **(Many-Argument Workhorses)** (Impact: 32.8)
  * `_build_number_of_args_constraints` **(Compute Cores)** (Impact: 29.4)
  * `_build_number_of_capture_constraints` **(Compute Cores)** (Impact: 21.7)
  * `match_captures_constraints` **(Compute Cores)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 4`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.501
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004132
  * `Imports (Out-Degree: 0):` CaptureArgs, Moose, Moose::Util::TypeConstraints, Scalar::Util, Type::Registry, namespace::clean, overload, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `t/lib/TestApp/Controller/Action/Chained.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.646)
- **Top Global Matches:** file_cluster_13: 7.646, file_cluster_11: 8.257, file_cluster_15: 9.241
- **Magnitude:** 204.9 | **LOC:** 257 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.97; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (92.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (10.9%), Complexity Load (formerly Cognitive Load) (6.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `foo` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* # # TODO # # # Simple parent/child action test #
  * `end` **(Parameter Forwarders)** (Impact: 3.8)
  * `roundtrip_urifor_end` **(Parameter Forwarders)** (Impact: 2.0)
  * `return_arg_decoded` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* # */search vs doc/*
  * `match_captures` **(Parameter Forwarders)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HTML::Entities, base, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Stats.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.578)
- **Top Global Matches:** file_cluster_4: 7.578, file_cluster_6: 8.171, file_cluster_15: 13.433
- **Magnitude:** 132.62 | **LOC:** 383 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.3%), Complexity Load (formerly Cognitive Load) (51.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `profile` **(Compute Cores)** (Impact: 30.7)
  * `report` **(Compute Cores)** (Impact: 20.8)
  * `addChild` **(Parameter Forwarders)** (Impact: 3.5)
  * `setNodeValue` **(Parameter Forwarders)** (Impact: 3.4)
  * `_get_uid` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 20`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Catalyst::Utils, Moose, Text::SimpleTable, Time::HiRes, Tree::Simple, Tree::Simple::Visitor::FindByUID, namespace::clean
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Response.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.404)
- **Top Global Matches:** file_cluster_15: 5.404, file_cluster_11: 6.997, file_cluster_10: 7.488
- **Magnitude:** 130.72 | **LOC:** 742 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 7.036; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.3%), Mutation Surface (formerly State Flux) (31.6%), Complexity Load (formerly Cognitive Load) (11.7%)
- **Documentation Coverage:** 76.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_psgi_response` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `encodable_response` **(Compute Cores)** (Impact: 15.7)
  * `redirect` **(Compute Cores)** (Impact: 10.8)
  * `write` **(Compute Cores)** (Impact: 7.8)
  * `unencoded_write` **(Compute Cores)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 7 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.036
  * `Betweenness (structural):` 0.000937 | `Closeness (structural):` 0.145085
  * `Imports (Out-Degree: 2):` Catalyst::Response::Writer, Catalyst::Utils, HTTP::Headers, Moose, Moose::Util::TypeConstraints, Scalar::Util, namespace::clean
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Catalyst/Exception/Interface.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.281)
- **Top Global Matches:** file_cluster_2: 4.281, file_cluster_10: 4.767, file_cluster_17: 5.1
- **Magnitude:** 128.76 | **LOC:** 75 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.97; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (8.0%), Connectivity (formerly Api Exposure) (6.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Moose::Role, namespace::clean, overload
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Test.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.671)
- **Top Global Matches:** file_cluster_10: 7.671, file_cluster_9: 8.207, file_cluster_15: 8.245
- **Magnitude:** 118.54 | **LOC:** 476 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **130** in-repo importer(s); it depends on **14**; blast radius 85.964; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (81.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.7%), Debt Markers (formerly Tech Debt) (17.2%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_remote_request` **(Compute Cores)** (Impact: 21.2)
  * `_local_request` **(Compute Cores)** (Impact: 15.9)
  * `_customize_request` **(Type Conversions)** (Impact: 11.0)
  * `_build_ctx_request_export` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `_build_request_export` **(Callbacks & Closures)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 10 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 85.964
  * `Betweenness (structural):` 0.006098 | `Closeness (structural):` 0.268611
  * `Imports (Out-Degree: 3):` Carp, Catalyst::Exception, Catalyst::Test, Catalyst::Utils, Class::Load, HTML::HeadParser, LWP::UserAgent, Moose::Util...
  * `Imported By (In-Degree: 130):` (Excluded from Brief to save tokens)

### `lib/Catalyst/ActionChain.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.565)
- **Top Global Matches:** file_cluster_15: 5.565, file_cluster_16: 7.601, file_cluster_9: 8.035
- **Magnitude:** 116.76 | **LOC:** 242 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 1.245; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.9%), Complexity Load (formerly Cognitive Load) (30.6%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `next` **(Compute Cores)** (Impact: 12.8)
  * `match_captures_constraints` **(Compute Cores)** (Impact: 12.6)
  * `_dispatch_chain_actions` **(Compute Cores)** (Impact: 11.2)
  * `_dispatch_chain_action` **(Compute Cores)** (Impact: 9.3)
  * `match_captures` **(Compute Cores)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.245
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002066
  * `Imports (Out-Degree: 0):` Moose
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `t/dead_load_bad_args.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.581)
- **Top Global Matches:** file_cluster_7: 5.581, file_cluster_12: 7.323, file_cluster_5: 9.003
- **Magnitude:** 110.68 | **LOC:** 73 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (43.7%), Complexity Load (formerly Cognitive Load) (18.1%), Debt Markers (formerly Tech Debt) (16.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Catalyst::Test, Test::More, lib, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/arg_constraints.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.211)
- **Top Global Matches:** file_cluster_13: 6.211, file_cluster_15: 7.671, file_cluster_11: 7.717
- **Magnitude:** 108.76 | **LOC:** 597 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.1%), Debt Markers (formerly Tech Debt) (28.5%), Mutation Surface (formerly State Flux) (11.5%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default` **(State Mutators)** (Impact: 4.2)
  * `find` **(Type Conversions)** (Impact: 3.7)
  * `tuple` **(Generic / Templated Code)** (Impact: 2.4)
  * `slurpy_tuple` **(Generic / Templated Code)** (Impact: 2.4)
  * `role_str` **(Parameter Forwarders)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Catalyst, Catalyst::Test, HTTP::Request::Common, Moose, Moose::Role, MooseX::MethodAttributes, MooseX::MethodAttributes::Role, MyApp::Types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/aggregate/live_component_controller_action_chained.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.245)
- **Top Global Matches:** file_cluster_9: 7.245, file_cluster_16: 12.54, file_cluster_15: 12.623
- **Magnitude:** 93.9 | **LOC:** 1176 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (39.7%), Mutation Surface (formerly State Flux) (11.9%), Debt Markers (formerly Tech Debt) (10.6%), Complexity Load (formerly Cognitive Load) (5.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_tests` **(I/O & Config Routines)** (Impact: 68.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 174`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Args, Benchmark, Catalyst::Test, FindBin, Test::More, URI, URI::QueryParam, lib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/Log.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.112)
- **Top Global Matches:** file_cluster_15: 6.112, file_cluster_10: 7.875, file_cluster_16: 8.353
- **Magnitude:** 90.44 | **LOC:** 358 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 9.923; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.7%), Guard Balance (formerly Safety Score) (56.8%), Complexity Load (formerly Cognitive Load) (24.2%), Debt Markers (formerly Tech Debt) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_log` **(Compute Cores)** (Impact: 11.4)
  * `_flush` **(Compute Cores)** (Impact: 6.2)
  * `psgienv` **(Compute Cores)** (Impact: 5.5)
  * `_send_to_log` **(Compute Cores)** (Impact: 4.7)
  * `enable` **(Parameter Forwarders)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.923
  * `Betweenness (structural):` 0.000954 | `Closeness (structural):` 0.149557
  * `Imports (Out-Degree: 1):` Carp, Data::Dump, Moose, Moose::Util
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `t/utf_incoming.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.079)
- **Top Global Matches:** file_cluster_15: 6.079, file_cluster_13: 6.179, file_cluster_11: 6.658
- **Magnitude:** 89.32 | **LOC:** 567 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.7%), Connectivity (formerly Api Exposure) (10.3%), Mutation Surface (formerly State Flux) (9.1%), Complexity Load (formerly Cognitive Load) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stream_body_fh2` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* # If you pull the file contents into a var, NOW you need to specify the # IO encoding on the FH. Ult...
  * `stream_body_fh` **(Parameter Forwarders)** (Impact: 3.8)
    * *Intent:* # Stream a file with utf8 chars directly, you don't need to decode
  * `argend` **(Type Conversions)** (Impact: 2.8)
  * `file_upload` **(Parameter Forwarders)** (Impact: 2.7)
  * `file_upload_utf8_param` **(Parameter Forwarders)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 25`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Catalyst, Catalyst::Test, Compress::Zlib, Data::Dumper, Encode, File::Spec, HTTP::Message::PSGI, HTTP::Request::Common...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Catalyst/DispatchType/Path.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.565)
- **Top Global Matches:** file_cluster_9: 5.565, file_cluster_15: 8.546, file_cluster_16: 9.081
- **Magnitude:** 81.48 | **LOC:** 174 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Guard Balance (formerly Safety Score) (55.7%), Connectivity (formerly Api Exposure) (39.5%), Complexity Load (formerly Cognitive Load) (17.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match` **(Compute Cores)** (Impact: 14.9)
  * `uri_for_action` **(Compute Cores)** (Impact: 12.8)
  * `list` **(Compute Cores)** (Impact: 11.5)
  * `register` **(Compute Cores)** (Impact: 8.5)
  * `register_path` **(Many-Argument Workhorses)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Catalyst::Utils, Encode, Moose, Text::SimpleTable, URI
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `t/http_method.t` (PERL) | Magnitude: 27.58 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 9), Branches & Conditionals (branch: 5)
- `t/http_exceptions.t` (PERL) | Magnitude: 38.38 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Calls & Signatures With Arguments (args: 15), Public / Exported Surface (api: 14)
- `t/unit_stats.t` (PERL) | Magnitude: 45.32 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 28), Test Assertions (test: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `t/aggregate/live_engine_request_env.t` (PERL) | Magnitude: 17.68 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 9), Space Indentation (indent_spaces: 8), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `t/lib/TestAppPathBug.pm` (PERL) | Magnitude: 6.4 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 8), Defensive Checks (assert/try/guards) (safety: 6), Public / Exported Surface (api: 3)
- `t/psgi_utils.t` (PERL) | Magnitude: 72.5 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 272), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Calls & Signatures With Arguments (args: 19), Function Declarations (func_start: 19)
- `t/lib/TestApp/Controller/Attributes.pm` (PERL) | Magnitude: 31.96 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Public / Exported Surface (api: 12), Function Declarations (func_start: 10), Space Indentation (indent_spaces: 10)
- `t/body_fh.t` (PERL) | Magnitude: 16.4 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Test Assertions (test: 12), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/Catalyst/Component.pm` (PERL) | Magnitude: 75.38 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 82), Branches & Conditionals (branch: 38), Imports & Includes (import: 16)
- `t/utf_incoming.t` (PERL) | Magnitude: 89.32 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 363), Structural Keywords (return/def/void/export) (structural_boundaries: 141), Public / Exported Surface (api: 25), Function Declarations (func_start: 24)
- `t/unicode-exception-bug.t` (PERL) | Magnitude: 19.9 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 8), Calls & Signatures With Arguments (args: 6)
- `t/lib/TestApp/Action/TestMyAction.pm` (PERL) | Magnitude: 7.18 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 7), Calls & Signatures With Arguments (args: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `t/lib/TestPluginWithConstructor.pm` (PERL) | Magnitude: 3.84 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 5), Defensive Checks (assert/try/guards) (safety: 4), Class / Struct Declarations (class_start: 2)
- `lib/Catalyst/Base.pm` (PERL) | Magnitude: 15.52 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 3), Branches & Conditionals (branch: 2), Server Response Boundaries (ssr_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `t/unit_core_script_test.t` (PERL) | Magnitude: 10.44 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 10), Defensive Checks (assert/try/guards) (safety: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `lib/Catalyst/Engine.pm` (PERL) | Magnitude: 379.62 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 389), Structural Keywords (return/def/void/export) (structural_boundaries: 156), Branches & Conditionals (branch: 83), State Mutation (state_mutation: 43)
- `lib/Catalyst/Utils.pm` (PERL) | Magnitude: 296.82 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 314), Structural Keywords (return/def/void/export) (structural_boundaries: 190), Branches & Conditionals (branch: 69), Regex & String Matching (regex_execution: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `lib/Catalyst/EngineLoader.pm` (PERL) | Magnitude: 37.22 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Branches & Conditionals (branch: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 17)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/Catalyst.pm` -> **Severity: 0.592** (Bridge: 0.0119 * Flux: 49.7056%)
- `lib/Catalyst/Test.pm` -> **Severity: 0.494** (Bridge: 0.0061 * Flux: 81.0142%)
- `lib/Catalyst/Utils.pm` -> **Severity: 0.094** (Bridge: 0.001 * Flux: 98.0623%)
- `lib/Catalyst/Log.pm` -> **Severity: 0.093** (Bridge: 0.001 * Flux: 97.7109%)
- `lib/Catalyst/Request.pm` -> **Severity: 0.092** (Bridge: 0.0014 * Flux: 65.3583%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/Catalyst/Test.pm` -> **Severity: 14.16** (Embedded: 0.2686 * Error Risk: 52.7166%)
- `lib/Catalyst/Utils.pm` -> **Severity: 13.066** (Embedded: 0.2376 * Error Risk: 54.9834%)
- `lib/Catalyst.pm` -> **Severity: 11.113** (Embedded: 0.2122 * Error Risk: 52.3705%)
- `lib/Catalyst/Log.pm` -> **Severity: 8.502** (Embedded: 0.1496 * Error Risk: 56.8481%)
- `lib/Catalyst/Request.pm` -> **Severity: 8.296** (Embedded: 0.1558 * Error Risk: 53.2478%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/Catalyst/Test.pm` -> **Severity: 7641.245** (Blast Radius: 85.964 * Doc Risk: 88.8889%)
- `t/lib/TestAppClassExceptionSimpleTest.pm` -> **Severity: 7638.5** (Blast Radius: 76.385 * Doc Risk: 100.0%)
- `lib/Catalyst.pm` -> **Severity: 3172.775** (Blast Radius: 85.665 * Doc Risk: 37.037%)
- `t/lib/TestApp/View/Dump.pm` -> **Severity: 1105.8** (Blast Radius: 11.058 * Doc Risk: 100.0%)
- `lib/Catalyst/EngineLoader.pm` -> **Severity: 1015.0** (Blast Radius: 10.15 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4812 call pairs -- scoped 2.0%, unique 0.0%, ambiguous 6.3%, external 91.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 4812 | 2.0% | 0.0% | 6.3% | 91.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 294 source files by call graph, 0 headers by include count, 191 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/Catalyst/Utils.pm` | 12 (+2 possible) | 22 | 1 |
| `lib/Catalyst/Request.pm` | 7 (+8 possible) | 10 | 0 |
| `t/lib/TestApp/RequestBaseBug.pm` | 4 | 6 | 2 |
| `lib/Catalyst/Response.pm` | 3 | 5 | 0 |
| `t/lib/TestApp/Controller/Keyword.pm` | 2 | 3 | 0 |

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
