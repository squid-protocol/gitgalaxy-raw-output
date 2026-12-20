# ARCHITECTURAL_BRIEF: redox
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/redox-os/redox.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 110 analyzed artifact(s), 12336 LOC.
- **Load-bearing artifact:** `src/lib.rs` -- 9 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/bin/repo.rs` -- pulls in 87 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/bin/repo.rs` at magnitude 1104.04 (structural weight, not risk).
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
| Total Artifacts | 3191 |
| Analyzed Artifacts (Scanned) | 110 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3081 |
| Total LOC | 12336 |
| Volatility Index | 0.027 |
| % Scanned of codebase = | 3.4% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2803 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1593 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.969 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| SHELL | 33 | 2511 | 30.0% |
| PLAINTEXT | 22 | 0 | 20.0% |
| RUST | 20 | 6541 | 18.2% |
| MAKEFILE | 11 | 1446 | 10.0% |
| MARKDOWN | 7 | 0 | 6.4% |
| C | 5 | 1207 | 4.5% |
| PYTHON | 3 | 147 | 2.7% |
| YAML | 1 | 39 | 0.9% |
| NIX | 1 | 179 | 0.9% |
| CPP | 1 | 5 | 0.9% |
| GO | 1 | 5 | 0.9% |
| JAVA | 1 | 5 | 0.9% |
| JAVASCRIPT | 1 | 1 | 0.9% |
| LUA | 1 | 1 | 0.9% |
| ZIG | 1 | 4 | 0.9% |
| CSS | 1 | 245 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 110 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 39%, Declarative / Non-Code 22%, Large Core Modules 14%, Large Core Modules (3) 10%, Compute Cores Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 81 | 73.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 29 | 26.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3081*

**Composition by Extension & Reason:**
- `.toml`: 2611x Excluded (Unsupported Extension: '.toml'), 303x Unsupported Format (.toml), 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.patch`: 109x Excluded (Unsupported Extension: '.patch'), 8x Unsupported Format (.patch), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 9x Unsupported Format (.undeterminable), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sha`: 4x Excluded (Unsupported Extension: '.sha')
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.ttf`: 1x Excluded (Explicitly Denied Extension: '.ttf')
- `.wav`: 1x Excluded (Explicitly Denied Extension: '.wav')
- `.ion`: 1x Excluded (Unsupported Extension: '.ion')
- `.bashrc`: 1x Excluded (Unsupported Extension: '.bashrc')
- `.site`: 1x Excluded (Unsupported Extension: '.site')
- `.ipxe`: 1x Excluded (Unsupported Extension: '.ipxe')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 22.2 | 12.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.5 | 44.8 | 54.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.8 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 73.3 | 15.0 | 0.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 51.1 | 1.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 50.7 | 50.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 0.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.1 | 0.4 | 0.1 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 19.2 | 6.2 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.1 | 85.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 37 | 12 | 1 | `src/cook/fetch_repo.rs` |
| cleanup | 82 | 15 | 1 | `mk/prefix.mk` |
| guards | 316 | 37 | 7 | `src/bin/repo.rs` |
| danger | 480 | 52 | 10 | `native_bootstrap.sh` |
| concurrency | 35 | 9 | 0 | `src/bin/repo.rs` |
| connectivity | 370 | 43 | 9 | `src/recipe.rs` |
| io | 286 | 39 | 6 | `mk/prefix.mk` |
| crypto | 0 | 0 | 0 | - |
| ipc | 53 | 16 | 2 | `mk/config.mk` |
| time | 14 | 4 | 0 | `src/bin/repo.rs` |
| serialization | 26 | 9 | 0 | `mk/prefix.mk` |
| regex | 29 | 11 | 0 | `native_bootstrap.sh` |
| events | 13 | 6 | 0 | `mk/config.mk` |
| tests | 31 | 7 | 0 | `src/config.rs` |
| docs | 138 | 18 | 1 | `src/recipe.rs` |
| debt | 620 | 55 | 9 | `native_bootstrap.sh` |
| mutation | 2352 | 66 | 72 | `src/bin/repo.rs` |
| dead_code | 46 | 23 | 1 | `Makefile` |
| credential | 6 | 2 | 0 | `mk/prefix.mk` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 157 | 8 | 0 | `recipes/demos/gears/gears.c` |
| ui | 11 | 2 | 0 | `src/web/style.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `mk/prefix.mk` (Hits: 101)
- `mk/qemu.mk` (Hits: 24)
- `mk/ci.mk` (Hits: 15)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`src/lib.rs`) — 9 inbound connections
2. **recipe.rs** (`src/recipe.rs`) — 9 inbound connections
3. **config.rs** (`src/config.rs`) — 7 inbound connections
4. **fs.rs** (`src/cook/fs.rs`) — 6 inbound connections
5. **package.rs** (`src/cook/package.rs`) — 6 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **repo.rs** (`src/bin/repo.rs`) — 87 outbound dependencies
2. **fetch.rs** (`src/cook/fetch.rs`) — 29 outbound dependencies
3. **cook_build.rs** (`src/cook/cook_build.rs`) — 26 outbound dependencies
4. **repo_builder.rs** (`src/bin/repo_builder.rs`) — 24 outbound dependencies
5. **fs.rs** (`src/cook/fs.rs`) — 21 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `build` **(Many-Argument Workhorses)** (@ `src/cook/cook_build.rs`) -> Impact: **225.3** | LOC: 326
- `run_tui_cook` **(Many-Argument Workhorses)** (@ `src/bin/repo.rs`) -> Impact: **218.5** | LOC: 491
- `fetch` **(Many-Argument Workhorses)** (@ `src/cook/fetch.rs`) -> Impact: **184.5** | LOC: 290
- `parse_args` **(Compute Cores)** (@ `src/bin/repo.rs`) -> Impact: **166.5** | LOC: 275
- `auto_deps_from_dynamic_linking` **(Many-Argument Workhorses)** (@ `src/cook/cook_build.rs`) -> Impact: **108.5** | LOC: 130
- `publish_packages` **(Compute Cores)** (@ `src/bin/repo_builder.rs`) -> Impact: **95.0** | LOC: 231
  * *Intent:* // TODO: Make this callable from repo bin
