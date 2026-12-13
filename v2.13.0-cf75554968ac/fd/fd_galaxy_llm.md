# ARCHITECTURAL_BRIEF: fd
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/sharkdp/fd.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 45 analyzed artifact(s), 6675 LOC.
- **Load-bearing artifact:** `src/filesystem.rs` -- 7 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/main.rs` -- pulls in 43 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/walk.rs` at magnitude 307.3 (structural weight, not risk).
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
| Total Artifacts | 54 |
| Analyzed Artifacts (Scanned) | 45 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 6675 |
| Volatility Index | 0.089 |
| % Scanned of codebase = | 83.3% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4025 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.087 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 24.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.7778 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 23 | 6166 | 51.1% |
| MARKDOWN | 8 | 0 | 17.8% |
| YAML | 5 | 323 | 11.1% |
| PLAINTEXT | 3 | 0 | 6.7% |
| SHELL | 3 | 156 | 6.7% |
| XML | 2 | 1 | 4.4% |
| MAKEFILE | 1 | 29 | 2.2% |

## 4.1 SOURCE ENCODINGS
All 45 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 42%, Large Core Modules (3) 20%, State Mutators Files 11%, Declarative / Non-Code 9%, Generic / Templated Code Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 33 | 73.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 11 | 24.4% |
| Static: Minified & Vendor Opaque Mass | 1 | 2.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `.toml`: 2x Excluded (Unsupported Extension: '.toml'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.toml)
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 39.6 | 7.1 | 4.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 28.6 | 47.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 7.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.0 | 2.3 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 83.8 | 23.4 | 12.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 13.3 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.4 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 13.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.7 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 8 | 3 | 0 | `src/walk.rs` |
| cleanup | 3 | 3 | 0 | `doc/screencast.sh` |
| guards | 117 | 21 | 6 | `src/walk.rs` |
| danger | 138 | 14 | 8 | `tests/tests.rs` |
| concurrency | 22 | 5 | 1 | `src/walk.rs` |
| connectivity | 221 | 23 | 14 | `src/cli.rs` |
| io | 73 | 13 | 4 | `tests/tests.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `tests/tests.rs` |
| time | 14 | 5 | 1 | `src/filter/time.rs` |
| serialization | 1 | 1 | 0 | `scripts/create-deb.sh` |
| regex | 7 | 3 | 0 | `scripts/version-bump.sh` |
| events | 11 | 2 | 0 | `src/walk.rs` |
| tests | 241 | 14 | 13 | `tests/tests.rs` |
| docs | 478 | 21 | 27 | `src/cli.rs` |
| debt | 31 | 8 | 2 | `.github/workflows/CICD.yml` |
| mutation | 838 | 24 | 65 | `tests/tests.rs` |
| dead_code | 128 | 5 | 1 | `tests/tests.rs` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 5 | 3 | 0 | `doc/screencast.sh` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/tests.rs` (Hits: 26)
- `scripts/create-deb.sh` (Hits: 12)
- `tests/testenv/mod.rs` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **filesystem.rs** (`src/filesystem.rs`) — 7 inbound connections
2. **config.rs** (`src/config.rs`) — 5 inbound connections
3. **dir_entry.rs** (`src/dir_entry.rs`) — 5 inbound connections
4. **error.rs** (`src/error.rs`) — 5 inbound connections
5. **mod.rs** (`src/exec/mod.rs`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **main.rs** (`src/main.rs`) — 43 outbound dependencies
2. **walk.rs** (`src/walk.rs`) — 38 outbound dependencies
3. **cli.rs** (`src/cli.rs`) — 22 outbound dependencies
4. **mod.rs** (`src/exec/mod.rs`) — 21 outbound dependencies
5. **tests.rs** (`tests/tests.rs`) — 20 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `spawn_senders` **(Many-Argument Workhorses)** (@ `src/walk.rs`) -> Impact: **93.1** | LOC: 182
  * *Intent:* /// Spawn the sender threads.
- `construct_config` **(Many-Argument Workhorses)** (@ `src/main.rs`) -> Impact: **57.5** | LOC: 146
- `should_ignore` **(Compute Cores)** (@ `src/filetypes.rs`) -> Impact: **47.9** | LOC: 22
- `print_entry` **(Defensive Guards)** (@ `src/output.rs`) -> Impact: **31.4** | LOC: 27
  * *Intent:* // TODO: this function is performance critical and can probably be optimized
- `print_entry_colorized` **(Many-Argument Workhorses)** (@ `src/output.rs`) -> Impact: **27.1** | LOC: 50
  * *Intent:* // TODO: this function is performance critical and can probably be optimized
- `determine_ls_command` **(Compute Cores)** (@ `src/main.rs`) -> Impact: **25.4** | LOC: 83
- `poll` **(Compute Cores)** (@ `src/walk.rs`) -> Impact: **25.2** | LOC: 52
  * *Intent:* /// Wait for a result or state change.
- `create_working_directory` **(Compute Cores)** (@ `tests/testenv/mod.rs`) -> Impact: **24.3** | LOC: 35
  * *Intent:* /// Create the working directory and the test files.
- `build_walker` **(Many-Argument Workhorses)** (@ `src/walk.rs`) -> Impact: **23.7** | LOC: 58
- `parse_opt` **(Defensive Guards)** (@ `src/filter/size.rs`) -> Impact: **21.5** | LOC: 34

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 12 | 1084.48 | 8.05% | 4.02% |
| `tests` | 1 | 294.34 | 1.95% | 0.0% |
| `src/exec` | 3 | 231.78 | 9.65% | 28.84% |
| `src/fmt` | 2 | 154.28 | 18.38% | 17.37% |
| `src/filter` | 4 | 153.92 | 5.53% | 0.0% |
| `tests/testenv` | 1 | 140.82 | 2.89% | 0.0% |
| `__monolith__` | 7 | 49.24 | 0.0% | 0.0% |
| `doc` | 6 | 37.9 | 0.0% | 0.0% |
| `.github/ISSUE_TEMPLATE` | 4 | 28.36 | 0.0% | 25.0% |
| `.github` | 2 | 25.8 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/bug_report.yaml` -> **99.9996%** Exposure
- `src/exec/mod.rs` -> **86.5177%** Exposure
- `src/fmt/mod.rs` -> **34.732%** Exposure
- `src/output.rs` -> **32.044%** Exposure
- `src/main.rs` -> **16.1416%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scripts/create-deb.sh` -> **99.993%** Exposure
- `src/fmt/mod.rs` -> **99.993%** Exposure
- `src/exec/mod.rs` -> **72.8023%** Exposure
- `doc/screencast.sh` -> **68.9974%** Exposure
- `scripts/version-bump.sh` -> **68.9974%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/tests.rs` -> **97** Orphaned Functions | **0** Duplicates
- `src/exec/mod.rs` -> **17** Orphaned Functions | **0** Duplicates
- `tests/testenv/mod.rs` -> **9** Orphaned Functions | **0** Duplicates
- `src/fmt/mod.rs` -> **4** Orphaned Functions | **0** Duplicates
- `src/main.rs` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `272` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/walk.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.828)
- **Top Global Matches:** file_cluster_4: 7.828, file_cluster_12: 11.031, file_cluster_0: 11.188
- **Magnitude:** 307.3 | **LOC:** 739 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **38**; blast radius 13.948; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (93.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.4%), Mutation Surface (formerly State Flux) (47.9%)
- **Documentation Coverage:** 48.3871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spawn_senders` **(Many-Argument Workhorses)** (Impact: 93.1)
    * *Intent:* /// Spawn the sender threads.
  * `poll` **(Compute Cores)** (Impact: 25.2)
    * *Intent:* /// Wait for a result or state change.
  * `build_walker` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `scan` **(Compute Cores)** (Impact: 14.0)
    * *Intent:* /// Perform the recursive scan.
  * `receive` **(Defensive Guards)** (Impact: 12.0)
    * *Intent:* /// Run the receiver work, either on this thread or a pool of background /// threads (for --exec).
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 43`, Test Assertions `test: 9`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.948
  * `Betweenness (structural):` 0.012156 | `Closeness (structural):` 0.069632
  * `Imports (Out-Degree: 8):` anyhow::Result, anyhow::anyhow, crate::config::Config, crate::dir_entry::DirEntry, crate::error::print_error, crate::exec, crate::exit_codes::ExitCode, crate::exit_codes::merge_exitcodes...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.943)
- **Top Global Matches:** file_cluster_12: 6.943, file_cluster_13: 8.256, file_cluster_7: 8.742
- **Magnitude:** 294.34 | **LOC:** 2761 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 10.936; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (2.4%), Complexity Load (formerly Cognitive Load) (2.0%)
- **Documentation Coverage:** 47.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exec_batch_multi` **(I/O & Config Routines)** (Impact: 5.3)
  * `test_symlink_as_root` **(I/O & Config Routines)** (Impact: 5.0)
    * *Intent:* /// Symlink as search directory
  * `test_file_system_boundaries` **(Annotated & Test Methods)** (Impact: 4.9)
    * *Intent:* // File system boundaries (--one-file-system) // Limited to Unix because, to the best of my knowledg...
  * `test_exec_batch_with_limit` **(Annotated & Test Methods)** (Impact: 4.8)
  * `test_symlink_and_full_path` **(Annotated & Test Methods)** (Impact: 4.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 105`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 97`
* *Architecture:* File & Network I/O `io: 26`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 63`, Test Assertions `test: 106`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.936
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` testenv, crate::testenv::TestEnv, jiff::Timestamp, nix::unistd::Gid, nix::unistd::Group, nix::unistd::Uid, nix::unistd::User, normpath::PathExt...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/main.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.014)
- **Top Global Matches:** file_cluster_4: 7.014, file_cluster_9: 11.305, file_cluster_15: 11.439
- **Magnitude:** 193.9 | **LOC:** 502 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **43**; blast radius 10.936; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.6%), Mutation Surface (formerly State Flux) (44.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.5%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `construct_config` **(Many-Argument Workhorses)** (Impact: 57.5)
  * `determine_ls_command` **(Compute Cores)** (Impact: 25.4)
  * `run` **(Defensive Guards)** (Impact: 12.9)
  * `build_pattern_regex` **(Compute Cores)** (Impact: 12.7)
  * `extract_time_constraints` **(Defensive Guards)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 11`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.936
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` cli, config, dir_entry, error, exec, exit_codes, filesystem, filetypes...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/exec/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.335)
- **Top Global Matches:** file_cluster_5: 6.335, file_cluster_12: 8.018, file_cluster_0: 9.108
- **Magnitude:** 162.2 | **LOC:** 474 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **21**; blast radius 27.966; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (86.5%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (72.8%), Guard Balance (formerly Safety Score) (55.7%)
- **Documentation Coverage:** 97.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute_batch` **(Generic / Templated Code)** (Impact: 17.2)
  * `push` **(Compute Cores)** (Impact: 14.8)
  * `new` **(Compute Cores)** (Impact: 13.5)
  * `finish` **(Compute Cores)** (Impact: 9.1)
  * `new_batch` **(Generic / Templated Code)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 12`, Test Assertions `test: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.966
  * `Betweenness (structural):` 0.035765 | `Closeness (structural):` 0.116883
  * `Imports (Out-Degree: 4):` command, job, anyhow::Result, anyhow::bail, argmax::Command, crate::exec::command::OutputBuffer, crate::exit_codes::ExitCode, crate::exit_codes::merge_exitcodes...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/cli.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.111)
- **Top Global Matches:** file_cluster_0: 7.111, file_cluster_15: 8.158, file_cluster_12: 8.33
- **Magnitude:** 155.04 | **LOC:** 949 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 12.724; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.0%), Guard Balance (formerly Safety Score) (47.9%)
- **Documentation Coverage:** 96.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `search_paths` **(Compute Cores)** (Impact: 12.6)
  * `normalize_path` **(Compute Cores)** (Impact: 9.2)
  * `strip_cwd_prefix` **(Defensive Guards)** (Impact: 5.6)
  * `ensure_current_directory_exists` **(State Mutators)** (Impact: 4.7)
  * `update_from_arg_matches` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 58`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 226`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.724
  * `Betweenness (structural):` 0.000176 | `Closeness (structural):` 0.022727
  * `Imports (Out-Degree: 5):` anyhow::anyhow, clap::Arg, clap::ArgAction, clap::ArgGroup, clap::ArgMatches, clap::Command, clap::Parser, clap::ValueEnum...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/testenv/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.681)
- **Top Global Matches:** file_cluster_12: 7.681, file_cluster_5: 7.782, file_cluster_0: 8.011
- **Magnitude:** 140.82 | **LOC:** 345 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 20.233; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.9%), Connectivity (formerly Api Exposure) (9.7%), Complexity Load (formerly Cognitive Load) (2.9%)
- **Documentation Coverage:** 23.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_working_directory` **(Compute Cores)** (Impact: 24.3)
    * *Intent:* /// Create the working directory and the test files.
  * `create_broken_symlink` **(Generic / Templated Code)** (Impact: 9.6)
    * *Intent:* /// Create a broken symlink at the given path in the temp_dir.
  * `normalize_output` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* /// Normalize the output for comparison.
  * `assert_error_subdirectory` **(Many-Argument Workhorses)** (Impact: 7.9)
    * *Intent:* /// Assert that calling *fd* in the specified path under the root working directory, /// and with th...
  * `create_config_directory_with_global_ignore` **(Generic / Templated Code)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 16`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 27`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022727
  * `Imports (Out-Degree: 0):` std::env, std::fs, std::io, std::io::Write, std::os::unix, std::os::windows, std::path::Path, std::path::PathBuf...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/fmt/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.565)
