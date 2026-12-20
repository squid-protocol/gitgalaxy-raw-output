# ARCHITECTURAL_BRIEF: alire
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/alire-project/alire.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1285 analyzed artifact(s), 56494 LOC.
- **Load-bearing artifact:** `testsuite/drivers/alr.py` -- 358 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/alr/alr-commands.adb` -- pulls in 56 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/alire/alire-roots.adb` at magnitude 740.74 (structural weight, not risk).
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
| Total Artifacts | 1802 |
| Analyzed Artifacts (Scanned) | 1285 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 517 |
| Total LOC | 56494 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 71.3% |
| Dominant Lang | ADA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5665 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4241 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1955 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 52 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ADA | 475 | 43135 | 37.0% |
| PYTHON | 372 | 10313 | 28.9% |
| YAML | 365 | 2153 | 28.4% |
| MARKDOWN | 29 | 0 | 2.3% |
| SHELL | 28 | 723 | 2.2% |
| PLAINTEXT | 5 | 0 | 0.4% |
| C | 4 | 49 | 0.3% |
| XML | 3 | 0 | 0.2% |
| JAVASCRIPT | 2 | 87 | 0.2% |
| POWERSHELL | 1 | 18 | 0.1% |
| DOCKERFILE | 1 | 16 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1285 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 40%, Declarative / Non-Code 27%, Parameter Forwarders Files 13%, Compute Cores Files 6%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1251 | 97.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 34 | 2.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 517*