- `walk_tree_entry` **(Many-Argument Workhorses)** (@ `src/cook/tree.rs`) -> Impact: **70.7** | LOC: 86
- `main` **(Many-Argument Workhorses)** (@ `recipes/demos/sdl2-gears/gears.c`) -> Impact: **68.9** | LOC: 200
- `fetch_remote` **(Many-Argument Workhorses)** (@ `src/cook/fetch.rs`) -> Impact: **66.1** | LOC: 97
- `package` **(Many-Argument Workhorses)** (@ `src/cook/package.rs`) -> Impact: **65.6** | LOC: 105

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/cook` | 9 | 1964.54 | 19.03% | 8.82% |
| `src/bin` | 3 | 1244.56 | 35.56% | 26.96% |
| `__monolith__` | 10 | 843.28 | 12.28% | 11.75% |
| `src` | 6 | 669.44 | 13.01% | 27.23% |
| `mk` | 10 | 588.96 | 23.77% | 3.98% |
| `recipes/demos/osdemo` | 1 | 388.34 | 62.15% | 9.35% |
| `bin` | 7 | 291.22 | 25.93% | 0.0% |
| `recipes/demos/sdl2-gears` | 1 | 251.86 | 70.61% | 9.47% |
| `recipes/demos/gears` | 1 | 149.72 | 78.42% | 0.0% |
| `recipes/wip/dev/lang/perl5` | 1 | 122.54 | 15.58% | 21.17% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `recipes/wip/vice/recipe.sh` -> **100.0%** Exposure
- `Makefile` -> **99.956%** Exposure
- `recipes/wip/demos/rust-cairo/recipe.sh` -> **85.8453%** Exposure
- `src/lib.rs` -> **79.1704%** Exposure
- `src/web.rs` -> **60.1716%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `mk/qemu.mk` -> **100.0%** Exposure
- `bin/aarch64-unknown-redox-llvm-config` -> **100.0%** Exposure
- `bin/x86_64-unknown-redox-llvm-config` -> **100.0%** Exposure
- `scripts/changelog.sh` -> **100.0%** Exposure
- `scripts/executables.sh` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Makefile` -> **9** Orphaned Functions | **0** Duplicates
- `recipes/wip/vice/recipe.sh` -> **4** Orphaned Functions | **0** Duplicates
- `src/lib.rs` -> **3** Orphaned Functions | **0** Duplicates
- `recipes/wip/demos/rust-cairo/recipe.sh` -> **2** Orphaned Functions | **0** Duplicates
- `src/bin/repo.rs` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `11` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `376` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/bin/repo.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.088)
- **Top Global Matches:** file_cluster_4: 7.088, file_cluster_6: 10.073, file_cluster_0: 13.075
- **Magnitude:** 1104.04 | **LOC:** 1951 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 93.8%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **87**; blast radius 6.61; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%)
- **Documentation Coverage:** 97.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_tui_cook` **(Many-Argument Workhorses)** (Impact: 218.5)
  * `parse_args` **(Compute Cores)** (Impact: 166.5)
  * `repo_inner` **(Many-Argument Workhorses)** (Impact: 39.9)
  * `handle_cook` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `main_inner` **(I/O & Config Routines)** (Impact: 29.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 84 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 337`, Structural Keywords (return/def/void/export) `structural_boundaries: 391`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 110`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` ansi_to_tui::IntoText, anyhow::Context, anyhow::anyhow, anyhow::bail, cookbook::config::CookConfig, cookbook::config::get_config, cookbook::config::init_config, cookbook::cook::cook_build::build...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cook/cook_build.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.592)
