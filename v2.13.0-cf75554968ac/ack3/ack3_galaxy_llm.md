# ARCHITECTURAL_BRIEF: ack3
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/beyondgrep/ack3.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 200 analyzed artifact(s), 14037 LOC.
- **Load-bearing artifact:** `t/Util.pm` -- 68 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ack` -- pulls in 23 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ack` at magnitude 1091.06 (structural weight, not risk).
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
| Total Artifacts | 297 |
| Analyzed Artifacts (Scanned) | 200 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 97 |
| Total LOC | 14037 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 67.3% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5039 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5349 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4179 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 126 | 12652 | 63.0% |
| YAML | 21 | 1038 | 10.5% |
| PLAINTEXT | 16 | 0 | 8.0% |
| MARKDOWN | 12 | 0 | 6.0% |
| HTML | 5 | 142 | 2.5% |
| PYTHON | 4 | 87 | 2.0% |
| SHELL | 3 | 12 | 1.5% |
| CSHARP | 3 | 8 | 1.5% |
| RUBY | 2 | 64 | 1.0% |
| FORTRAN | 2 | 22 | 1.0% |
| DOCKERFILE | 1 | 5 | 0.5% |
| MAKEFILE | 1 | 1 | 0.5% |
| R | 1 | 1 | 0.5% |
| CSS | 1 | 1 | 0.5% |
| JAVASCRIPT | 1 | 2 | 0.5% |
| LUA | 1 | 2 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 200 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 37%, Declarative / Non-Code 36%, Parameter Forwarders Files 8%, Large Core Modules (3) 7%, Large Core Modules 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 172 | 86.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 28 | 14.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 97*