**Composition by Extension & Reason:**
- `.toml`: 349x Excluded (Unsupported Extension: '.toml'), 4x Excluded (ignored directory: build)
- `no_extension`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 17x Unsupported Format (.undeterminable), 5x Unresolved Ambiguity (No Retainable Structure)
- `.gpr`: 37x Excluded (Unsupported Extension: '.gpr'), 3x Excluded (ignored directory: build)
- `.tgz`: 17x Excluded (Explicitly Denied Extension: '.tgz')
- `.yaml`: 12x Excluded (ignored directory: build), 3x Excluded (ignored directory: debug), 1x Excluded (Machine-Generated Source Code Signature: 811 LOC)
- `.py`: 12x Excluded (ignored directory: build), 3x Excluded (ignored directory: debug)
- `.png`: 5x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 3x Excluded (ignored directory: .vscode)
- `.xml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.adb`: 3x Excluded (ignored directory: build)
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.zip`: 2x Excluded (Explicitly Denied Extension: '.zip')
- `.tar`: 2x Excluded (Explicitly Denied Extension: '.tar')
- `.dockerfile`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.5 | 4.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 94.4 | 20.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 13.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 7.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 34.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 759 | 223 | 2 | `src/alire/alire-reserved.adb` |
| cleanup | 332 | 146 | 1 | `testsuite/drivers/helpers.py` |
| guards | 2420 | 466 | 5 | `src/alire/alire-toml_keys.ads` |
| danger | 506 | 159 | 1 | `scripts/alr-completion.bash` |
| concurrency | 44 | 21 | 0 | `src/alire/alire-directories.adb` |
| connectivity | 522 | 344 | 1 | `testsuite/drivers/helpers.py` |
| io | 712 | 206 | 2 | `testsuite/drivers/helpers.py` |
| crypto | 3 | 3 | 0 | `testsuite/drivers/driver/docker_wrapper.py` |
| ipc | 87 | 47 | 0 | `testsuite/run.py` |
| time | 58 | 12 | 0 | `src/alire/alire-test-runner.adb` |
| serialization | 40 | 15 | 0 | `src/alire/alire-github.adb` |
| regex | 88 | 34 | 0 | `scripts/alr-completion.bash` |
| events | 12 | 7 | 0 | `trash/stress/selftest.sh` |
| tests | 148 | 45 | 0 | `testsuite/tests_ada/src/alr_tests-format_duration.adb` |
| docs | 519 | 371 | 1 | `testsuite/drivers/helpers.py` |
| debt | 989 | 481 | 1 | `src/alire/alire-crate_configuration.adb` |
| mutation | 7494 | 623 | 15 | `testsuite/drivers/alr.py` |
| dead_code | 864 | 284 | 3 | `src/alire/alire-solutions.adb` |
| credential | 1 | 1 | 0 | `testsuite/tests/cache/summary/test.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 9 | 6 | 0 | `src/alire/alire-directories.adb` |
| ui | 1 | 1 | 0 | `scripts/alr-completion.bash` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `testsuite/drivers/helpers.py` (Hits: 46)
- `testsuite/drivers/alr.py` (Hits: 22)
- `scripts/installer/make-alire-installer` (Hits: 21)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **alr.py** (`testsuite/drivers/alr.py`) — 358 inbound connections
2. **asserts.py** (`testsuite/drivers/asserts.py`) — 307 inbound connections
3. **helpers.py** (`testsuite/drivers/helpers.py`) — 130 inbound connections
4. **alire.adb** (`src/alire/alire.adb`) — 69 inbound connections
5. **alire-errors.ads** (`src/alire/alire-errors.ads`) — 54 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **alr-commands.adb** (`src/alr/alr-commands.adb`) — 56 outbound dependencies
2. **alire-publish.adb** (`src/alire/alire-publish.adb`) — 35 outbound dependencies
3. **alire-roots.adb** (`src/alire/alire-roots.adb`) — 27 outbound dependencies
4. **alire-releases.ads** (`src/alire/alire-releases.ads`) — 26 outbound dependencies
5. **alire-test-runner.adb** (`src/alire/alire-test-runner.adb`) — 26 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Print` **(Many-Argument Workhorses)** (@ `src/alire/alire-solutions.adb`) -> Impact: **102.4** | LOC: 125
  * *Intent:* ----------- -- Print -- -----------
- `alr_with` **(Many-Argument Workhorses)** (@ `testsuite/drivers/alr.py`) -> Impact: **91.8** | LOC: 66
- `Execute` **(Many-Argument Workhorses)** (@ `src/alr/alr-commands-settings.adb`) -> Impact: **86.2** | LOC: 166
- `Retrieve` **(Many-Argument Workhorses)** (@ `src/alr/alr-commands-get.adb`) -> Impact: **85.5** | LOC: 229
  * *Intent:* -------------- -- Retrieve -- --------------
- `Is_Better` **(Many-Argument Workhorses)** (@ `src/alire/alire-solver.adb`) -> Impact: **82.3** | LOC: 468
  * *Intent:* --------------- -- Is_Better -- --------------- -- This function is a key element of the solver, which should steer it -- to the optimal complete solu...
- `Report` **(Many-Argument Workhorses)** (@ `src/alr/alr-commands-show.adb`) -> Impact: **78.3** | LOC: 91
  * *Intent:* ------------ -- Report -- ------------
- `Load` **(Many-Argument Workhorses)** (@ `src/alire/alire-origins.adb`) -> Impact: **77.2** | LOC: 184
  * *Intent:* ---------- -- Load -- ----------
- `Execute` **(Many-Argument Workhorses)** (@ `src/alr/alr-commands-test.adb`) -> Impact: **76.6** | LOC: 181
- `alr_pin` **(Many-Argument Workhorses)** (@ `testsuite/drivers/alr.py`) -> Impact: **76.2** | LOC: 64
- `Load_Crate_Section` **(Many-Argument Workhorses)** (@ `src/alire/alire-toml_load.adb`) -> Impact: **73.2** | LOC: 135
  * *Intent:* ------------------------ -- Load_Crate_Section -- ------------------------

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/alire` | 296 | 16259.46 | 9.39% | 32.94% |
| `src/alr` | 92 | 3388.64 | 5.9% | 52.48% |
| `testsuite/drivers` | 6 | 1102.16 | 20.02% | 1.97% |
| `testsuite/drivers/driver` | 5 | 329.14 | 47.51% | 4.67% |
| `scripts/python` | 4 | 288.9 | 53.78% | 0.0% |
| `src/templates` | 16 | 257.12 | 0.4% | 0.0% |
| `testsuite/tests_ada/src` | 13 | 144.74 | 2.76% | 0.0% |
| `.github/workflows` | 7 | 127.66 | 3.36% | 0.0% |
| `src/alire/os_windows` | 3 | 122.04 | 6.4% | 47.95% |
| `scripts/installer` | 3 | 119.42 | 30.4% | 33.32% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `trash/stress/selftest.sh` -> **100.0%** Exposure
- `scripts/installer/auto-install.js` -> **99.9673%** Exposure
- `src/alr/alr-testing-text.adb` -> **99.9665%** Exposure
- `src/alire/alire-dependencies.adb` -> **99.9588%** Exposure
- `src/alr/alr-commands-exec.ads` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/alire/alire-utils-yaml.adb` -> **100.0%** Exposure
- `scripts/alr-completion.bash` -> **100.0%** Exposure
- `scripts/python/check_finalize_exceptions.py` -> **100.0%** Exposure
- `scripts/python/separate-origins.py` -> **100.0%** Exposure
- `scripts/python/split-crates.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/alire/alire-solutions.adb` -> **27** Orphaned Functions | **0** Duplicates
- `src/alire/alire-releases.adb` -> **22** Orphaned Functions | **0** Duplicates
- `src/alire/alire-vcss-git.adb` -> **17** Orphaned Functions | **0** Duplicates
- `src/alire/alire-conditional_trees.adb` -> **15** Orphaned Functions | **0** Duplicates
- `src/alire/alire-utils.adb` -> **15** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3272` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/alire/alire-roots.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.133)
- **Top Global Matches:** file_cluster_15: 6.133, file_cluster_4: 6.565, file_cluster_16: 8.263
- **Magnitude:** 740.74 | **LOC:** 2181 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 0.465; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (18.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Update_Dependencies` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* ------------------------- -- Update_Dependencies -- -------------------------
  * `Install_Inner` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* ------------------- -- Install_Inner -- -------------------
  * `Add_Link_Pin` **(Many-Argument Workhorses)** (Impact: 36.5)
    * *Intent:* ------------------ -- Add_Link_Pin -- ------------------
  * `Build_Single_Release` **(Many-Argument Workhorses)** (Impact: 29.3)
    * *Intent:* -------------------------- -- Build_Single_Release -- --------------------------
  * `Install` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* ------------- -- Install -- -------------
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 431`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 78`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 13`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 30`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.465
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.000776
  * `Imports (Out-Degree: 22):` Ada.Directories, Ada.Unchecked_Deallocation, Alire.Conditional, Alire.Dependencies.Containers, Alire.Environment.Loading, Alire.Errors, Alire.Flags, Alire.Install...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/alire/alire-solutions.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.82)
- **Top Global Matches:** file_cluster_4: 5.82, file_cluster_15: 7.43, file_cluster_16: 9.237
- **Magnitude:** 737.42 | **LOC:** 1562 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.632; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (83.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Print` **(Many-Argument Workhorses)** (Impact: 102.4)
    * *Intent:* ----------- -- Print -- -----------
  * `Traverse` **(Many-Argument Workhorses)** (Impact: 50.7)
    * *Intent:* -------------- -- Traverse -- --------------
  * `Print` **(Many-Argument Workhorses)** (Impact: 44.8)
    * *Intent:* ----------- -- Print -- -----------
  * `Print_Versions` **(Compute Cores)** (Impact: 40.3)
    * *Intent:* -------------------- -- Print_Versions -- --------------------
  * `Including` **(Many-Argument Workhorses)** (Impact: 37.5)
    * *Intent:* --------------- -- Including -- ---------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 357`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 71`
* *Risk/State:* State Mutation `state_mutation: 16`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.632
  * `Betweenness (structural):` 0.000664 | `Closeness (structural):` 0.021907
  * `Imports (Out-Degree: 12):` Alire.Crates, Alire.Dependencies.Diffs, Alire.Dependencies.Graphs, Alire.Errors, Alire.Index, Alire.Root, Alire.Settings.Builtins, Alire.Solutions.Diffs...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/alire/alire-solver.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.559)