- **Top Global Matches:** file_cluster_8: 7.592, file_cluster_6: 17.597, file_cluster_3: 20.291
- **Magnitude:** 611.58 | **LOC:** 760 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **26**; blast radius 11.476; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (86.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.6%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 225.3)
  * `auto_deps_from_dynamic_linking` **(Many-Argument Workhorses)** (Impact: 108.5)
  * `build_remote` **(Many-Argument Workhorses)** (Impact: 50.0)
  * `build_deps_dir` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `build_auto_deps` **(Many-Argument Workhorses)** (Impact: 30.1)
    * *Intent:* /// Calculate automatic dependencies
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 169`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 33`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 12`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.476
  * `Betweenness (structural):` 0.000228 | `Closeness (structural):` 0.053464
  * `Imports (Out-Degree: 8):` crate::config::CookConfig, crate::cook::fetch, crate::cook::fs::*, crate::cook::package::package_source_paths, crate::cook::package::package_target, crate::cook::pty::PtyOut, crate::cook::script::*, crate::is_redox...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/cook/fetch.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.118)
- **Top Global Matches:** file_cluster_6: 6.118, file_cluster_4: 11.42, file_cluster_8: 14.27
- **Magnitude:** 448.76 | **LOC:** 748 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **29**; blast radius 12.276; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.7%), Guard Balance (formerly Safety Score) (50.9%), Connectivity (formerly Api Exposure) (35.0%)
- **Documentation Coverage:** 96.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetch` **(Many-Argument Workhorses)** (Impact: 184.5)
  * `fetch_remote` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `fetch_offline` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `fetch_apply_patches` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `fetch_extract_tar` **(Stateful Encapsulated Methods)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 10 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 19`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.276
  * `Betweenness (structural):` 0.001163 | `Closeness (structural):` 0.055374
  * `Imports (Out-Degree: 10):` crate::Error, crate::Result, crate::bail_other_err, crate::config::translate_mirror, crate::cook::cook_build, crate::cook::fetch_repo, crate::cook::fetch_repo::PlainPtyCallback, crate::cook::fs::*...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `native_bootstrap.sh` (SHELL | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.072)
- **Top Global Matches:** file_cluster_12: 8.072, file_cluster_7: 8.701, file_cluster_5: 10.459
- **Magnitude:** 410.92 | **LOC:** 1193 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 57.1%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 6.61; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.8%)
- **Documentation Coverage:** 26.087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ubuntu` **(Many-Argument Workhorses)** (Impact: 36.2)
    * *Intent:* ############################################################################### # This function take...
  * `fedora` **(Many-Argument Workhorses)** (Impact: 27.3)
    * *Intent:* ############################################################################### # This function take...
  * `suse` **(Compute Cores)** (Impact: 25.8)
    * *Intent:* ############################################################################### # This function take...
  * `gentoo` **(Compute Cores)** (Impact: 22.0)
    * *Intent:* ############################################################################### # This function take...
  * `rustInstall` **(Compute Cores)** (Impact: 19.8)
    * *Intent:* ############################################################################# # This function takes ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 325`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, Process Exit, Eval & Shell Execution `high_risk_execution: 23`, State Mutation `state_mutation: 38`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 11`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` env
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `recipes/demos/osdemo/osdemo.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.228)
- **Top Global Matches:** file_cluster_4: 7.228, file_cluster_6: 10.551, file_cluster_12: 11.969
- **Magnitude:** 388.34 | **LOC:** 548 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 6.61; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%), Complexity Load (formerly Cognitive Load) (62.2%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test` **(Many-Argument Workhorses)** (Impact: 62.1)
  * `display_image` **(Many-Argument Workhorses)** (Impact: 24.3)
  * `write_ppm` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `main` **(Compute Cores)** (Impact: 13.2)
  * `init_context` **(I/O & Config Routines)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 72 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 223
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 79`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` glu.h, osmesa.h, assert.h, math.h, orbital.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cook/fs.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.974)
- **Top Global Matches:** file_cluster_0: 7.974, file_cluster_4: 9.513, file_cluster_15: 10.317
- **Magnitude:** 326.94 | **LOC:** 451 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **21**; blast radius 22.644; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.1%), Guard Balance (formerly Safety Score) (53.5%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_git_remote_tracking` **(Compute Cores)** (Impact: 42.6)
    * *Intent:* /// (local_branch_name, remote_branch, remote_name, remote_url) /// -> ("fix_stuff", "master", "orig...
  * `move_dir_all_inner_fn` **(Generic / Templated Code)** (Impact: 29.4)
  * `check_files_present` **(Compute Cores)** (Impact: 20.2)
  * `copy_dir_all` **(Generic / Templated Code)** (Impact: 18.0)
  * `run_command_stdin` **(Many-Argument Workhorses)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 26`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.644
  * `Betweenness (structural):` 0.001295 | `Closeness (structural):` 0.067411
  * `Imports (Out-Degree: 3):` crate::Error, crate::Result, crate::bail_other_err, crate::config::translate_mirror, crate::cook::pty::PtyOut, crate::cook::pty::spawn_to_pipe, crate::wrap_io_err, crate::wrap_other_err...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/recipe.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.442)