- **Top Global Matches:** file_cluster_12: 7.565, file_cluster_5: 9.115, file_cluster_15: 9.193
- **Magnitude:** 137.58 | **LOC:** 282 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **18**; blast radius 28.476; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%), Debt Markers (formerly Tech Debt) (34.7%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `replace_separator` **(Many-Argument Workhorses)** (Impact: 14.6)
    * *Intent:* /// Replace the path separator in the input with the custom separator string. If path_separator /// ...
  * `fmt` **(Compute Cores)** (Impact: 14.4)
  * `parse` **(Compute Cores)** (Impact: 13.8)
  * `generate` **(Many-Argument Workhorses)** (Impact: 9.5)
    * *Intent:* /// Generate a result string from this template. If path_separator is Some, then it will replace ///...
  * `token_from_pattern_id` **(Compute Cores)** (Impact: 3.4)
    * *Intent:* // Convert the id from an aho-corasick match to the // appropriate token
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 29`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 15`, Test Assertions `test: 9`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.476
  * `Betweenness (structural):` 0.006078 | `Closeness (structural):` 0.125874
  * `Imports (Out-Degree: 1):` input, Token::*, aho_corasick::AhoCorasick, self::*, self::input::basename, self::input::dirname, self::input::remove_extension, std::borrow::Cow...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/output.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.865)