- **Top Global Matches:** file_cluster_4: 5.559, file_cluster_15: 10.116, file_cluster_6: 10.971
- **Magnitude:** 724.34 | **LOC:** 2325 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.435; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (41.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Is_Better` **(Many-Argument Workhorses)** (Impact: 82.3)
    * *Intent:* --------------- -- Is_Better -- --------------- -- This function is a key element of the solver, whi...
  * `Preferred_Compiler` **(I/O & Config Routines)** (Impact: 52.1)
    * *Intent:* -- These replace unattempted dependencies with skipped ones. Those -- are full pessimistic solutions...
  * `Expand_Value` **(Many-Argument Workhorses)** (Impact: 39.5)
    * *Intent:* ------------------ -- Expand_Value -- ------------------
  * `Compare_Attempted_Dependencies` **(I/O & Config Routines)** (Impact: 35.1)
    * *Intent:* ------------------------------------ -- Compare_Attempted_Dependencies -- --------------------------...
  * `Check_Release` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* ------------------- -- Check_Release -- -------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 297`, Structural Keywords (return/def/void/export) `structural_boundaries: 451`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 62`
* *Risk/State:* State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` Ada.Containers, Ada.Containers.Indefinite_Ordered_Sets, Alire.Containers, Alire.Dependencies.States, Alire.Milestones, Alire.Optional, Alire.Platforms.Current, Alire.Releases.Containers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `testsuite/drivers/alr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.975)
- **Top Global Matches:** file_cluster_4: 5.975, file_cluster_15: 8.682, file_cluster_16: 9.103
- **Magnitude:** 635.58 | **LOC:** 767 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **358** in-repo importer(s); it depends on **13**; blast radius 120.166; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (98.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%)
- **Documentation Coverage:** 36.7647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `alr_with` **(Many-Argument Workhorses)** (Impact: 91.8)
  * `alr_pin` **(Many-Argument Workhorses)** (Impact: 76.2)
  * `run_alr` **(Many-Argument Workhorses)** (Impact: 18.5)
    * *Intent:* """ Run "alr" with the given arguments. :param bool complain_on_error: If true and the subprocess ex...
  * `prepare_indexes` **(Many-Argument Workhorses)** (Impact: 18.3)
    * *Intent:* """ Populate alr's config directory with the provided indexes. :param str config_dir: Configuration ...
  * `init_local_crate` **(Many-Argument Workhorses)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 74 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 94`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 34`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 120.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.277769
  * `Imports (Out-Degree: 0):` e3.fs, e3.os.process, e3.testsuite.driver.classic, json, os, os.path, pexpect, platform...
  * `Imported By (In-Degree: 358):` (Excluded from Brief to save tokens)

### `src/alire/alire-properties-configurations.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.734)
- **Top Global Matches:** file_cluster_4: 6.734, file_cluster_6: 7.459, file_cluster_15: 13.647
- **Magnitude:** 500.44 | **LOC:** 946 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **6**; blast radius 1.941; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Create_One` **(Many-Argument Workhorses)** (Impact: 64.6)
    * *Intent:* ---------------- -- Create_One -- ----------------
  * `Valid` **(Compute Cores)** (Impact: 55.9)
    * *Intent:* ----------- -- Valid -- -----------
  * `Config_Entry_From_TOML` **(Compute Cores)** (Impact: 44.5)
    * *Intent:* ---------------------------- -- Config_Entry_From_TOML -- ----------------------------
  * `To_C_Declaration` **(Compute Cores)** (Impact: 23.8)
    * *Intent:* ---------------------- -- To_C_Declaration -- ----------------------
  * `To_TOML` **(Compute Cores)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 25`