- **Top Global Matches:** file_cluster_0: 8.442, file_cluster_12: 8.987, file_cluster_5: 9.406
- **Magnitude:** 320.72 | **LOC:** 717 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **18**; blast radius 46.972; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.7%), Connectivity (formerly Api Exposure) (69.1%)
- **Documentation Coverage:** 96.0784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new_recursive` **(Many-Argument Workhorses)** (Impact: 59.0)
  * `guess_version` **(Defensive Guards)** (Impact: 19.7)
  * `new` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `from_path` **(Compute Cores)** (Impact: 12.7)
  * `extract_cargo_ver` **(Callbacks & Closures)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 53`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 39`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 46.972
  * `Betweenness (structural):` 0.002395 | `Closeness (structural):` 0.086137
  * `Imports (Out-Degree: 3):` crate::WALK_DEPTH, crate::cook::package, crate::recipe::BuildKind, crate::recipe::BuildRecipe, crate::recipe::PackageRecipe, crate::recipe::Recipe, crate::recipe::SourceRecipe, crate::staged_pkg...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `podman_bootstrap.sh` (SHELL | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.513)
- **Top Global Matches:** file_cluster_12: 8.513, file_cluster_7: 8.53, file_cluster_5: 10.501
- **Magnitude:** 278.38 | **LOC:** 664 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 6.61; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%), Complexity Load (formerly Cognitive Load) (20.2%)
- **Documentation Coverage:** 21.0526% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `suse` **(Compute Cores)** (Impact: 24.2)
    * *Intent:* ############################################################################### # This function take...
  * `gentoo` **(Compute Cores)** (Impact: 20.5)
    * *Intent:* ############################################################################### # This function take...
  * `ubuntu` **(Compute Cores)** (Impact: 19.1)
    * *Intent:* ############################################################################### # This function take...
  * `fedora` **(Compute Cores)** (Impact: 18.8)
    * *Intent:* ############################################################################### # This function take...
  * `rustInstall` **(Compute Cores)** (Impact: 18.2)
    * *Intent:* ############################################################################# # This function takes ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 23`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 11`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` env
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `recipes/demos/sdl2-gears/gears.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.794)
- **Top Global Matches:** file_cluster_4: 7.794, file_cluster_6: 8.034, file_cluster_16: 14.088
- **Magnitude:** 251.86 | **LOC:** 524 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 6.61; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.6%), Guard Balance (formerly Safety Score) (64.1%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 68.9)
  * `gear` **(Many-Argument Workhorses)** (Impact: 23.1)
    * *Intent:* **/
  * `cleanup` **(I/O & Config Routines)** (Impact: 7.8)
  * `CheckSDLError` **(Compute Cores)** (Impact: 4.9)
  * `draw` **(I/O & Config Routines)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 126
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` SDL.h, SDL_image.h, SDL_mixer.h, SDL_opengl.h, SDL_ttf.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mk/qemu.mk` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.917)
- **Top Global Matches:** file_cluster_12: 6.917, file_cluster_7: 7.678, file_cluster_5: 9.869
- **Magnitude:** 193.18 | **LOC:** 379 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 7.172; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.5%), Guard Balance (formerly Safety Score) (76.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `qemu-deps` **(I/O & Config Routines)** (Impact: 4.2)
  * `qemu-deps` **(I/O & Config Routines)** (Impact: 2.1)
  * `qemu-deps` **(I/O & Config Routines)** (Impact: 2.1)
  * `qemu-deps` **(I/O & Config Routines)** (Impact: 2.0)
  * `qemu-deps` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 171
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 57`, Commented-Out Code `dead_code: 4`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009174
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/cook/package.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.418)
- **Top Global Matches:** file_cluster_6: 8.418, file_cluster_8: 10.833, file_cluster_4: 15.636
- **Magnitude:** 182.58 | **LOC:** 311 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **21**; blast radius 24.984; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.5%), Mutation Surface (formerly State Flux) (67.3%), Guard Balance (formerly Safety Score) (52.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `package` **(Many-Argument Workhorses)** (Impact: 65.6)
  * `package_toml` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `package_handle_push` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `package_target` **(Generic / Templated Code)** (Impact: 4.6)
  * `package_stage_paths` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.984
  * `Betweenness (structural):` 0.001807 | `Closeness (structural):` 0.064602
  * `Imports (Out-Degree: 7):` crate::Error, crate::config::CookConfig, crate::cook::cook_build::BuildResult, crate::cook::fetch, crate::cook::fs::*, crate::cook::pty::PtyOut, crate::log_to_pty, crate::recipe::BuildKind...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/cook/tree.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.814)