- **Top Global Matches:** file_cluster_0: 6.865, file_cluster_15: 8.575, file_cluster_13: 9.13
- **Magnitude:** 103.76 | **LOC:** 176 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 12.611; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (52.9%), Guard Balance (formerly Safety Score) (47.9%), Debt Markers (formerly Tech Debt) (32.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `print_entry` **(Defensive Guards)** (Impact: 31.4)
    * *Intent:* // TODO: this function is performance critical and can probably be optimized
  * `print_entry_colorized` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* // TODO: this function is performance critical and can probably be optimized
  * `print_entry_uncolorized` **(Generic / Templated Code)** (Impact: 10.8)
  * `print_trailing_slash` **(Many-Argument Workhorses)** (Impact: 7.7)
    * *Intent:* // Display a trailing slash if the path is a directory and the config option is enabled. // If the p...
  * `print_entry_uncolorized_base` **(Defensive Guards)** (Impact: 6.7)
    * *Intent:* // TODO: this function is performance critical and can probably be optimized
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.611
  * `Betweenness (structural):` 0.005638 | `Closeness (structural):` 0.060606
  * `Imports (Out-Degree: 4):` crate::config::Config, crate::dir_entry::DirEntry, crate::fmt::FormatTemplate, crate::hyperlink::PathUrl, lscolors::Indicator, lscolors::LsColors, lscolors::Style, std::borrow::Cow...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/filesystem.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.652)