* *Risk/State:* State Mutation `state_mutation: 35`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.941
  * `Betweenness (structural):` 0.000201 | `Closeness (structural):` 0.036163
  * `Imports (Out-Degree: 3):` AAA.Enum_Tools, Ada.Characters.Handling, Ada.Strings.Unbounded, Alire.Utils.Did_You_Mean, Alire.Utils.YAML, TOML
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/alire/alire-releases.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.83)
- **Top Global Matches:** file_cluster_4: 5.83, file_cluster_15: 6.929, file_cluster_16: 8.953
- **Magnitude:** 488.46 | **LOC:** 1440 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 0.983; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (44.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Deploy` **(Many-Argument Workhorses)** (Impact: 53.3)
    * *Intent:* ------------ -- Deploy -- ------------
  * `To_TOML` **(Compute Cores)** (Impact: 35.8)
    * *Intent:* ------------- -- To_TOML -- -------------
  * `Print` **(Compute Cores)** (Impact: 31.1)
    * *Intent:* ----------- -- Print -- -----------
  * `From_TOML` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* --------------- -- From_TOML -- ---------------
  * `Project_Files` **(Many-Argument Workhorses)** (Impact: 15.9)
    * *Intent:* ------------------- -- Project_Files -- -------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 56`
* *Risk/State:* State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 6`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.983
  * `Betweenness (structural):` 0.002731 | `Closeness (structural):` 0.02212
  * `Imports (Out-Degree: 25):` Ada.Directories, Ada.Strings.Fixed, Ada.Text_IO, Alire.Crates, Alire.Defaults, Alire.Directories, Alire.Errors, Alire.Flags...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/alire/alire-publish.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.236)
- **Top Global Matches:** file_cluster_4: 5.236, file_cluster_15: 10.201, file_cluster_6: 10.357
- **Magnitude:** 449.22 | **LOC:** 1510 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **35**; blast radius 0.435; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Debt Markers (formerly Tech Debt) (10.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Check_Release` **(Many-Argument Workhorses)** (Impact: 47.8)
    * *Intent:* ------------------- -- Check_Release -- ------------------- -- Checks the presence of recommended/ma...
  * `Remote_Origin` **(Many-Argument Workhorses)** (Impact: 40.6)
    * *Intent:* ------------------- -- Remote_Origin -- -------------------
  * `Local_Repository` **(Many-Argument Workhorses)** (Impact: 36.5)
    * *Intent:* ---------------------- -- Local_Repository -- ----------------------
  * `Generate_Index_Manifest` **(Compute Cores)** (Impact: 29.1)
    * *Intent:* -- Bind the user manifest with the origin TOML object and create the index -- manifest.
  * `Infer_Remote` **(Many-Argument Workhorses)** (Impact: 27.5)
    * *Intent:* -- Return the name of the remote to use as the published origin. -- -- Raises Checked_Error if the c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 36`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 13`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 30):` AAA.Strings, Ada.Directories, Ada.Text_IO, Alire.Crates, Alire.Environment, Alire.Errors, Alire.GitHub, Alire.Hashes...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/alire/alire-origins.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.562)
- **Top Global Matches:** file_cluster_4: 6.562, file_cluster_15: 6.688, file_cluster_16: 8.74
- **Magnitude:** 438.68 | **LOC:** 980 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.652; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (44.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Load` **(Many-Argument Workhorses)** (Impact: 77.2)
    * *Intent:* ---------- -- Load -- ----------
  * `New_VCS` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* ------------- -- New_VCS -- -------------
  * `Image` **(Compute Cores)** (Impact: 24.1)
    * *Intent:* ----------- -- Image -- ----------- -- Note: for a conditional origin this falls back to -- Bin_Arch...
  * `Archive_Format` **(Compute Cores)** (Impact: 20.7)
    * *Intent:* -------------------- -- Archive_Format -- --------------------
  * `From_TOML` **(Compute Cores)** (Impact: 20.0)
    * *Intent:* --------------- -- From_TOML -- ---------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 48`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.652
  * `Betweenness (structural):` 0.000137 | `Closeness (structural):` 0.003232
  * `Imports (Out-Degree: 10):` AAA.Strings, Ada.Directories, Alire.Features, Alire.Loading, Alire.Origins.Deployers.System, Alire.Platforms.Current, Alire.Root, Alire.URI...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/alire/alire-crate_configuration.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.294)
- **Top Global Matches:** file_cluster_15: 6.294, file_cluster_9: 8.012, file_cluster_16: 8.281
- **Magnitude:** 418.76 | **LOC:** 1064 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 0.509; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Generate_Config_Files` **(Many-Argument Workhorses)** (Impact: 38.6)
    * *Intent:* --------------------------- -- Generate_Config_Files -- ---------------------------
  * `Make_Build_Profile_Map` **(Many-Argument Workhorses)** (Impact: 32.0)
    * *Intent:* -- Return True if Type_Name is reserved for Alire internal use ---------------------------- -- Make_...
  * `Generate_GPR_Config` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* ------------------------- -- Generate_GPR_Config -- -------------------------
  * `Make_Switches_Map` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* ----------------------- -- Make_Switches_Map -- -----------------------
  * `Parse_Profiles` **(Compute Cores)** (Impact: 25.9)
    * *Intent:* -------------------- -- Parse_Profiles -- --------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 16`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.509
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.000776
  * `Imports (Out-Degree: 18):` AAA.Enum_Tools, AAA.Strings, Ada.Directories, Ada.Strings.Unbounded, Ada.Text_IO, Alire.Containers, Alire.Directories, Alire.Origins...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/alire/alire-directories.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.147)
- **Top Global Matches:** file_cluster_15: 5.147, file_cluster_12: 7.621, file_cluster_16: 7.641
- **Magnitude:** 412.9 | **LOC:** 1198 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 2.816; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.7%), Mutation Surface (formerly State Flux) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Go_Down` **(Many-Argument Workhorses)** (Impact: 23.5)
    * *Intent:* ------------- -- Go_Down -- -------------
  * `Merge` **(Compute Cores)** (Impact: 20.5)
    * *Intent:* ----------- -- Merge -- -----------
  * `Rename` **(Compute Cores)** (Impact: 16.0)
    * *Intent:* ------------ -- Rename -- ------------
  * `Copy` **(Compute Cores)** (Impact: 15.7)
    * *Intent:* ---------- -- Copy -- ----------
  * `Finalize` **(Compute Cores)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 18 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 272`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 18`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.816
  * `Betweenness (structural):` 0.003607 | `Closeness (structural):` 0.035539
  * `Imports (Out-Degree: 10):` Ada.Numerics.Discrete_Random, Ada.Real_Time, Ada.Unchecked_Conversion, Ada.Unchecked_Deallocation, Alire.OS_Lib.Subprocess, Alire.Paths, Alire.Platforms.Current, Alire.Platforms.Folders...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/alire/alire-vcss-git.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.943)