- **Top Global Matches:** file_cluster_6: 6.814, file_cluster_8: 12.008, file_cluster_4: 13.573
- **Magnitude:** 157.38 | **LOC:** 197 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 11.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `walk_tree_entry` **(Many-Argument Workhorses)** (Impact: 70.7)
  * `walk_file_tree` **(Many-Argument Workhorses)** (Impact: 30.0)
  * `display_pkg_fn` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `display_tree_entry` **(Many-Argument Workhorses)** (Impact: 4.1)
  * `format_size` **(Type Conversions)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.019
  * `Betweenness (structural):` 3.1e-05 | `Closeness (structural):` 0.048452
  * `Imports (Out-Degree: 1):` anyhow::Context, crate::recipe::CookRecipe, pkg::Package, pkg::PackageName, std::collections::HashMap, std::collections::HashSet, std::fmt::Write, std::fs::read_to_string...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `recipes/demos/gears/gears.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.235)
- **Top Global Matches:** file_cluster_16: 6.235, file_cluster_15: 8.565, file_cluster_2: 8.715
- **Magnitude:** 149.72 | **LOC:** 345 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 6.61; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (78.4%), Guard Balance (formerly Safety Score) (70.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gear` **(Many-Argument Workhorses)** (Impact: 22.8)
    * *Intent:* **/
  * `draw` **(I/O & Config Routines)** (Impact: 3.9)
  * `sync` **(Stateful Encapsulated Methods)** (Impact: 2.8)
  * `init` **(Encapsulated Accessors)** (Impact: 2.5)
  * `reshape` **(Stateful Encapsulated Methods)** (Impact: 2.4)
    * *Intent:* /* new window size or exposure */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 47`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` gl.h, glu.h, osmesa.h, math.h, orbital.h, stdio.h, stdlib.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `mk/repo.mk` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.661)