**Composition by Extension & Reason:**
- `no_extension`: 28x Unsupported Format (.undeterminable), 9x Excluded (ignored directory: CVS), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.0`: 10x Excluded (Unsupported Extension: '.0')
- `.xxx`: 8x Excluded (Unsupported Extension: '.xxx')
- `.yaml`: 1x Zero-Density Threshold (LOC: 74, Signals: 0), 1x Zero-Density Threshold (LOC: 82, Signals: 0), 1x Zero-Density Threshold (LOC: 98, Signals: 0)
- `.1`: 1x Excluded (Machine-Generated Source Code Signature: 5566 LOC), 1x Excluded (Machine-Generated Source Code Signature: 5800 LOC), 1x Excluded (Machine-Generated Source Code Signature: 5914 LOC)
- `.2`: 1x Excluded (Machine-Generated Source Code Signature: 5616 LOC), 1x Excluded (Machine-Generated Source Code Signature: 5851 LOC), 1x Excluded (Machine-Generated Source Code Signature: 6290 LOC)
- `.3`: 1x Excluded (Machine-Generated Source Code Signature: 5619 LOC), 1x Excluded (Machine-Generated Source Code Signature: 5849 LOC)
- `.min`: 2x Excluded (Unsupported Extension: '.min')
- `.jpg`: 2x Excluded (Explicitly Denied Extension: '.jpg')
- `.96`: 1x Excluded (Unsupported Extension: '.96')
- `.22`: 1x Excluded (Unsupported Extension: '.22')
- `.24`: 1x Excluded (Unsupported Extension: '.24')
- `.master`: 1x Excluded (Unsupported Extension: '.master')
- `.c`: 1x Excluded (Machine-Generated Source Code Signature: 56 LOC)
- `.pl`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2131 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 85.8 | 8.6 | 3.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 70.4 | 26.9 | 45.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 28.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 165 | 37 | 2 | `t/Util.pm` |
| cleanup | 59 | 13 | 0 | `t/Util.pm` |
| guards | 274 | 128 | 2 | `t/run_yaml_test.py` |
| danger | 293 | 74 | 3 | `t/Util.pm` |
| concurrency | 16 | 4 | 0 | `t/Util.pm` |
| connectivity | 245 | 51 | 4 | `t/Util.pm` |
| io | 49 | 19 | 0 | `t/Util.pm` |
| crypto | 0 | 0 | 0 | - |
| ipc | 25 | 8 | 0 | `t/Util.pm` |
| time | 1 | 1 | 0 | `dev/timings.pl` |
| serialization | 3 | 3 | 0 | `t/run_yaml_test.py` |
| regex | 418 | 56 | 3 | `lib/App/Ack.pm` |
| events | 6 | 2 | 0 | `t/run_yaml_test.py` |
| tests | 424 | 88 | 7 | `t/ack-color.t` |
| docs | 181 | 55 | 3 | `t/ack-g.yaml` |
| debt | 143 | 41 | 1 | `ack` |
| mutation | 1462 | 135 | 12 | `lib/App/Ack/ConfigLoader.pm` |
| dead_code | 80 | 26 | 1 | `t/swamp/Makefile` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `t/file-permission.t` |
| ml_ai | 9 | 4 | 0 | `dev/generate-rgb-codes.pl` |
| ui | 2 | 1 | 0 | `dev/generate-completion-scripts.pl` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `t/Util.pm` (Hits: 19)
- `lib/App/Ack/File.pm` (Hits: 6)
- `ack` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Util.pm** (`t/Util.pm`) — 68 inbound connections
2. **Ack.pm** (`lib/App/Ack.pm`) — 12 inbound connections
3. **ConfigLoader.pm** (`lib/App/Ack/ConfigLoader.pm`) — 5 inbound connections
4. **Filter.pm** (`lib/App/Ack/Filter.pm`) — 5 inbound connections
5. **FilterTest.pm** (`t/FilterTest.pm`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ack** (`ack`) — 23 outbound dependencies
2. **Util.pm** (`t/Util.pm`) — 18 outbound dependencies
3. **timings.pl** (`dev/timings.pl`) — 12 outbound dependencies
4. **ConfigLoader.pm** (`lib/App/Ack/ConfigLoader.pm`) — 12 outbound dependencies
5. **00-load.t** (`t/00-load.t`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `print_line_with_options` **(Many-Argument Workhorses)** (@ `ack`) -> Impact: **96.7** | LOC: 122
- `get_arg_spec` **(Many-Argument Workhorses)** (@ `lib/App/Ack/ConfigLoader.pm`) -> Impact: **69.6** | LOC: 146
- `pmif_context` **(Many-Argument Workhorses)** (@ `ack`) -> Impact: **68.5** | LOC: 74
- `pmif_normal` **(Many-Argument Workhorses)** (@ `ack`) -> Impact: **61.3** | LOC: 63
- `_compile_file_filter` **(Compute Cores)** (@ `ack`) -> Impact: **59.3** | LOC: 113
- `pmif_passthru` **(Many-Argument Workhorses)** (@ `ack`) -> Impact: **58.6** | LOC: 53
- `count_matches_in_file` **(Compute Cores)** (@ `ack`) -> Impact: **51.6** | LOC: 62
- `pmif_opt_v` **(Many-Argument Workhorses)** (@ `ack`) -> Impact: **49.3** | LOC: 47
- `show_help` **(I/O & Config Routines)** (@ `lib/App/Ack.pm`) -> Impact: **45.5** | LOC: 171
- `build_regex` **(Many-Argument Workhorses)** (@ `lib/App/Ack.pm`) -> Impact: **42.5** | LOC: 87
  * *Intent:* # Returns a regex object based on a string and command-line options. # Dies when the regex $str is undefined (i.e. not given on command line).

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `t` | 94 | 2362.84 | 8.02% | 2.26% |
| `__monolith__` | 13 | 1133.56 | 3.98% | 2.64% |
| `lib/App/Ack` | 6 | 826.06 | 20.83% | 12.44% |
| `dev` | 17 | 464.86 | 17.14% | 6.38% |
| `lib/App` | 1 | 386.42 | 44.77% | 14.74% |
| `t/swamp` | 32 | 307.97 | 1.29% | 4.72% |
| `lib/App/Ack/Filter` | 12 | 199.14 | 3.98% | 92.81% |
| `xt` | 4 | 124.34 | 27.54% | 0.0% |
| `t/range` | 5 | 65.38 | 0.0% | 16.35% |
| `t/swamp/blib` | 2 | 28.32 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/App/Ack/Filter/FirstLineMatch.pm` -> **99.9999%** Exposure
- `lib/App/Ack/Filter/Match.pm` -> **99.9999%** Exposure
- `lib/App/Ack/Filter/Collection.pm` -> **99.593%** Exposure
- `lib/App/Ack/Filter/Extension.pm` -> **99.593%** Exposure
- `lib/App/Ack/Filter/ExtensionGroup.pm` -> **99.593%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `t/run_yaml_test.py` -> **100.0%** Exposure
- `xt/coding-standards.t` -> **99.9994%** Exposure
- `dev/timings.pl` -> **99.9966%** Exposure
- `lib/App/Ack/ConfigFinder.pm` -> **99.994%** Exposure
- `t/ack-x.t` -> **99.9897%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/App/Ack.pm` -> **5** Orphaned Functions | **0** Duplicates
- `lib/App/Ack/Filter/Collection.pm` -> **4** Orphaned Functions | **0** Duplicates
- `lib/App/Ack/Filter/Extension.pm` -> **4** Orphaned Functions | **0** Duplicates
- `lib/App/Ack/Filter/ExtensionGroup.pm` -> **4** Orphaned Functions | **0** Duplicates
- `lib/App/Ack/Filter/FirstLineMatch.pm` -> **4** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `7` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `687` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ack` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.286)
- **Top Global Matches:** file_cluster_3: 7.286, file_cluster_8: 17.676, file_cluster_6: 30.595
- **Magnitude:** 1091.06 | **LOC:** 2545 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.4%), Complexity Load (formerly Cognitive Load) (48.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `print_line_with_options` **(Many-Argument Workhorses)** (Impact: 96.7)
  * `pmif_context` **(Many-Argument Workhorses)** (Impact: 68.5)
  * `pmif_normal` **(Many-Argument Workhorses)** (Impact: 61.3)
  * `_compile_file_filter` **(Compute Cores)** (Impact: 59.3)
  * `pmif_passthru` **(Many-Argument Workhorses)** (Impact: 58.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 143 instances
* *State Mutation (weighted view):* 461
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 321`, Structural Keywords (return/def/void/export) `structural_boundaries: 274`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 175`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 15`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` App::Ack, App::Ack::ConfigLoader, App::Ack::File, App::Ack::Files, App::Ack::Filter, App::Ack::Filter::Collection, App::Ack::Filter::Default, App::Ack::Filter::Extension...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/Util.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.74)
- **Top Global Matches:** file_cluster_15: 6.74, file_cluster_11: 7.916, file_cluster_12: 8.245
- **Magnitude:** 617.52 | **LOC:** 1380 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **68** in-repo importer(s); it depends on **18**; blast radius 189.621; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (99.4%), Concurrency Surface (formerly Concurrency) (87.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 94.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_cmd` **(Compute Cores)** (Impact: 41.6)
    * *Intent:* # Run the given command, assuming that the command was created with # build_ack_invocation (and thus...
  * `build_ack_invocation` **(Compute Cores)** (Impact: 17.7)
  * `run_piped` **(Many-Argument Workhorses)** (Impact: 16.0)
  * `read_tests` **(Compute Cores)** (Impact: 15.8)
  * `_do_parent` **(I/O & Config Routines)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 60 instances
* *Async & Concurrency (weighted view):* 50
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 185
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 351`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 65`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 189.621
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.330051
  * `Imports (Out-Degree: 0):` Carp, Cwd, File::Next, File::Spec, File::Temp, IO::Pty, List::Util, Scalar::Util...
  * `Imported By (In-Degree: 68):` (Excluded from Brief to save tokens)

### `lib/App/Ack/ConfigLoader.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.623)
- **Top Global Matches:** file_cluster_9: 6.623, file_cluster_15: 8.404, file_cluster_16: 9.577
- **Magnitude:** 574.5 | **LOC:** 1198 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 11.771; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.9%), Complexity Load (formerly Cognitive Load) (31.3%)
- **Documentation Coverage:** 96.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_arg_spec` **(Many-Argument Workhorses)** (Impact: 69.6)
  * `_process_other` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `_options_used` **(Many-Argument Workhorses)** (Impact: 30.9)
    * *Intent:* # Processes the command line option and returns a hash of the options that were # used on the comman...
  * `_process_filetypes` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `_explode_sources` **(Many-Argument Workhorses)** (Impact: 27.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 257`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 96`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.771
  * `Betweenness (structural):` 0.000868 | `Closeness (structural):` 0.024155
  * `Imports (Out-Degree: 7):` App::Ack, App::Ack::ConfigDefault, App::Ack::ConfigFinder, App::Ack::Filter, App::Ack::Filter::Collection, App::Ack::Filter::Default, App::Ack::Filter::IsPath, File::Spec...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/App/Ack.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.758)
- **Top Global Matches:** file_cluster_6: 7.758, file_cluster_4: 9.616, file_cluster_15: 16.382
- **Magnitude:** 386.42 | **LOC:** 899 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **5**; blast radius 40.34; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.1%), Complexity Load (formerly Cognitive Load) (44.8%)
- **Documentation Coverage:** 59.1837% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `show_help` **(I/O & Config Routines)** (Impact: 45.5)
  * `build_regex` **(Many-Argument Workhorses)** (Impact: 42.5)
    * *Intent:* # Returns a regex object based on a string and command-line options. # Dies when the regex $str is u...
  * `ackbar` **(Compute Cores)** (Impact: 34.2)
  * `cathy` **(I/O & Config Routines)** (Impact: 22.8)
  * `build_all_regexes` **(Compute Cores)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 40.34
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.07422
  * `Imports (Out-Degree: 0):` Config, File::Basename, Pod::Usage, strict, warnings
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `dev/timings.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.952)
- **Top Global Matches:** file_cluster_9: 6.952, file_cluster_15: 7.47, file_cluster_16: 8.923
- **Magnitude:** 188.92 | **LOC:** 408 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `time_ack` **(Many-Argument Workhorses)** (Impact: 23.1)
  * `grab_versions` **(Compute Cores)** (Impact: 13.1)
  * `color` **(I/O & Config Routines)** (Impact: 9.1)
  * `create_format` **(Compute Cores)** (Impact: 6.8)
  * `counts_valid` **(Compute Cores)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 34 instances