- **Top Global Matches:** file_cluster_15: 4.943, file_cluster_16: 7.648, file_cluster_11: 7.756
- **Magnitude:** 337.42 | **LOC:** 921 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.619; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (52.8%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Push` **(Many-Argument Workhorses)** (Impact: 34.8)
    * *Intent:* ---------- -- Push -- ----------
  * `Clone_Branch` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* ------------------ -- Clone_Branch -- ------------------
  * `Dirty_Files` **(Many-Argument Workhorses)** (Impact: 24.4)
    * *Intent:* ----------------- -- Dirty_Files -- -----------------
  * `Branch_Remote` **(Many-Argument Workhorses)** (Impact: 23.3)
  * `Remote_Commit` **(Many-Argument Workhorses)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 221`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 33`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.619
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.000776
  * `Imports (Out-Degree: 10):` Ada.Containers, Ada.Directories, Alire.Directories, Alire.Errors, Alire.OS_Lib.Subprocess, Alire.URI, Alire.Utils.Tools, Alire.Utils.User_Input.Query_Config...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/alire/alire-test-runner.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.769)
- **Top Global Matches:** file_cluster_15: 5.769, file_cluster_11: 7.571, file_cluster_4: 7.872
- **Magnitude:** 319.26 | **LOC:** 1024 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 0.804; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (44.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Load_Test_Case_Pragmas` **(Many-Argument Workhorses)** (Impact: 43.0)
    * *Intent:* -- Prefer the pragma-supplied name when present; otherwise derive it -- from the on-disk path. -----...
  * `Run_All_Tests` **(Many-Argument Workhorses)** (Impact: 35.5)
    * *Intent:* ------------------- -- Run_All_Tests -- -------------------
  * `Run` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* --------- -- Run -- ---------
  * `Show_List` **(Compute Cores)** (Impact: 18.3)
    * *Intent:* --------------- -- Show_List -- ---------------
  * `Fail` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* ---------- -- Fail -- ----------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 37`
* *Risk/State:* State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 35`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.804
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.000776
  * `Imports (Out-Degree: 13):` AAA.Enum_Tools, Ada.Calendar, Ada.Containers.Indefinite_Ordered_Maps, Ada.Containers.Indefinite_Vectors, Ada.Exceptions, Ada.Strings.Fixed, Ada.Strings.Unbounded, Ada.Text_IO...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `testsuite/drivers/helpers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.666)
- **Top Global Matches:** file_cluster_15: 7.666, file_cluster_0: 8.25, file_cluster_11: 8.576
- **Magnitude:** 310.42 | **LOC:** 616 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **130** in-repo importer(s); it depends on **14**; blast radius 40.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%)
- **Documentation Coverage:** 43.5294% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `distribution` **(Compute Cores)** (Impact: 16.8)
  * `contents` **(Defensive Guards)** (Impact: 10.9)
    * *Intent:* # Return the entries (sorted) under a given folder, both folders and files # Optionally, return only...
  * `check_line_in` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* # Check line appears in file """ Assert that the `filename` text file contains at least one line tha...
  * `testing_find_test` **(Generic / Templated Code)** (Impact: 7.5)
    * *Intent:* """ Return the test entry named `name` from a list of JSON test entries, or raise AssertionError lis...
  * `zip_dir` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """ Zip contents of path into filename. Relative paths are preserved. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 59`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 42`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 31`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 40.154
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.161229
  * `Imports (Out-Degree: 1):` drivers.alr, fcntl, hashlib, json, os, pathlib, platform, re...
  * `Imported By (In-Degree: 130):` (Excluded from Brief to save tokens)

### `src/alire/alire-toolchains.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.198)
- **Top Global Matches:** file_cluster_4: 5.198, file_cluster_15: 9.185, file_cluster_11: 10.555
- **Magnitude:** 300.82 | **LOC:** 873 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 0.617; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (19.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Assistant` **(Many-Argument Workhorses)** (Impact: 52.5)
    * *Intent:* --------------- -- Assistant -- ---------------
  * `Available` **(Compute Cores)** (Impact: 32.2)
    * *Intent:* --------------- -- Available -- ---------------
  * `Fill_Version_Choices` **(Compute Cores)** (Impact: 24.6)
    * *Intent:* -------------------------- -- Fill_Version_Choices -- --------------------------
  * `Deploy` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* ------------ -- Deploy -- ------------
  * `Pick_Up_Tool` **(Compute Cores)** (Impact: 16.3)
    * *Intent:* ------------------ -- Pick_Up_Tool -- ------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 27`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 5`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.617
  * `Betweenness (structural):` 0.000342 | `Closeness (structural):` 0.009092
  * `Imports (Out-Degree: 14):` AAA.Text_IO, Ada.Containers.Indefinite_Vectors, Ada.Directories, Alire.Cache, Alire.Directories, Alire.Index, Alire.Manifest, Alire.Origins.Deployers.System...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/alire/alire-conditional_trees.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.469)
- **Top Global Matches:** file_cluster_15: 5.469, file_cluster_16: 7.902, file_cluster_11: 8.05
- **Magnitude:** 296.38 | **LOC:** 689 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 0.769; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (73.8%), Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Print` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `Tree_TOML_Add` **(Many-Argument Workhorses)** (Impact: 31.4)
    * *Intent:* ------------------- -- Tree_TOML_Add -- -------------------
  * `Flatten` **(Compute Cores)** (Impact: 17.1)
    * *Intent:* ------------- -- Flatten -- ------------- -- Remove redundant and/or subtrees by merging upwards.
  * `Enumerate` **(Compute Cores)** (Impact: 14.0)
    * *Intent:* --------------- -- Enumerate -- ---------------
  * `Visit` **(Compute Cores)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.769
  * `Betweenness (structural):` 0.000177 | `Closeness (structural):` 0.032927
  * `Imports (Out-Degree: 4):` Ada.Containers.Indefinite_Ordered_Maps, Alire.TOML_Adapters
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/alire/alire-user_pins.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.496)
- **Top Global Matches:** file_cluster_4: 6.496, file_cluster_6: 9.329, file_cluster_9: 11.899
- **Magnitude:** 288.52 | **LOC:** 742 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 1.033; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (29.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Deploy` **(Many-Argument Workhorses)** (Impact: 48.9)
    * *Intent:* ------------ -- Deploy -- ------------
  * `Update` **(Compute Cores)** (Impact: 28.1)
    * *Intent:* ------------ -- Update -- ------------
  * `Image` **(Compute Cores)** (Impact: 21.5)
    * *Intent:* ----------- -- Image -- -----------
  * `To_Manifest_Line` **(Compute Cores)** (Impact: 18.4)
    * *Intent:* ---------------------- -- To_Manifest_Line -- ----------------------
  * `From_Table` **(I/O & Config Routines)** (Impact: 17.3)
    * *Intent:* ---------------- -- From_Table -- ----------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.033
  * `Betweenness (structural):` 0.000426 | `Closeness (structural):` 0.025188
  * `Imports (Out-Degree: 8):` AAA.Strings, Ada.Directories, Alire.Directories, Alire.Errors, Alire.Origins, Alire.Roots.Optional, Alire.Utils.TTY, Alire.Utils.User_Input...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/alire/alire-solutions-diffs.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.788)
- **Top Global Matches:** file_cluster_6: 6.788, file_cluster_4: 8.015, file_cluster_15: 15.174
- **Magnitude:** 265.02 | **LOC:** 571 | **CtrlFlow:** 38.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.435; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (26.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Print` **(Many-Argument Workhorses)** (Impact: 66.4)
    * *Intent:* ----------- -- Print -- -----------
  * `Icon` **(Compute Cores)** (Impact: 36.7)
    * *Intent:* ---------- -- Icon -- ----------
  * `Pinned_Or_Unpinned` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* ------------------------ -- Pinned_Or_Unpinned -- ------------------------
  * `Fulfil_Change` **(I/O & Config Routines)** (Impact: 13.9)
    * *Intent:* ------------------- -- Fulfil_Change -- -------------------
  * `Releases_Without_Sources` **(I/O & Config Routines)** (Impact: 12.5)
    * *Intent:* ------------------------------ -- Releases_Without_Sources -- ------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` AAA.Strings, Alire.Origins, Alire.Toolchains, Alire.User_Pins, Alire.Utils.TTY, Alire.Utils.Tables
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/alire/alire-properties-build_switches.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.918)
- **Top Global Matches:** file_cluster_4: 5.918, file_cluster_15: 10.417, file_cluster_6: 10.8
- **Magnitude:** 247.98 | **LOC:** 397 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.117; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.8%), Complexity Load (formerly Cognitive Load) (60.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `From_TOML` **(Many-Argument Workhorses)** (Impact: 60.3)
    * *Intent:* --------------- -- From_TOML -- ---------------
  * `From_TOML` **(Compute Cores)** (Impact: 21.0)
    * *Intent:* --------------- -- From_TOML -- ---------------
  * `Apply` **(Compute Cores)** (Impact: 18.5)
    * *Intent:* ----------- -- Apply -- -----------
  * `Switch_Suggestion` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* ----------------------- -- Switch_Suggestion -- -----------------------
  * `From_TOML` **(Defensive Guards)** (Impact: 10.0)
    * *Intent:* --------------- -- From_TOML -- ---------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.117
  * `Betweenness (structural):` 4e-05 | `Closeness (structural):` 0.02819
  * `Imports (Out-Degree: 2):` Alire.TOML_Keys, Alire.Utils.Did_You_Mean, TOML
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/alr/alr-commands-show.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.727)
- **Top Global Matches:** file_cluster_8: 5.727, file_cluster_6: 16.857, file_cluster_3: 19.731
- **Magnitude:** 241.4 | **LOC:** 484 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.435; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (17.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Report` **(Many-Argument Workhorses)** (Impact: 78.3)
    * *Intent:* ------------ -- Report -- ------------
  * `Report_Externals` **(Compute Cores)** (Impact: 46.2)
    * *Intent:* ---------------------- -- Report_Externals -- ----------------------
  * `Validate` **(Compute Cores)** (Impact: 42.3)
    * *Intent:* -------------- -- Validate -- --------------
  * `Execute` **(Compute Cores)** (Impact: 27.5)
  * `Find_Target_Release` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* ------------------------- -- Find_Target_Release -- ------------------------- -- May raise Alire.Que...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` Ada.Containers, Alire.Conditional, Alire.Dependencies, Alire.Formatting, Alire.Index.Search, Alire.Milestones, Alire.Platforms.Current, Alire.Releases.Containers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/alire/alire-index_on_disk-loading.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.663)
- **Top Global Matches:** file_cluster_15: 5.663, file_cluster_11: 7.714, file_cluster_9: 7.869
- **Magnitude:** 239.02 | **LOC:** 652 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.435; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (64.9%), Guard Balance (formerly Safety Score) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Load` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* ---------- -- Load -- ----------
  * `Add` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* -- Write to disk the providers info already in memory (generated after a -- full load). --------- --...
  * `Load_All` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* -------------- -- Load_All -- --------------
  * `Adjust_Priorities` **(Compute Cores)** (Impact: 19.6)
    * *Intent:* ----------------------- -- Adjust_Priorities -- -----------------------
  * `Find_All` **(Many-Argument Workhorses)** (Impact: 14.2)
    * *Intent:* -------------- -- Find_All -- --------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` Ada.Directories, Ada.Text_IO, Alire.Containers, Alire.Index, Alire.Index_On_Disk.Updates, Alire.Platforms.Current, Alire.Provides, Alire.Settings.Builtins...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/alire/alire-os_lib-subprocess.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.009)
- **Top Global Matches:** file_cluster_4: 6.009, file_cluster_15: 7.707, file_cluster_11: 9.17
- **Magnitude:** 230.42 | **LOC:** 541 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.681; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Split_Arguments` **(Compute Cores)** (Impact: 48.3)
    * *Intent:* --------------------- -- Split_Arguments -- ---------------------
  * `Spawn` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* ----------- -- Spawn -- -----------
  * `Checked_Spawn` **(Many-Argument Workhorses)** (Impact: 21.1)
    * *Intent:* ------------------- -- Checked_Spawn -- -------------------
  * `Spawn_And_Capture` **(Many-Argument Workhorses)** (Impact: 21.1)
    * *Intent:* ----------------------- -- Spawn_And_Capture -- -----------------------
  * `Checked_Spawn_And_Capture` **(Many-Argument Workhorses)** (Impact: 8.7)
    * *Intent:* ------------------------------- -- Checked_Spawn_And_Capture -- -------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.681
  * `Betweenness (structural):` 9.5e-05 | `Closeness (structural):` 0.001552
  * `Imports (Out-Degree: 5):` Ada.Strings.Maps, Ada.Text_IO, Alire.Directories, Alire.Platforms.Current, AnsiAda, CLIC.TTY, GNAT.IO, GNAT.OS_Lib
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/alr/alr-commands.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.556)
- **Top Global Matches:** file_cluster_4: 6.556, file_cluster_15: 9.834, file_cluster_11: 10.728
- **Magnitude:** 220.46 | **LOC:** 917 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **56**; blast radius 1.9; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (77.9%), Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Requires_Workspace` **(Many-Argument Workhorses)** (Impact: 42.8)
    * *Intent:* ------------------------ -- Requires_Workspace -- ------------------------
  * `Execute` **(I/O & Config Routines)** (Impact: 41.8)
    * *Intent:* ------------- -- Execute -- -------------
  * `To_Boolean` **(Compute Cores)** (Impact: 21.1)
    * *Intent:* ---------------- -- To_Boolean -- ----------------
  * `Set_Color_Config` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* ---------------------- -- Set_Color_Config -- ----------------------
  * `Set_Global_Switches` **(I/O & Config Routines)** (Impact: 8.7)
    * *Intent:* ------------------------- -- Set_Global_Switches -- -------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 9`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 4`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.9
  * `Betweenness (structural):` 0.001247 | `Closeness (structural):` 0.018619
  * `Imports (Out-Degree: 49):` Ada.Characters.Handling, Ada.Command_Line, Ada.Directories, Ada.Environment_Variables, Alire.Errors, Alire.Features, Alire.Formatting, Alire.Index_On_Disk.Loading...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `src/alire/alire-toml_adapters.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.63)