- **Top Global Matches:** file_cluster_12: 8.661, file_cluster_4: 8.745, file_cluster_15: 9.28
- **Magnitude:** 147.64 | **LOC:** 261 | **CtrlFlow:** 39.1% | **Authorship Centralization:** 90.9%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 7.172; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.8%), Guard Balance (formerly Safety Score) (51.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `debug.%` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* # Debug a statically linked program with gdbgui, for example: debug.drivers-initfs DEBUG_BIN=pcid # ...
  * `p.%` **(I/O & Config Routines)** (Impact: 9.9)
    * *Intent:* # Push compiled package into existing image # DO NOT RUN THIS WHILE QEMU ALIVE, THE DISK MIGHT CORRU...
  * `push` **(I/O & Config Routines)** (Impact: 9.9)
    * *Intent:* # Push all recipes specified by the filesystem config
  * `fetch` **(I/O & Config Routines)** (Impact: 5.4)
    * *Intent:* # Fetch all recipes source or binary from filesystem config
  * `f.%` **(I/O & Config Routines)** (Impact: 5.4)
    * *Intent:* # Invoke fetch for one or more targets separated by comma
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Function Declarations `func_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 35`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009174
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/config.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.42)
- **Top Global Matches:** file_cluster_5: 7.42, file_cluster_7: 8.279, file_cluster_12: 9.168
- **Magnitude:** 128.9 | **LOC:** 255 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 30.895; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Guard Balance (formerly Safety Score) (75.2%), Connectivity (formerly Api Exposure) (72.4%), Concurrency Surface (formerly Concurrency) (51.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_config` **(I/O & Config Routines)** (Impact: 18.1)
  * `translate_mirror` **(Defensive Guards)** (Impact: 10.1)
  * `extract_env` **(Defensive Guards)** (Impact: 5.5)
  * `from` **(State Mutators)** (Impact: 2.1)
  * `setup_test_config` **(Interface Declarations)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 13`, Test Assertions `test: 15`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.895
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.082569
  * `Imports (Out-Degree: 0):` self::*, serde::Deserialize, serde::Serialize, std::collections::HashMap, std::env, std::fs, std::str::FromStr, std::sync::OnceLock
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/bin/repo_builder.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.994)
- **Top Global Matches:** file_cluster_8: 9.994, file_cluster_6: 11.182, file_cluster_4: 18.613
- **Magnitude:** 124.4 | **LOC:** 291 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 6.61; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.8%), Guard Balance (formerly Safety Score) (51.5%), Mutation Surface (formerly State Flux) (48.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `publish_packages` **(Compute Cores)** (Impact: 95.0)
    * *Intent:* // TODO: Make this callable from repo bin
  * `is_newer` **(State Mutators)** (Impact: 5.7)
  * `main` **(Interface Declarations)** (Impact: 3.2)
  * `parse_args` **(Interface Declarations)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 14`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` cookbook::WALK_DEPTH, cookbook::cook::fetch, cookbook::cook::ident::get_ident, cookbook::cook::ident::init_ident, cookbook::cook::package, cookbook::recipe::CookRecipe, cookbook::staged_pkg, cookbook::web::CliWebConfig...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bin/aarch64-unknown-redox-llvm-config` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.921)
- **Top Global Matches:** file_cluster_9: 6.921, file_cluster_15: 12.734, file_cluster_16: 12.909
- **Magnitude:** 123.16 | **LOC:** 104 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 6.61; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.5%), Complexity Load (formerly Cognitive Load) (76.9%), Dead Code Surface (formerly Dead Code) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_unwanted_arch` **(Compute Cores)** (Impact: 18.7)
  * `main` **(I/O & Config Routines)** (Impact: 18.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 31`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bin/x86_64-unknown-redox-llvm-config` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.921)
- **Top Global Matches:** file_cluster_9: 6.921, file_cluster_15: 12.734, file_cluster_16: 12.909
- **Magnitude:** 123.16 | **LOC:** 104 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 6.61; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.5%), Complexity Load (formerly Cognitive Load) (76.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (16.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_unwanted_arch` **(Compute Cores)** (Impact: 18.7)
  * `main` **(I/O & Config Routines)** (Impact: 18.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 31`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `recipes/wip/dev/lang/perl5/configure_tool.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.983)
- **Top Global Matches:** file_cluster_7: 6.983, file_cluster_12: 7.966, file_cluster_5: 9.618
- **Magnitude:** 122.54 | **LOC:** 352 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.3%), Mutation Surface (formerly State Flux) (46.2%), Debt Markers (formerly Tech Debt) (21.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `whichprog` **(Compute Cores)** (Impact: 23.1)
    * *Intent:* # whichprog symbol VAR prog1 prog2
  * `tryfromenv` **(Compute Cores)** (Impact: 9.4)
  * `tryprog` **(Defensive Guards)** (Impact: 5.7)
    * *Intent:* # Toolchain detection
  * `detect_cc_version` **(I/O & Config Routines)** (Impact: 4.3)
    * *Intent:* # This is only a function for easy access to return-s # try.out contains `$cc --version` output. # #...
  * `setfromenv` **(State Mutators)** (Impact: 3.7)
    * *Intent:* # setfromvar what SHELLVAR
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 5`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cook/fetch_repo.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.115)
- **Top Global Matches:** file_cluster_12: 7.115, file_cluster_5: 7.134, file_cluster_7: 8.58
- **Magnitude:** 100.0 | **LOC:** 205 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 9.226; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.6%), Connectivity (formerly Api Exposure) (54.8%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_cached_repo` **(Compute Cores)** (Impact: 10.6)
  * `download_increment` **(Type Conversions)** (Impact: 6.5)
  * `fetch_end` **(Compute Cores)** (Impact: 4.6)
  * `download_start` **(Parameter Forwarders)** (Impact: 4.5)
  * `format_size` **(Type Conversions)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.226
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.049949
  * `Imports (Out-Degree: 1):` pkg::PackageName, pkg::RemotePackage, pkg::RepoManager, pkg::Repository, pkg::callback::Callback, pkg::callback::SilentCallback, pkg::net_backend::CurlBackend, pkg::net_backend::DownloadBackend...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cook/pty.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.094)
- **Top Global Matches:** file_cluster_12: 7.094, file_cluster_5: 7.618, file_cluster_0: 8.405
- **Magnitude:** 99.9 | **LOC:** 344 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **20**; blast radius 17.201; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.4%), Guard Balance (formerly Safety Score) (52.1%), Concurrency Surface (formerly Concurrency) (35.5%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spawn_command` **(Compute Cores)** (Impact: 12.7)
  * `openpty` **(Compute Cores)** (Impact: 7.8)
  * `read` **(Compute Cores)** (Impact: 5.8)
  * `spawn_to_pipe` **(Defensive Guards)** (Impact: 5.5)
  * `cloexec` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* /// Helper function to set the close-on-exec flag for a raw descriptor
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.201
  * `Betweenness (structural):` 6e-05 | `Closeness (structural):` 0.067411
  * `Imports (Out-Degree: 1):` crate::Error, crate::Result, crate::wrap_io_err, libc, libc::winsize, std::fs::File, std::io, std::io::PipeReader...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/web/html.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.57)