- **Top Global Matches:** file_cluster_0: 6.652, file_cluster_13: 7.394, file_cluster_10: 8.719
- **Magnitude:** 69.68 | **LOC:** 157 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **12**; blast radius 119.355; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.5%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_empty` **(Defensive Guards)** (Impact: 13.6)
  * `is_existing_directory` **(State Mutators)** (Impact: 4.5)
  * `default_path_separator` **(Generic / Templated Code)** (Impact: 4.5)
    * *Intent:* /// Default value for the path_separator, mainly for MSYS/MSYS2, which set the MSYSTEM /// environme...
  * `absolute_path` **(Generic / Templated Code)** (Impact: 3.5)
  * `osstr_to_bytes` **(Generic / Templated Code)** (Impact: 3.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 17`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 17`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 6`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 119.355
  * `Betweenness (structural):` 0.024577 | `Closeness (structural):` 0.181818
  * `Imports (Out-Degree: 1):` crate::dir_entry, normpath::PathExt, self::strip_current_dir, std::borrow::Cow, std::env, std::ffi::OsStr, std::fs, std::io...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/dir_entry.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.657)
- **Top Global Matches:** file_cluster_0: 5.657, file_cluster_10: 8.142, file_cluster_13: 8.294
- **Magnitude:** 62.86 | **LOC:** 156 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 126.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.0%), Complexity Load (formerly Cognitive Load) (6.2%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stripped_path` **(State Mutators)** (Impact: 5.5)
    * *Intent:* /// Returns the path as it should be presented to the user.
  * `into_stripped_path` **(State Mutators)** (Impact: 5.5)
    * *Intent:* /// Returns the path as it should be presented to the user.
  * `file_name` **(Callbacks & Closures)** (Impact: 3.6)
  * `metadata` **(State Mutators)** (Impact: 3.2)
  * `path` **(State Mutators)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 126.019
  * `Betweenness (structural):` 0.038055 | `Closeness (structural):` 0.155844
  * `Imports (Out-Degree: 2):` crate::config::Config, crate::filesystem::strip_current_dir, lscolors::Colorable, lscolors::LsColors, lscolors::Style, std::cell::OnceCell, std::ffi::OsString, std::fs::FileType...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/filetypes.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.409)
- **Top Global Matches:** file_cluster_1: 8.409, file_cluster_3: 48.594, file_cluster_8: 70.313
- **Magnitude:** 59.68 | **LOC:** 44 | **CtrlFlow:** 66.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 21.831; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.0%), Complexity Load (formerly Cognitive Load) (21.5%), Test Surface (formerly Verification) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `should_ignore` **(Compute Cores)** (Impact: 47.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.831
  * `Betweenness (structural):` 0.001057 | `Closeness (structural):` 0.099174
  * `Imports (Out-Degree: 2):` crate::dir_entry, crate::filesystem, faccess::PathExt
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/filter/time.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.471)
- **Top Global Matches:** file_cluster_5: 8.471, file_cluster_7: 9.878, file_cluster_14: 10.662
- **Magnitude:** 50.44 | **LOC:** 203 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 24.674; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (41.7%), Mutation Surface (formerly State Flux) (11.4%), Complexity Load (formerly Cognitive Load) (6.9%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_str` **(Defensive Guards)** (Impact: 16.5)
  * `is_time_filter_applicable` **(I/O & Config Routines)** (Impact: 6.4)
  * `applies_to` **(State Mutators)** (Impact: 3.8)
  * `set` **(Callbacks & Closures)** (Impact: 1.9)
  * `before` **(Generic / Templated Code)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 27`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.674
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.120393
  * `Imports (Out-Degree: 0):` jiff::Span, jiff::Timestamp, jiff::Zoned, jiff::civil::DateTime, jiff::tz::TimeZone, self::*, std::time::Duration, std::time::SystemTime...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/exec/command.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.338)
- **Top Global Matches:** file_cluster_15: 6.338, file_cluster_0: 7.705, file_cluster_16: 8.286
- **Magnitude:** 46.88 | **LOC:** 116 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 19.58; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.7%), Connectivity (formerly Api Exposure) (38.5%), Mutation Surface (formerly State Flux) (35.4%), Complexity Load (formerly Cognitive Load) (11.3%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute_commands` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* /// Executes a command.
  * `write` **(Compute Cores)** (Impact: 8.4)
  * `handle_cmd_error` **(State Mutators)** (Impact: 5.9)
  * `push` **(Parameter Forwarders)** (Impact: 2.1)
  * `new` **(State Mutators)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.58
  * `Betweenness (structural):` 0.002378 | `Closeness (structural):` 0.093681
  * `Imports (Out-Degree: 2):` argmax::Command, crate::error::print_error, crate::exit_codes::ExitCode, std::io, std::io::Write
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/filter/owner.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.576)
- **Top Global Matches:** file_cluster_0: 6.576, file_cluster_15: 8.955, file_cluster_10: 9.158
- **Magnitude:** 43.76 | **LOC:** 141 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 26.837; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.3%), Connectivity (formerly Api Exposure) (37.0%), Complexity Load (formerly Cognitive Load) (6.5%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_string` **(Defensive Guards)** (Impact: 15.7)
    * *Intent:* /// Parses an owner constraint /// Returns an error if the string is invalid /// Returns Ok(None) wh...
  * `parse` **(Generic / Templated Code)** (Impact: 9.6)
  * `filter_ignore` **(Generic / Templated Code)** (Impact: 4.6)
    * *Intent:* /// If self is a no-op (ignore both uid and gid) then return `None`, otherwise wrap in a `Some`
  * `check` **(State Mutators)** (Impact: 3.8)
  * `matches` **(Parameter Forwarders)** (Impact: 3.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.837
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.131016
  * `Imports (Out-Degree: 0):` anyhow::Result, anyhow::anyhow, nix::unistd::Group, nix::unistd::User, self::Check::*, self::OwnerFilter, std::fs, std::os::unix::fs::MetadataExt
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/filter/size.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.338)
- **Top Global Matches:** file_cluster_5: 7.338, file_cluster_12: 7.427, file_cluster_7: 8.924
- **Magnitude:** 42.56 | **LOC:** 220 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 26.479; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.7%), Connectivity (formerly Api Exposure) (43.9%), Complexity Load (formerly Cognitive Load) (8.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_opt` **(Defensive Guards)** (Impact: 21.5)
  * `is_within` **(State Mutators)** (Impact: 3.8)
  * `from_string` **(Generic / Templated Code)** (Impact: 1.6)
  * `is_within_less_than` **(Annotated & Test Methods)** (Impact: 1.2)
  * `is_within_less_than_equal` **(Annotated & Test Methods)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Test Assertions `test: 13`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.479
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.127273
  * `Imports (Out-Degree: 0):` anyhow::anyhow, regex::Regex, self::*, std::sync::OnceLock
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/config.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.235)
- **Top Global Matches:** file_cluster_0: 7.235, file_cluster_13: 9.748, file_cluster_2: 11.022
- **Magnitude:** 40.68 | **LOC:** 144 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 71.859; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (83.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.5%), Test Surface (formerly Verification) (2.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_printing` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /// Check whether results are being printed.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 50`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 71.859
  * `Betweenness (structural):` 0.055497 | `Closeness (structural):` 0.136364
  * `Imports (Out-Degree: 6):` crate::exec::CommandSet, crate::filetypes::FileTypes, crate::filter::OwnerFilter, crate::filter::SizeFilter, crate::filter::TimeFilter, crate::fmt::FormatTemplate, lscolors::LsColors, regex::bytes::RegexSet...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/regex_helper.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.489)