- **Top Global Matches:** file_cluster_15: 5.63, file_cluster_4: 7.716, file_cluster_16: 8.147
- **Magnitude:** 203.92 | **LOC:** 503 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **1**; blast radius 3.402; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (72.5%), Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Print` **(Defensive Guards)** (Impact: 32.9)
  * `Report_Extra_Keys` **(Compute Cores)** (Impact: 14.1)
    * *Intent:* ----------------------- -- Report_Extra_Keys -- -----------------------
  * `Pop_Expr` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* -------------- -- Pop_Expr -- --------------
  * `Pop` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* --------- -- Pop -- ---------
  * `Image` **(Defensive Guards)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.402
  * `Betweenness (structural):` 0.000353 | `Closeness (structural):` 0.053587
  * `Imports (Out-Degree: 3):` Alire.Utils
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/alr/alr-commands-toolchain.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.541)
- **Top Global Matches:** file_cluster_8: 5.541, file_cluster_6: 14.017, file_cluster_4: 22.733
- **Magnitude:** 201.92 | **LOC:** 451 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.435; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (24.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Execute` **(Many-Argument Workhorses)** (Impact: 58.7)
  * `Install` **(Many-Argument Workhorses)** (Impact: 50.4)
    * *Intent:* ------------- -- Install -- -------------
  * `Identify_Origins` **(I/O & Config Routines)** (Impact: 20.1)
    * *Intent:* ---------------------- -- Identify_Origins -- ----------------------
  * `List` **(Compute Cores)** (Impact: 18.0)
    * *Intent:* ---------- -- List -- ----------
  * `Equivalent_Crate` **(Compute Cores)** (Impact: 17.9)
    * *Intent:* ---------------------- -- Equivalent_Crate -- ----------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` Alire.Containers, Alire.Dependencies, Alire.Errors, Alire.Milestones, Alire.Origins.Deployers, Alire.Releases.Containers, Alire.Settings.Edit, Alire.Solver...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/alire/alire-settings-edit.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.059)
- **Top Global Matches:** file_cluster_4: 6.059, file_cluster_15: 8.155, file_cluster_16: 9.7
- **Magnitude:** 198.56 | **LOC:** 431 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.435; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.6%), Debt Markers (formerly Tech Debt) (55.5%), Guard Balance (formerly Safety Score) (54.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Valid_Builtin` **(Many-Argument Workhorses)** (Impact: 58.0)
    * *Intent:* ------------------- -- Valid_Builtin -- -------------------
  * `Location` **(Compute Cores)** (Impact: 13.9)
    * *Intent:* -------------- -- Location -- --------------
  * `Set_Globally` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* ------------------ -- Set_Globally -- ------------------
  * `Set_Locally` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* ----------------- -- Set_Locally -- -----------------
  * `Set` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* --------- -- Set -- ---------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` Ada.Directories, Ada.Text_IO, Alire.Environment, Alire.Features, Alire.Paths, Alire.Platforms.Current, Alire.Platforms.Folders, Alire.Settings.Builtins...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `scripts/installer/auto-install.js` (JAVASCRIPT) | Magnitude: 18.34 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/alire/alire-origins-deployers-system.ads` (ADA) | Magnitude: 6.7 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `testsuite/tests/with/equivalent/test.py` (PYTHON) | Magnitude: 23.12 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `src/alire/alire-spawn.adb` (ADA) | Magnitude: 61.44 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Branches & Conditionals (branch: 22), Function Declarations (func_start: 5)