* *Async & Concurrency (weighted view):* 12
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 37`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` File::Next, File::Spec, Getopt::Long, JSON, List::Util, Term::ANSIColor, Time::HiRes, Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Ack/File.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.632)
- **Top Global Matches:** file_cluster_15: 5.632, file_cluster_11: 7.243, file_cluster_16: 7.944
- **Magnitude:** 104.44 | **LOC:** 232 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 9.44; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Connectivity (formerly Api Exposure) (48.1%)
- **Documentation Coverage:** 10.5263% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `may_be_present` **(Compute Cores)** (Impact: 21.1)
  * `firstliney` **(Compute Cores)** (Impact: 12.8)
  * `reset` **(Compute Cores)** (Impact: 7.7)
  * `open` **(Compute Cores)** (Impact: 6.4)
  * `close` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 9 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.44
  * `Betweenness (structural):` 0.000106 | `Closeness (structural):` 0.023783
  * `Imports (Out-Degree: 1):` App::Ack, File::Spec, strict, warnings
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `t/run_yaml_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.446)
- **Top Global Matches:** file_cluster_15: 7.446, file_cluster_9: 8.389, file_cluster_16: 9.258
- **Magnitude:** 96.18 | **LOC:** 122 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.388; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.4%), Complexity Load (formerly Cognitive Load) (34.1%), Debt Markers (formerly Tech Debt) (22.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_case` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* """ Runs an individual case from the YAML. """
  * `test_all_yaml_files` **(I/O & Config Routines)** (Impact: 6.9)
    * *Intent:* """ Walk all the YAML files and run their tests. """
  * `massage_case` **(Defensive Guards)** (Impact: 6.4)
    * *Intent:* """ Takes the raw case from the YAML and sets defaults. """
  * `expected_lines` **(Compute Cores)** (Impact: 4.7)
    * *Intent:* """ Gets the lines expected from the case, adjusting on the settings. """
  * `show_diff` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* """ Shows the diffs between two sets of strings """
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 19 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 5`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` difflib, glob, logging, os, subprocess, sys, yaml
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/range.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.428)
- **Top Global Matches:** file_cluster_10: 4.428, file_cluster_2: 4.923, file_cluster_13: 4.933
- **Magnitude:** 72.66 | **LOC:** 281 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.5%), Guard Balance (formerly Safety Score) (54.4%), Complexity Load (formerly Cognitive Load) (12.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 20`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, end, lib, range, start, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `xt/man.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.519)
- **Top Global Matches:** file_cluster_8: 9.519, file_cluster_6: 10.723, file_cluster_4: 18.222
- **Magnitude:** 61.68 | **LOC:** 132 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (60.4%), Complexity Load (formerly Cognitive Load) (45.7%), Connectivity (formerly Api Exposure) (5.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_populate_man_options` **(I/O & Config Routines)** (Impact: 24.6)
  * `check_for_option_in_man_output` **(Compute Cores)** (Impact: 5.1)
  * `get_man_options` **(Interface Declarations)** (Impact: 2.2)
  * `strip_special_chars` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Data::Dumper, Test::More, Util, lib, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Ack/ConfigFinder.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.564)
- **Top Global Matches:** file_cluster_9: 7.564, file_cluster_15: 8.621, file_cluster_16: 9.293
- **Magnitude:** 61.58 | **LOC:** 148 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 6.258; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (45.6%), Debt Markers (formerly Tech Debt) (27.2%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_config_files` **(I/O & Config Routines)** (Impact: 12.0)
  * `_remove_redundancies` **(Compute Cores)** (Impact: 9.3)
  * `_check_for_ackrc` **(I/O & Config Routines)** (Impact: 4.6)
  * `new` **(Type Conversions)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 10`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.258
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.019726
  * `Imports (Out-Degree: 1):` App::Ack, Cwd, File::Spec, if, strict, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `dev/find-minimum-dep-versions.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.847)