- **Top Global Matches:** file_cluster_10: 6.489, file_cluster_13: 7.783, file_cluster_15: 8.874
- **Magnitude:** 35.44 | **LOC:** 106 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 12.009; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (43.7%), Complexity Load (formerly Cognitive Load) (4.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hir_matches_strings_with_leading_dot` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* /// See above.
  * `hir_has_uppercase_char` **(Callbacks & Closures)** (Impact: 8.2)
    * *Intent:* /// Determine if a regex expression contains a literal uppercase character.
  * `pattern_has_uppercase_char` **(Callbacks & Closures)** (Impact: 1.8)
    * *Intent:* /// Determine if a regex pattern contains a literal uppercase character.
  * `pattern_matches_strings_with_leading_dot` **(Callbacks & Closures)** (Impact: 1.8)
    * *Intent:* /// Determine if a regex pattern only matches strings starting with a literal dot (hidden files)
  * `pattern_has_uppercase_char_simple` **(Annotated & Test Methods)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 7`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`, Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.009
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022727
  * `Imports (Out-Degree: 0):` regex_syntax::ParserBuilder, regex_syntax::hir::*, regex_syntax::hir::Hir
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/hyperlink.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.651)
- **Top Global Matches:** file_cluster_0: 6.651, file_cluster_13: 8.903, file_cluster_10: 9.449
- **Magnitude:** 28.96 | **LOC:** 88 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 13.974; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (21.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.7%), Complexity Load (formerly Cognitive Load) (7.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fmt` **(Generic / Templated Code)** (Impact: 7.3)
  * `fmt` **(Generic / Templated Code)** (Impact: 5.5)
  * `encode` **(Compute Cores)** (Impact: 4.4)
  * `new` **(Encapsulated Accessors)** (Impact: 3.0)
  * `host` **(Callbacks & Closures)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.974
  * `Betweenness (structural):` 0.000264 | `Closeness (structural):` 0.056426
  * `Imports (Out-Degree: 1):` crate::filesystem::absolute_path, self::*, std::fmt, std::fmt::Formatter, std::fmt::Write, std::path::Path, std::path::PathBuf, std::sync::OnceLock
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/exit_codes.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.691)
- **Top Global Matches:** file_cluster_0: 6.691, file_cluster_13: 7.287, file_cluster_15: 9.146
- **Magnitude:** 24.52 | **LOC:** 95 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 32.239; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (48.5%), Guard Balance (formerly Safety Score) (47.9%), Complexity Load (formerly Cognitive Load) (5.3%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exit` **(Compute Cores)** (Impact: 4.9)
    * *Intent:* /// Exit the process with the appropriate code.
  * `from` **(State Mutators)** (Impact: 3.2)
  * `merge_exitcodes` **(Generic / Templated Code)** (Impact: 3.1)
  * `is_error` **(State Mutators)** (Impact: 1.6)
  * `general_error_if_at_least_one_error` **(Annotated & Test Methods)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.239
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.114219
  * `Imports (Out-Degree: 0):` nix::sys::signal::SigHandler, nix::sys::signal::Signal, nix::sys::signal::raise, nix::sys::signal::signal, self::*, std::process
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `.github/workflows/CICD.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.146)
- **Top Global Matches:** file_cluster_2: 6.146, file_cluster_17: 7.112, file_cluster_15: 7.126
- **Magnitude:** 22.9 | **LOC:** 310 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 71.4%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 10.936; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Guard Balance (formerly Safety Score) (51.4%), Mutation Surface (formerly State Flux) (30.7%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Extract crate information` **(I/O & Config Routines)** (Impact: 1.4)
  * `run` **(State Mutators)** (Impact: 1.1)
  * `run` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 11`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.936
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` attest@59d89421af93a897026c735860bf21b6eb4f7b26, checkout@v6, upload-artifact@bbbca2ddaa5d8feaa63e36b76fdaad77386f024f, rust-toolchain@master, rust-toolchain@stable, action-gh-release@153bb8e04406b158c6c84fc1615b65b24149a1fe, winget-releaser@4ffc7888bffd451b357355dc214d43bb9f23917e
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/exec/job.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.429)
- **Top Global Matches:** file_cluster_0: 6.429, file_cluster_15: 9.14, file_cluster_10: 9.455
- **Magnitude:** 22.7 | **LOC:** 65 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 18.737; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.9%), Connectivity (formerly Api Exposure) (29.9%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `job` **(Many-Argument Workhorses)** (Impact: 11.7)
    * *Intent:* /// An event loop that listens for inputs from the `rx` receiver. Each received input will /// gener...
  * `batch` **(Generic / Templated Code)** (Impact: 7.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.737
  * `Betweenness (structural):` 0.020877 | `Closeness (structural):` 0.086124
  * `Imports (Out-Degree: 5):` crate::config::Config, crate::error::print_error, crate::exit_codes::ExitCode, crate::exit_codes::merge_exitcodes, crate::walk::WorkerResult, super::CommandSet
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/filter/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.493)
- **Top Global Matches:** file_cluster_13: 4.493, file_cluster_2: 6.142, file_cluster_17: 6.679
- **Magnitude:** 17.16 | **LOC:** 12 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 11.294; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (7.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.294
  * `Betweenness (structural):` 0.000176 | `Closeness (structural):` 0.022727
  * `Imports (Out-Degree: 3):` owner, size, time, self::owner::OwnerFilter, self::size::SizeFilter, self::time::TimeFilter
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `CHANGELOG.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 17.1 | **LOC:** 855 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 28.135; role: Pure Producer (Foundation)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.135
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.030303
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/fmt/input.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.636)
- **Top Global Matches:** file_cluster_13: 6.636, file_cluster_10: 6.995, file_cluster_15: 8.419
- **Magnitude:** 16.7 | **LOC:** 88 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 35.14; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (35.2%), Complexity Load (formerly Cognitive Load) (13.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dirname` **(Callbacks & Closures)** (Impact: 4.8)
    * *Intent:* /// Removes the basename from the path.
  * `remove_extension` **(Defensive Guards)** (Impact: 1.8)
    * *Intent:* /// Removes the extension from the path
  * `basename` **(Defensive Guards)** (Impact: 1.6)
    * *Intent:* /// Removes the parent component of the path
  * `correct` **(State Mutators)** (Impact: 1.6)
  * `dirname_root` **(Annotated & Test Methods)** (Impact: 1.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.14
  * `Betweenness (structural):` 0.008192 | `Closeness (structural):` 0.096257
  * `Imports (Out-Degree: 1):` crate::filesystem::strip_current_dir, self::*, std::ffi::OsStr, std::ffi::OsString, std::path::MAIN_SEPARATOR_STR, std::path::Path, std::path::PathBuf
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `.github/ISSUE_TEMPLATE/bug_report.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.225)
- **Top Global Matches:** file_cluster_2: 3.225, file_cluster_17: 5.492, file_cluster_13: 6.73
- **Magnitude:** 15.84 | **LOC:** 43 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 10.936
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Makefile` (MAKEFILE) | Magnitude: 9.38 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 7), Function Declarations (func_start: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/testenv/mod.rs` (RUST) | Magnitude: 140.82 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Branches & Conditionals (branch: 32), Calls & Signatures With Arguments (args: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/filter/size.rs` (RUST) | Magnitude: 42.56 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 20)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/exec/mod.rs` -> **Severity: 2.604** (Bridge: 0.0358 * Flux: 72.8023%)
- `src/fmt/mod.rs` -> **Severity: 0.608** (Bridge: 0.0061 * Flux: 99.993%)
- `src/walk.rs` -> **Severity: 0.582** (Bridge: 0.0122 * Flux: 47.896%)
- `src/exec/job.rs` -> **Severity: 0.351** (Bridge: 0.0209 * Flux: 16.7982%)
- `src/output.rs` -> **Severity: 0.298** (Bridge: 0.0056 * Flux: 52.9337%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/filter/time.rs` -> **Severity: 9.631** (Embedded: 0.1204 * Error Risk: 80.0%)
- `src/fmt/mod.rs` -> **Severity: 7.973** (Embedded: 0.1259 * Error Risk: 63.3441%)
- `src/exec/mod.rs` -> **Severity: 6.506** (Embedded: 0.1169 * Error Risk: 55.6586%)
- `src/filter/size.rs` -> **Severity: 6.328** (Embedded: 0.1273 * Error Risk: 49.7183%)
- `src/filter/owner.rs` -> **Severity: 6.323** (Embedded: 0.131 * Error Risk: 48.2616%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/dir_entry.rs` -> **Severity: 10921.651** (Blast Radius: 126.019 * Doc Risk: 86.6667%)
- `src/filesystem.rs` -> **Severity: 10531.324** (Blast Radius: 119.355 * Doc Risk: 88.2353%)
- `src/exec/mod.rs` -> **Severity: 2716.698** (Blast Radius: 27.966 * Doc Risk: 97.1429%)
- `src/exit_codes.rs` -> **Severity: 2686.582** (Blast Radius: 32.239 * Doc Risk: 83.3333%)
- `src/filter/size.rs` -> **Severity: 2647.9** (Blast Radius: 26.479 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 14 literal sites + 9 sites through wrappers = 23

- `print_error` (function, debug_prints, primitive): 9 call sites in 4 files -- `src/error.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1604 call pairs -- scoped 30.5%, unique 0.0%, ambiguous 1.9%, external 67.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 1580 | 30.6% | 0.0% | 2.0% | 67.4% |
| shell | 24 | 20.8% | 0.0% | 0.0% | 79.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 25 source files by call graph, 0 headers by include count, 20 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/dir_entry.rs` | 7 | 15 | 22 |
| `src/filesystem.rs` | 7 | 9 | 13 |
| `src/walk.rs` | 5 | 5 | 23 |
| `src/error.rs` | 4 | 7 | 8 |
| `src/exit_codes.rs` | 4 | 5 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| anyhow | 6 | 12 | 0 |
| regex | 5 | 7 | 0 |
| lscolors | 4 | 8 | 0 |
| nix | 3 | 10 | 0 |
| normpath | 3 | 3 | 0 |
| argmax | 2 | 2 | 0 |
| clap | 2 | 11 | 0 |
| jiff | 2 | 6 | 0 |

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