- `src/alire/alire-environment.ads` (ADA) | Magnitude: 3.0 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 10), Private Scope (private/static/_name) (encapsulation: 7)
- `src/alire/alire-utils-tools.adb` (ADA) | Magnitude: 73.84 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Branches & Conditionals (branch: 32), Variable Declarations (core_var_decl: 15)
- `src/alr/alr-commands-exec.adb` (ADA) | Magnitude: 46.74 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 12), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/alire/alire-dependencies-diffs.ads` (ADA) | Magnitude: 16.32 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 11), Calls & Signatures With Arguments (args: 6), Class / Struct Declarations (class_start: 2)
- `src/alr/alr-last_chance_handler.adb` (ADA) | Magnitude: 16.38 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 2)
- `src/alr/alr-actions.ads` (ADA) | Magnitude: 14.64 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 2), Imports & Includes (import: 2)
- `src/alire/alire-toml_index.ads` (ADA) | Magnitude: 16.46 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 6), Imports & Includes (import: 3)
- `trash/stress/alire-index-template01.ads` (ADA) | Magnitude: 16.22 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Immutability (const/readonly/final) (immutability_locks: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `testsuite/tests/pin/equivalent/test.py` (PYTHON) | Magnitude: 24.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14), Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `testsuite/tests_ada/src/alr_tests-running_as_root.adb` (ADA) | Magnitude: 16.68 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 4), Imports & Includes (import: 4)
- `src/alire/alire-solver-predefined_options.ads` (ADA) | Magnitude: 16.24 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Immutability (const/readonly/final) (immutability_locks: 3), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `testsuite/tests/printenv/always-quiet/test.py` (PYTHON) | Magnitude: 9.36 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 4), State Mutation (state_mutation: 3), Variable Declarations (core_var_decl: 3)
- `src/alire/os_windows/alire-settings-builtins-windows.ads` (ADA) | Magnitude: 16.8 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Variable Declarations (core_var_decl: 11), PascalCase Names (design_pascal_case: 11), Immutability (const/readonly/final) (immutability_locks: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/alire/alire-origins.adb` (ADA) | Magnitude: 438.68 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 616), Structural Keywords (return/def/void/export) (structural_boundaries: 214), Branches & Conditionals (branch: 149), Variable Declarations (core_var_decl: 87)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `testsuite/tests/publish/private-indexes/test.py` (PYTHON) | Magnitude: 61.34 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 332), Variable Declarations (core_var_decl: 157), snake_case Names (design_snake_case: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 17)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/alire/alire-roots.adb` -> **Seb M'Caw** (100.0% isolated ownership) | Magnitude: 740.74
- `src/alire/alire-solutions.adb` -> **Seb M'Caw** (100.0% isolated ownership) | Magnitude: 737.42
- `src/alire/alire-solver.adb` -> **Seb M'Caw** (100.0% isolated ownership) | Magnitude: 724.34
- `testsuite/drivers/alr.py` -> **Seb M'Caw** (100.0% isolated ownership) | Magnitude: 635.58
- `src/alire/alire-properties-configurations.adb` -> **Seb M'Caw** (100.0% isolated ownership) | Magnitude: 500.44

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/alire/alire-directories.adb` -> **Severity: 0.184** (Bridge: 0.0036 * Flux: 50.927%)
- `src/alire/alire-releases.adb` -> **Severity: 0.052** (Bridge: 0.0027 * Flux: 19.0826%)
- `src/alire/alire.adb` -> **Severity: 0.051** (Bridge: 0.0008 * Flux: 61.8626%)
- `src/alr/alr-commands.adb` -> **Severity: 0.035** (Bridge: 0.0012 * Flux: 28.0156%)
- `src/alire/alire-dependencies-states.adb` -> **Severity: 0.031** (Bridge: 0.0004 * Flux: 68.3679%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `testsuite/drivers/alr.py` -> **Severity: 20.928** (Embedded: 0.2778 * Error Risk: 75.3415%)
- `testsuite/drivers/asserts.py` -> **Severity: 12.239** (Embedded: 0.2382 * Error Risk: 51.3885%)
- `testsuite/drivers/helpers.py` -> **Severity: 11.383** (Embedded: 0.1612 * Error Risk: 70.6008%)
- `src/alire/alire.adb` -> **Severity: 3.713** (Embedded: 0.0695 * Error Risk: 53.399%)
- `src/alire/alire-toml_adapters.adb` -> **Severity: 2.753** (Embedded: 0.0536 * Error Risk: 51.3658%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `testsuite/drivers/alr.py` -> **Severity: 4417.867** (Blast Radius: 120.166 * Doc Risk: 36.7647%)
- `src/alire/alire-errors.ads` -> **Severity: 1937.7** (Blast Radius: 19.377 * Doc Risk: 100.0%)
- `testsuite/drivers/asserts.py` -> **Severity: 1788.072** (Blast Radius: 50.066 * Doc Risk: 35.7143%)
- `testsuite/drivers/helpers.py` -> **Severity: 1747.88** (Blast Radius: 40.154 * Doc Risk: 43.5294%)
- `src/alire/alire-toml_adapters.ads` -> **Severity: 1444.2** (Blast Radius: 14.442 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 846 literal sites + 23 sites through wrappers = 869
- **`panics_and_aborts`:** 281 literal sites + 152 sites through wrappers = 433

- `Reportaise_Wrong_Arguments` (function, panics_and_aborts, primitive): 88 call sites in 23 files -- `src/alr/alr-commands.adb`
- `Reportaise_Command_Failed` (function, panics_and_aborts, primitive): 60 call sites in 15 files -- `src/alr/alr-commands.adb`
- `Err_Log` (function, debug_prints, primitive): 10 call sites in 1 files -- `src/alire/alire.adb`
- `Early_Error` (function, debug_prints, primitive): 9 call sites in 1 files -- `src/alire/alire_early_elaboration.adb`
- `Settings_Switch_Error` (function, debug_prints, primitive): 4 call sites in 1 files -- `src/alire/alire_early_elaboration.adb`
- `invalid_desc` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `testsuite/drivers/alr.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 9914 call pairs -- scoped 24.1%, unique 5.3%, ambiguous 3.1%, external 67.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| ada | 6345 | 13.4% | 8.3% | 4.2% | 74.1% |
| python | 3356 | 45.2% | 0.0% | 1.3% | 53.5% |
| shell | 181 | 9.9% | 0.0% | 0.0% | 90.1% |
| javascript | 30 | 3.3% | 0.0% | 0.0% | 96.7% |
| c | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 447 source files by call graph, 2 headers by include count, 836 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `testsuite/drivers/asserts.py` | 288 (+2 possible) | 44 | 40 |
| `testsuite/drivers/alr.py` | 197 (+159 possible) | 25 | 23 |
| `testsuite/drivers/helpers.py` | 116 | 34 | 16 |
| `src/alire/alire.adb` | 69 | 196 | 212 |
| `src/alr/alr-commands.adb` | 24 | 52 | 12 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| e3 | 9 | 14 | 0 |
| rtoml | 4 | 4 | 0 |
| yaml | 3 | 3 | 0 |
| toml | 2 | 2 | 0 |
| docker | 1 | 1 | 0 |
| jsonschema | 1 | 1 | 0 |
| pexpect | 1 | 1 | 0 |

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