- **Top Global Matches:** file_cluster_12: 7.57, file_cluster_9: 7.817, file_cluster_15: 8.637
- **Magnitude:** 92.72 | **LOC:** 330 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 16.966; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.6%), Mutation Surface (formerly State Flux) (46.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_html_pkg` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `get_tree_url` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `generate_html_index` **(Many-Argument Workhorses)** (Impact: 8.1)
  * `get_hostname` **(Defensive Guards)** (Impact: 2.0)
  * `get_short_commit` **(Defensive Guards)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 13`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 16.966
  * `Betweenness (structural):` 0.000418 | `Closeness (structural):` 0.040802
  * `Imports (Out-Degree: 5):` crate::cook::ident, crate::cook::tree::format_size, crate::recipe::CookRecipe, crate::recipe::SourceRecipe, crate::web::get_category, pkg::Package, std::collections::BTreeMap, std::fs...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/staged_pkg.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.643)
- **Top Global Matches:** file_cluster_12: 8.643, file_cluster_5: 8.931, file_cluster_0: 8.964
- **Magnitude:** 90.86 | **LOC:** 161 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 34.256; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Connectivity (formerly Api Exposure) (43.6%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new_recursive_nonstop` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* /// List ordered success packages and map of failed packages. /// A package can be both success and ...
  * `new_recursive` **(Compute Cores)** (Impact: 16.9)
  * `from_path` **(Defensive Guards)** (Impact: 7.8)
  * `new` **(Defensive Guards)** (Impact: 3.0)
  * `list` **(Generic / Templated Code)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 34.256
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.071927
  * `Imports (Out-Degree: 0):` pkg::Package, pkg::PackageError, pkg::PackageName, std::borrow::Cow, std::collections::BTreeMap, std::collections::BTreeSet, std::collections::HashMap, std::ffi::OsStr...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `mk/prefix.mk` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.18)
- **Top Global Matches:** file_cluster_8: 9.18, file_cluster_6: 18.288, file_cluster_3: 21.017
- **Magnitude:** 84.62 | **LOC:** 411 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 7.172; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.7%), Debt Markers (formerly Tech Debt) (12.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `static_clean` **(I/O & Config Routines)** (Impact: 56.5)
    * *Intent:* # Remove relibc in sysroot and all statically linked recipes
  * `prefix` **(State Mutators)** (Impact: 1.1)
  * `prefix_clean` **(I/O & Config Routines)** (Impact: 1.1)
    * *Intent:* # Remove prefix builds and downloads
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Function Declarations `func_start: 3`
* *Risk/State:* TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 101`, Public / Exported Surface `api: 19`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009174
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `build.sh` (SHELL | Tier 0)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.728)
- **Top Global Matches:** file_cluster_11: 7.728, file_cluster_12: 7.738, file_cluster_2: 8.476
- **Magnitude:** 62.12 | **LOC:** 106 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.4%), Complexity Load (formerly Cognitive Load) (63.6%), Connectivity (formerly Api Exposure) (3.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `usage` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* #!/usr/bin/env bash # Alternative script for the build system Makefiles ############################...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `build.sh` (SHELL) | Magnitude: 62.12 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Print / Console Output (debug_prints: 34), Variable Declarations (core_var_decl: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `podman_bootstrap.sh` (SHELL) | Magnitude: 278.38 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 401), Structural Keywords (return/def/void/export) (structural_boundaries: 258), Print / Console Output (debug_prints: 132), Branches & Conditionals (branch: 97)
- `src/cook/fetch_repo.rs` (RUST) | Magnitude: 100.0 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Variable Declarations (core_var_decl: 24), Calls & Signatures With Arguments (args: 19)
- `scripts/network-boot.sh` (SHELL) | Magnitude: 1.53 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Process Exit, Eval & Shell Execution (high_risk_execution: 4), Print / Console Output (debug_prints: 4)
- `mk/repo.mk` (MAKEFILE) | Magnitude: 147.64 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 103), Branches & Conditionals (branch: 52), Public / Exported Surface (api: 35), Short-Circuit Boolean Operators (short_circuit: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/cook.rs` (RUST) | Magnitude: 23.68 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/bin/repo.rs` -> Churn: **95.05%** | Cog Load: 52.3756% | Debt: 14.9823%
- `mk/qemu.mk` -> Churn: **61.33%** | Cog Load: 94.5175% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/bin/repo.rs` -> **Wildan M** (93.8% isolated ownership) | Magnitude: 1104.04
- `src/cook/cook_build.rs` -> **Wildan M** (100.0% isolated ownership) | Magnitude: 611.58
- `src/cook/fetch.rs` -> **Wildan M** (100.0% isolated ownership) | Magnitude: 448.76
- `src/cook/fs.rs` -> **Wildan M** (100.0% isolated ownership) | Magnitude: 326.94
- `src/recipe.rs` -> **Wildan M** (100.0% isolated ownership) | Magnitude: 320.72

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/recipe.rs` -> **Severity: 0.209** (Bridge: 0.0024 * Flux: 87.282%)
- `src/cook/package.rs` -> **Severity: 0.122** (Bridge: 0.0018 * Flux: 67.3196%)
- `src/web.rs` -> **Severity: 0.105** (Bridge: 0.0011 * Flux: 96.1987%)
- `src/cook/fs.rs` -> **Severity: 0.104** (Bridge: 0.0013 * Flux: 80.528%)
- `src/cook/fetch.rs` -> **Severity: 0.024** (Bridge: 0.0012 * Flux: 20.3175%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/config.rs` -> **Severity: 6.212** (Embedded: 0.0826 * Error Risk: 75.2381%)
- `src/recipe.rs` -> **Severity: 4.613** (Embedded: 0.0861 * Error Risk: 53.5528%)
- `src/lib.rs` -> **Severity: 4.56** (Embedded: 0.0912 * Error Risk: 50.0%)
- `src/cook/ident.rs` -> **Severity: 4.174** (Embedded: 0.0596 * Error Risk: 70.0%)
- `src/staged_pkg.rs` -> **Severity: 4.04** (Embedded: 0.0719 * Error Risk: 56.1709%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/lib.rs` -> **Severity: 5001.024** (Blast Radius: 59.103 * Doc Risk: 84.6154%)
- `src/recipe.rs` -> **Severity: 4512.995** (Blast Radius: 46.972 * Doc Risk: 96.0784%)
- `src/config.rs` -> **Severity: 3089.5** (Blast Radius: 30.895 * Doc Risk: 100.0%)
- `src/staged_pkg.rs` -> **Severity: 2854.666** (Blast Radius: 34.256 * Doc Risk: 83.3333%)
- `src/cook/package.rs` -> **Severity: 2498.4** (Blast Radius: 24.984 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2383 call pairs -- scoped 18.3%, unique 0.0%, ambiguous 2.2%, external 79.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 1829 | 18.6% | 0.0% | 2.8% | 78.5% |
| shell | 307 | 22.1% | 0.0% | 0.0% | 77.9% |
| c | 215 | 10.2% | 0.0% | 0.0% | 89.8% |
| python | 27 | 14.8% | 0.0% | 0.0% | 85.2% |
| go | 1 | 0.0% | 0.0% | 0.0% | 100.0% |
| java | 1 | 0.0% | 0.0% | 0.0% | 100.0% |
| javascript | 1 | 0.0% | 0.0% | 0.0% | 100.0% |
| lua | 1 | 0.0% | 0.0% | 0.0% | 100.0% |
| zig | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 50 source files by call graph, 0 headers by include count, 60 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/bin/repo.rs` | 13 | 40 | 36 |
| `src/recipe.rs` | 7 | 14 | 16 |
| `src/cook/fs.rs` | 6 | 22 | 25 |
| `src/config.rs` | 5 | 8 | 8 |
| `src/cook/fetch.rs` | 4 | 4 | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pkg | 11 | 33 | 0 |
| serde | 3 | 5 | 0 |
| anyhow | 2 | 4 | 0 |
| cookbook | 2 | 35 | 0 |
| ansi_to_tui | 1 | 1 | 0 |
| bail_other_err | 1 | 1 | 0 |
| libc | 1 | 2 | 0 |
| pkgar | 1 | 1 | 0 |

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