- **Top Global Matches:** file_cluster_15: 5.847, file_cluster_2: 6.254, file_cluster_17: 7.137
- **Magnitude:** 53.54 | **LOC:** 161 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.388; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.9%), Complexity Load (formerly Cognitive Load) (41.7%), Connectivity (formerly Api Exposure) (4.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_releases` **(Compute Cores)** (Impact: 8.1)
  * `bisect` **(Compute Cores)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Capture::Tiny, File::Spec, File::Temp, MetaCPAN::API, feature, strict, suitable, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Ack/Files.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.436)
- **Top Global Matches:** file_cluster_10: 6.436, file_cluster_15: 7.289, file_cluster_2: 8.421
- **Magnitude:** 39.22 | **LOC:** 133 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.61; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.7%), Guard Balance (formerly Safety Score) (53.3%), Complexity Load (formerly Cognitive Load) (20.1%), Debt Markers (formerly Tech Debt) (19.8%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_argv` **(Many-Argument Workhorses)** (Impact: 5.3)
  * `_generate_error_handler` **(Callbacks & Closures)** (Impact: 4.8)
  * `next` **(Compute Cores)** (Impact: 4.7)
  * `from_stdin` **(Callbacks & Closures)** (Impact: 3.7)
  * `from_file` **(Type Conversions)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004831
  * `Imports (Out-Degree: 2):` App::Ack, App::Ack::File, File::Next, strict, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `t/ack-x.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.985)
- **Top Global Matches:** file_cluster_13: 4.985, file_cluster_10: 5.7, file_cluster_2: 5.948
- **Magnitude:** 38.52 | **LOC:** 107 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.8%), Complexity Load (formerly Cognitive Load) (43.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, lib, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dev/linecount-fork` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.385)
- **Top Global Matches:** file_cluster_10: 6.385, file_cluster_2: 7.04, file_cluster_17: 7.885
- **Magnitude:** 36.74 | **LOC:** 46 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.388; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.2%), Complexity Load (formerly Cognitive Load) (85.8%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` File::Next, IO::Handle, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/ack-passthru.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.557)
- **Top Global Matches:** file_cluster_10: 6.557, file_cluster_15: 6.917, file_cluster_13: 6.954
- **Magnitude:** 35.58 | **LOC:** 188 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Guard Balance (formerly Safety Score) (56.6%), Complexity Load (formerly Cognitive Load) (24.4%), Connectivity (formerly Api Exposure) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `color_match` **(Compute Cores)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, lib, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `xt/coding-standards.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.94)
- **Top Global Matches:** file_cluster_10: 4.94, file_cluster_2: 6.118, file_cluster_13: 6.998
- **Magnitude:** 33.88 | **LOC:** 59 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (58.9%), Guard Balance (formerly Safety Score) (55.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` File::Next, Test::More, Util, embedded, lib, strict, trailing, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/App/Ack/Filter/Collection.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.388)
- **Top Global Matches:** file_cluster_15: 5.388, file_cluster_11: 7.69, file_cluster_2: 7.853
- **Magnitude:** 32.1 | **LOC:** 72 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 5.039; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.6%), Mutation Surface (formerly State Flux) (50.0%), Guard Balance (formerly Safety Score) (49.1%), Complexity Load (formerly Cognitive Load) (16.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filter` **(Compute Cores)** (Impact: 9.3)
  * `add` **(Compute Cores)** (Impact: 7.6)
  * `new` **(Type Conversions)** (Impact: 1.8)
  * `inspect` **(Type Conversions)** (Impact: 1.7)
  * `to_string` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.039
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017391
  * `Imports (Out-Degree: 0):` parent, strict, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `t/process-substitution.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.78)
- **Top Global Matches:** file_cluster_2: 5.78, file_cluster_17: 6.813, file_cluster_13: 7.154
- **Magnitude:** 30.84 | **LOC:** 58 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (69.8%), Guard Balance (formerly Safety Score) (59.9%), Mutation Surface (formerly State Flux) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, lib, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/00-load.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.594)
- **Top Global Matches:** file_cluster_7: 5.594, file_cluster_12: 6.651, file_cluster_5: 8.669
- **Magnitude:** 27.96 | **LOC:** 63 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (56.4%), Complexity Load (formerly Cognitive Load) (33.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`
* *Architecture:* Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` App::Ack, File::Next, File::Spec, Getopt::Long, Pod::Perldoc, Pod::Text, Pod::Usage, Term::ANSIColor...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/ack-n.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.841)
- **Top Global Matches:** file_cluster_13: 4.841, file_cluster_2: 5.857, file_cluster_17: 6.747
- **Magnitude:** 27.86 | **LOC:** 60 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (59.9%), Complexity Load (formerly Cognitive Load) (47.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, lib, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/ack-w.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.893)
- **Top Global Matches:** file_cluster_9: 6.893, file_cluster_16: 12.642, file_cluster_15: 12.714
- **Magnitude:** 27.72 | **LOC:** 152 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (66.9%), Guard Balance (formerly Safety Score) (51.1%), Complexity Load (formerly Cognitive Load) (13.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_good_and_bad` **(I/O & Config Routines)** (Impact: 16.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, lib, output, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/ack-type.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.58)
- **Top Global Matches:** file_cluster_2: 3.58, file_cluster_13: 4.777, file_cluster_17: 5.205
- **Magnitude:** 27.22 | **LOC:** 154 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (76.9%), Guard Balance (formerly Safety Score) (53.4%), Complexity Load (formerly Cognitive Load) (10.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, lib, lines, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/swamp/Rakefile` (RUBY | Tier 1)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.062)
- **Top Global Matches:** file_cluster_10: 6.062, file_cluster_2: 7.799, file_cluster_15: 8.154
- **Magnitude:** 26.94 | **LOC:** 65 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.388; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (57.7%), Complexity Load (formerly Cognitive Load) (22.3%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `announce` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` hoe, rubygems
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/ack-help.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.265)
- **Top Global Matches:** file_cluster_11: 7.265, file_cluster_15: 7.346, file_cluster_9: 8.409
- **Magnitude:** 26.92 | **LOC:** 72 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.0%), Guard Balance (formerly Safety Score) (51.4%), Complexity Load (formerly Cognitive Load) (27.7%), Connectivity (formerly Api Exposure) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_populate_help_options` **(I/O & Config Routines)** (Impact: 7.2)
  * `option_in_usage` **(Compute Cores)** (Impact: 6.5)
  * `get_help_options` **(Interface Declarations)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, lib, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/ack-type-del.t` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.804)
- **Top Global Matches:** file_cluster_2: 4.804, file_cluster_17: 6.024, file_cluster_13: 6.316
- **Magnitude:** 26.68 | **LOC:** 48 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (51.4%), Complexity Load (formerly Cognitive Load) (26.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.388
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Test::More, Util, lib, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `t/forbidden-options.t` (PERL) | Magnitude: 16.74 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Imports & Includes (import: 7), Branches & Conditionals (branch: 6)
- `dev/record-options` (PERL) | Magnitude: 18.46 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 6), Imports & Includes (import: 5), Defensive Checks (assert/try/guards) (safety: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `t/swamp/foo_test.py` (PYTHON) | Magnitude: 3.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `t/swamp/test_foo.py` (PYTHON) | Magnitude: 3.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `lib/App/Ack/ConfigDefault.pm` (PERL) | Magnitude: 25.22 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 217), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 8), Bitwise Operations (bitwise_ops: 7)
- `t/ack-help.t` (PERL) | Magnitude: 26.92 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 10), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `t/ack-ignore-file.t` (PERL) | Magnitude: 16.34 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Comprehensions & Collection Pipelines (comprehensions: 8), Test Assertions (test: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `t/noenv.t` (PERL) | Magnitude: 16.12 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `dev/generate-rgb-codes.pl` (PERL) | Magnitude: 25.78 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 42), Space Indentation (indent_spaces: 40), Branches & Conditionals (branch: 9), Commented-Out Code (dead_code: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/App/Ack/ConfigLoader.pm` -> **Severity: 0.087** (Bridge: 0.0009 * Flux: 99.8496%)
- `t/FilterTest.pm` -> **Severity: 0.016** (Bridge: 0.0003 * Flux: 50.0%)
- `lib/App/Ack/File.pm` -> **Severity: 0.011** (Bridge: 0.0001 * Flux: 99.3094%)
- `lib/App/Ack/Filter.pm` -> **Severity: 0.004** (Bridge: 0.0003 * Flux: 13.0108%)
- `lib/App/Ack/ConfigFinder.pm` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.994%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `t/Util.pm` -> **Severity: 20.136** (Embedded: 0.3301 * Error Risk: 61.0077%)
- `lib/App/Ack.pm` -> **Severity: 4.39** (Embedded: 0.0742 * Error Risk: 59.1434%)
- `lib/App/Ack/Filter.pm` -> **Severity: 1.543** (Embedded: 0.0322 * Error Risk: 47.9012%)
- `lib/App/Ack/ConfigLoader.pm` -> **Severity: 1.52** (Embedded: 0.0242 * Error Risk: 62.9297%)
- `lib/App/Ack/ConfigFinder.pm` -> **Severity: 1.374** (Embedded: 0.0197 * Error Risk: 69.6408%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `t/Util.pm` -> **Severity: 17878.549** (Blast Radius: 189.621 * Doc Risk: 94.2857%)
- `lib/App/Ack.pm` -> **Severity: 2387.47** (Blast Radius: 40.34 * Doc Risk: 59.1837%)
- `lib/App/Ack/ConfigLoader.pm` -> **Severity: 1131.826** (Blast Radius: 11.771 * Doc Risk: 96.1538%)
- `t/FilterTest.pm` -> **Severity: 1010.9** (Blast Radius: 10.109 * Doc Risk: 100.0%)
- `lib/App/Ack/Filter/Inverse.pm` -> **Severity: 829.6** (Blast Radius: 8.296 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 113 literal sites + 2 sites through wrappers = 115
- **`panics_and_aborts`:** 180 literal sites + 15 sites through wrappers = 195

- `safe_chdir` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `t/Util.pm`
- `safe_mkdir` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `t/Util.pm`
- `_pic_decode` (function, debug_prints, primitive): 2 call sites in 1 files -- `lib/App/Ack.pm`
- `_pic_decode` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `lib/App/Ack.pm`
- `getcwd_clean` (function, panics_and_aborts, primitive): 2 call sites in 2 files -- `t/Util.pm`
- `untaint` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `t/Util.pm`
- `touch_ackrc` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `t/Util.pm`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 959 call pairs -- scoped 23.8%, unique 0.0%, ambiguous 0.7%, external 75.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 892 | 25.0% | 0.0% | 0.8% | 74.2% |
| ruby | 32 | 3.1% | 0.0% | 0.0% | 96.9% |
| python | 29 | 13.8% | 0.0% | 0.0% | 86.2% |
| shell | 5 | 0.0% | 0.0% | 0.0% | 100.0% |
| lua | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 58 source files by call graph, 0 headers by include count, 142 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `t/Util.pm` | 16 | 19 | 35 |
| `lib/App/Ack.pm` | 8 | 31 | 37 |
| `lib/App/Ack/Filter.pm` | 2 | 4 | 5 |
| `lib/App/Ack/ConfigDefault.pm` | 1 | 2 | 4 |
| `lib/App/Ack/ConfigLoader.pm` | 1 | 1 | 8 |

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
