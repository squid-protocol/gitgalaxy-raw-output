# ARCHITECTURAL_BRIEF: brew
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/Homebrew/brew` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1719 analyzed artifact(s), 162646 LOC.
- **Load-bearing artifact:** `Library/Homebrew/utils/output.rb` -- 184 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Library/Homebrew/formula.rb` -- pulls in 59 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Library/Homebrew/formula.rb` at magnitude 1923.5 (structural weight, not risk).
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
| Total Artifacts | 2828 |
| Analyzed Artifacts (Scanned) | 1719 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1109 |
| Total LOC | 162646 |
| Volatility Index | 0.005 |
| % Scanned of codebase = | 60.8% |
| Dominant Lang | RUBY |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5549 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1468 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 18.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.7295 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 189 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUBY | 1572 | 149429 | 91.4% |
| SHELL | 53 | 4678 | 3.1% |
| YAML | 28 | 2439 | 1.6% |
| RUST | 20 | 3037 | 1.2% |
| JSON | 14 | 2302 | 0.8% |
| MARKDOWN | 13 | 0 | 0.8% |
| PLAINTEXT | 6 | 0 | 0.3% |
| HTML | 4 | 187 | 0.2% |
| SWIFT | 3 | 127 | 0.2% |
| XML | 3 | 0 | 0.2% |
| DOCKERFILE | 1 | 78 | 0.1% |
| M4 | 1 | 1 | 0.1% |
| JAVASCRIPT | 1 | 368 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1719 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 36%, Data / Markup / Trivial 17%, Large Core Modules (2) 11%, Large Core Modules (3) 9%, Parameter Forwarders Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1700 | 98.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 19 | 1.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1109*

**Composition by Extension & Reason:**
- `.rb`: 318x Excluded (ignored directory: vendor), 17x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: third-party)
- `.rbi`: 35x Excluded (Machine-Generated Source Code Signature: 14 LOC), 34x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Excluded (Machine-Generated Source Code Signature: 20 LOC)
- `no_extension`: 76x Excluded: Neighborhood Micro-Mass Limit Exceeded, 51x Unsupported Format (.undeterminable), 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pc`: 91x Excluded (Unsupported Extension: '.pc')
- `.md`: 83x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.gz`: 32x Excluded (Explicitly Denied Extension: '.gz')
- `.yml`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 54 LOC)
- `.zip`: 12x Excluded (Explicitly Denied Extension: '.zip')
- `.png`: 9x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 4x Excluded (ignored directory: .vscode), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 9119 LOC)
- `.txt`: 6x Excluded (ignored directory: vendor), 1x Excluded (Machine-Generated Source Code Signature: 87 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.diff`: 5x Excluded (Unsupported Extension: '.diff')
- `.erb`: 1x Excluded (Machine-Generated Source Code Signature: 200 LOC), 1x Excluded (Machine-Generated Source Code Signature: 259 LOC), 1x Excluded (Machine-Generated Source Code Signature: 212 LOC)
- `.tbz`: 4x Excluded (Unsupported Extension: '.tbz')
- `.sh`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.5 | 16.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.6 | 36.9 | 49.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 92.4 | 12.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 97.1 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.8 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 9.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 42.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 81.5 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 106 | 60 | 0 | `Library/Homebrew/rust/brew-rs/src/commands/fetch.rs` |
| cleanup | 90 | 19 | 0 | `Library/Homebrew/brew.sh` |
| guards | 5955 | 688 | 9 | `Library/Homebrew/formula.rb` |
| danger | 6574 | 750 | 10 | `Library/Homebrew/env_config.rb` |
| concurrency | 213 | 63 | 0 | `Library/Homebrew/rust/brew-rs/src/commands/fetch.rs` |
| connectivity | 2711 | 720 | 4 | `Library/Homebrew/formula.rb` |
| io | 1831 | 368 | 3 | `Library/Homebrew/test/formula_spec.rb` |
| crypto | 0 | 0 | 0 | - |
| ipc | 79 | 49 | 0 | `Library/Homebrew/bundle/extensions/flatpak.rb` |
| time | 234 | 68 | 0 | `Library/Homebrew/dev-cmd/contributions.rb` |
| serialization | 93 | 57 | 0 | `Library/Homebrew/utils/shared_audits.rb` |
| regex | 2689 | 473 | 4 | `Library/Homebrew/cask/macos.rb` |
| events | 53 | 23 | 0 | `Library/Homebrew/brew.sh` |
| tests | 19043 | 887 | 29 | `Library/Homebrew/test/formula_spec.rb` |
| docs | 1016 | 161 | 0 | `Library/Homebrew/formula.rb` |
| debt | 1390 | 368 | 2 | `Library/Homebrew/livecheck/livecheck.rb` |
| mutation | 28951 | 1015 | 49 | `Library/Homebrew/formula.rb` |
| dead_code | 122 | 61 | 0 | `Library/Homebrew/rust/brew-rs/tests/cli.rs` |
| credential | 63 | 27 | 0 | `Library/Homebrew/data/spdx/spdx_exceptions.json` |
| threat | 10 | 6 | 0 | `Library/Homebrew/test/bundle/mac_app_store_spec.rb` |
| ml_ai | 18 | 8 | 0 | `Library/Homebrew/rust/brew-rs/src/commands/fetch.rs` |
| ui | 11 | 5 | 0 | `Library/Homebrew/yard/templates/default/fulldoc/html/js/app.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Library/Homebrew/test/formula_spec.rb` (Hits: 68)
- `Library/Homebrew/test/cleanup_spec.rb` (Hits: 56)
- `Library/Homebrew/rust/brew-rs/tests/cli.rs` (Hits: 53)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **output.rb** (`Library/Homebrew/utils/output.rb`) — 184 inbound connections
2. **abstract_command.rb** (`Library/Homebrew/abstract_command.rb`) — 122 inbound connections
3. **args_parse.rb** (`Library/Homebrew/test/cmd/shared_examples/args_parse.rb`) — 108 inbound connections
4. **version.rb** (`Library/Homebrew/version.rb`) — 108 inbound connections
5. **cask_loader.rb** (`Library/Homebrew/cask/cask_loader.rb`) — 93 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **formula.rb** (`Library/Homebrew/formula.rb`) — 59 outbound dependencies
2. **fetch.rs** (`Library/Homebrew/rust/brew-rs/src/commands/fetch.rs`) — 54 outbound dependencies
3. **all.rb** (`Library/Homebrew/rubocops/all.rb`) — 42 outbound dependencies
4. **unpack_strategy.rb** (`Library/Homebrew/unpack_strategy.rb`) — 41 outbound dependencies
5. **formula_installer.rb** (`Library/Homebrew/formula_installer.rb`) — 31 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `checkable_urls` **(Many-Argument Workhorses)** (@ `Library/Homebrew/livecheck/livecheck.rb`) -> Impact: **300.5** | LOC: 522
- `run_checks` **(Many-Argument Workhorses)** (@ `Library/Homebrew/livecheck/livecheck.rb`) -> Impact: **295.3** | LOC: 267
- `homebrew-update` **(Compute Cores)** (@ `Library/Homebrew/cmd/update.sh`) -> Impact: **244.2** | LOC: 585
- `update_python_resources!` **(Many-Argument Workhorses)** (@ `Library/Homebrew/utils/pypi.rb`) -> Impact: **238.5** | LOC: 227
- `install_formula?` **(Many-Argument Workhorses)** (@ `Library/Homebrew/install.rb`) -> Impact: **198.2** | LOC: 185
- `initialize` **(Compute Cores)** (@ `Library/Homebrew/keg.rb`) -> Impact: **172.7** | LOC: 540
- `retrieve_and_display_info_and_open_pr` **(Many-Argument Workhorses)** (@ `Library/Homebrew/dev-cmd/bump.rb`) -> Impact: **169.6** | LOC: 173
- `Anonymous_Block_[Truncated]` **(I/O & Config Routines)** (@ `Library/Homebrew/shims/super/cc`) -> Impact: **132.1** | LOC: 521
- `install_dependent` **(Many-Argument Workhorses)** (@ `Library/Homebrew/test_bot/formulae_dependents.rb`) -> Impact: **126.7** | LOC: 163
- `curl_check_http_content` **(Many-Argument Workhorses)** (@ `Library/Homebrew/utils/curl.rb`) -> Impact: **126.5** | LOC: 131

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Library/Homebrew` | 160 | 25117.6 | 38.18% | 7.99% |
| `Library/Homebrew/dev-cmd` | 56 | 6774.98 | 47.1% | 4.8% |
| `Library/Homebrew/utils` | 49 | 6224.06 | 45.34% | 4.81% |
| `Library/Homebrew/cmd` | 82 | 5391.64 | 26.22% | 6.19% |
| `Library/Homebrew/cask` | 28 | 4214.18 | 38.8% | 4.12% |
| `Library/Homebrew/test` | 101 | 2923.84 | 1.9% | 0.0% |
| `Library/Homebrew/rubocops` | 40 | 2457.36 | 34.75% | 1.6% |
| `Library/Homebrew/test_bot` | 14 | 2174.76 | 49.12% | 8.17% |
| `Library/Homebrew/livecheck` | 8 | 1812.04 | 36.11% | 0.0% |
| `Library/Homebrew/bundle` | 16 | 1782.5 | 52.28% | 2.57% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Library/Homebrew/abstract_command.rb` -> **100.0%** Exposure
- `Library/Homebrew/dependencies.rbi` -> **100.0%** Exposure
- `Library/Homebrew/extend/blank.rb` -> **100.0%** Exposure
- `Library/Homebrew/extend/object/duplicable.rb` -> **100.0%** Exposure
- `Library/Homebrew/standalone/sorbet.rb` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Library/Homebrew/api/cask/cask_struct_generator.rb` -> **100.0%** Exposure
- `Library/Homebrew/api/formula/formula_struct_generator.rb` -> **100.0%** Exposure
- `Library/Homebrew/bottle_specification.rb` -> **100.0%** Exposure
- `Library/Homebrew/brew.rb` -> **100.0%** Exposure
- `Library/Homebrew/bundle.rb` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Library/Homebrew/extend/blank.rb` -> **0** Orphaned Functions | **18** Duplicates
- `Library/Homebrew/rust/brew-rs/tests/cli.rs` -> **15** Orphaned Functions | **0** Duplicates
- `Library/Homebrew/standalone/sorbet.rb` -> **0** Orphaned Functions | **11** Duplicates
- `Library/Homebrew/requirement.rb` -> **10** Orphaned Functions | **0** Duplicates
- `Library/Homebrew/utils/helpers.sh` -> **10** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `Library/Homebrew/utils/analytics.rb` -> **81.5222%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `31` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3677` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Library/Homebrew/formula.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.469)
- **Top Global Matches:** file_cluster_12: 7.469, file_cluster_5: 9.09, file_cluster_15: 10.155
- **Magnitude:** 1923.5 | **LOC:** 4995 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 16.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **59**; blast radius 5.037; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (92.4%), Guard Balance (formerly Safety Score) (56.5%)
- **Documentation Coverage:** 24.1312% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `system` **(Many-Argument Workhorses)** (Impact: 45.1)
  * `eligible_kegs_for_cleanup` **(Compute Cores)** (Impact: 30.4)
  * `outdated_kegs` **(Defensive Guards)** (Impact: 27.4)
  * `disable!` **(Defensive Guards)** (Impact: 23.7)
  * `initialize` **(Defensive Guards)** (Impact: 22.7)
    * *Intent:* # Only allow instances of subclasses. The base class does not hold any spec information (URLs etc). ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 10 instances
* *Amplified Cascading Flux:* 196 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *State Mutation (weighted view):* 693
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 296`, Structural Keywords (return/def/void/export) `structural_boundaries: 510`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 278`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, Process Exit, Eval & Shell Execution `high_risk_execution: 20`, State Mutation `state_mutation: 301`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 91`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 227`, Documentation Blocks `doc: 205`, Test Assertions `test: 97`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.037
  * `Betweenness (structural):` 0.039482 | `Closeness (structural):` 0.164156
  * `Imports (Out-Degree: 56):` APIHashable, BuildEnvironment::DSL, Cachable, Context, FileUtils, Forwardable, Homebrew::Livecheck::Constants, InstallRenamed...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `Library/Homebrew/livecheck/livecheck.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.084)
- **Top Global Matches:** file_cluster_6: 7.084, file_cluster_4: 10.641, file_cluster_8: 16.314
- **Magnitude:** 1287.76 | **LOC:** 1067 | **CtrlFlow:** 38.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **10**; blast radius 0.737; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 46.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkable_urls` **(Many-Argument Workhorses)** (Impact: 300.5)
  * `run_checks` **(Many-Argument Workhorses)** (Impact: 295.3)
  * `resolve_livecheck_reference` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `status_hash` **(Many-Argument Workhorses)** (Impact: 23.2)
  * `print_latest_version` **(Many-Argument Workhorses)** (Impact: 23.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 171 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 533
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 258`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 191`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.737
  * `Betweenness (structural):` 0.000326 | `Closeness (structural):` 0.004223
  * `Imports (Out-Degree: 13):` Utils::Output::Mixin, addressable, constants, error, livecheck_version, skip_conditions, strategy, ruby-progressbar...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `Library/Homebrew/formula_installer.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.035)
- **Top Global Matches:** file_cluster_4: 7.035, file_cluster_15: 11.354, file_cluster_6: 11.689
- **Magnitude:** 1208.04 | **LOC:** 1774 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 46.7%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **31**; blast radius 2.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (85.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.2%)
- **Documentation Coverage:** 90.5934% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install_dependency` **(Compute Cores)** (Impact: 33.2)
  * `check_install_sanity` **(I/O & Config Routines)** (Impact: 31.9)
  * `finish` **(I/O & Config Routines)** (Impact: 31.4)
  * `install` **(I/O & Config Routines)** (Impact: 29.9)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 29.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 166 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 14
* *State Mutation (weighted view):* 592
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 244`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 22`, State Mutation `state_mutation: 260`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 5`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Test Assertions `test: 24`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.303
  * `Betweenness (structural):` 0.020327 | `Closeness (structural):` 0.084334
  * `Imports (Out-Degree: 44):` FormulaCellarChecks, Utils::Output::Mixin, attestation, cache_store, cask_loader, caveats, cleaner, install...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `Library/Homebrew/cask/audit.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.005)
- **Top Global Matches:** file_cluster_4: 7.005, file_cluster_15: 9.964, file_cluster_12: 10.17
- **Magnitude:** 1012.72 | **LOC:** 1403 | **CtrlFlow:** 33.1% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 0.34; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.9%), Connectivity (formerly Api Exposure) (68.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `audit_signing` **(I/O & Config Routines)** (Impact: 34.3)
  * `audit_rosetta` **(I/O & Config Routines)** (Impact: 30.6)
  * `extract_artifacts` **(Defensive Guards)** (Impact: 29.7)
  * `cask_bundle_min_os` **(I/O & Config Routines)** (Impact: 26.4)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 126 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *State Mutation (weighted view):* 399
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 280`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 147`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 51`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.34
  * `Betweenness (structural):` 0.000342 | `Closeness (structural):` 0.001904
  * `Imports (Out-Degree: 24):` ::Utils::Curl, ::Utils::Output::Mixin, SystemCommand::Mixin, denylist, download, installer, quarantine, digest...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Library/Homebrew/tap.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.474)
- **Top Global Matches:** file_cluster_12: 8.474, file_cluster_5: 9.843, file_cluster_0: 10.249
- **Magnitude:** 999.78 | **LOC:** 1613 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 57.1%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **16**; blast radius 8.932; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.4%), Complexity Load (formerly Cognitive Load) (47.8%)
- **Documentation Coverage:** 49.9636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install` **(Many-Argument Workhorses)** (Impact: 114.4)
  * `fix_remote_configuration` **(Defensive Guards)** (Impact: 20.8)
  * `audit_exception` **(Compute Cores)** (Impact: 18.9)
  * `fetch` **(Defensive Guards)** (Impact: 16.5)
  * `autobump` **(I/O & Config Routines)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 107 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 400
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 186`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 11`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 33`, Test Assertions `test: 58`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.932
  * `Betweenness (structural):` 0.018982 | `Closeness (structural):` 0.189268
  * `Imports (Out-Degree: 23):` Cachable, Enumerable, T::Generic, T::Helpers, Utils::Output::Mixin, api, commands, completions...
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `Library/Homebrew/formula_auditor.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.217)
- **Top Global Matches:** file_cluster_6: 7.217, file_cluster_4: 9.976, file_cluster_8: 16.768
- **Magnitude:** 983.04 | **LOC:** 1250 | **CtrlFlow:** 37.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.257; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.7%)
- **Documentation Coverage:** 91.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `audit_deps` **(I/O & Config Routines)** (Impact: 62.1)
  * `audit_specs` **(I/O & Config Routines)** (Impact: 53.5)
  * `audit_revision` **(I/O & Config Routines)** (Impact: 31.1)
  * `committed_version_info` **(Compute Cores)** (Impact: 26.4)
  * `audit_file` **(I/O & Config Routines)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 129 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 31
* *State Mutation (weighted view):* 439
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 34`, State Mutation `state_mutation: 181`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 36`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.257
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.001551
  * `Imports (Out-Degree: 20):` FormulaCellarChecks, Utils::Curl, Utils::Output::Mixin, deprecate_disable, formula_name_cask_token_auditor, formula_versions, resource_auditor, git...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Library/Homebrew/download_strategy.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.058)
- **Top Global Matches:** file_cluster_12: 6.058, file_cluster_5: 8.805, file_cluster_15: 8.861
- **Magnitude:** 940.3 | **LOC:** 1708 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **20**; blast radius 1.015; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.1%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 72.5167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_url_basename_time_file_size` **(Defensive Guards)** (Impact: 28.1)
  * `fetch` **(Defensive Guards)** (Impact: 26.3)
  * `parse_basename` **(Defensive Guards)** (Impact: 19.3)
  * `detect_from_symbol` **(Compute Cores)** (Impact: 19.2)
  * `detect_from_url` **(Compute Cores)** (Impact: 18.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 106 instances
* *State Mutation (weighted view):* 363
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 135`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 151`, TODO / Stub Markers `planned_debt: 19`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 41`, Test Assertions `test: 39`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.015
  * `Betweenness (structural):` 0.010529 | `Closeness (structural):` 0.120168
  * `Imports (Out-Degree: 20):` Context, FileUtils, SystemCommand::Mixin, T::Helpers, Utils::Curl, Utils::Output::Mixin, github_packages, json...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `Library/Homebrew/brew.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.422)
- **Top Global Matches:** file_cluster_4: 9.422, file_cluster_6: 10.396, file_cluster_12: 13.62
- **Magnitude:** 847.38 | **LOC:** 1193 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.463; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (77.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.9%)
- **Documentation Coverage:** 81.4222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `auto-update` **(Compute Cores)** (Impact: 41.7)
    * *Intent:* # These variables are set from various Homebrew scripts. # shellcheck disable=SC2154
  * `rust-frontend-enabled` **(Defensive Guards)** (Impact: 12.8)
  * `check-run-command-as-root` **(I/O & Config Routines)** (Impact: 10.3)
  * `setup_curl` **(I/O & Config Routines)** (Impact: 6.8)
  * `setup_git` **(I/O & Config Routines)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 107 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 40
* *State Mutation (weighted view):* 344
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 645`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 130`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 78`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 22`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.463
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.001163
  * `Imports (Out-Degree: 18):` $HOMEBREW_BASH_COMMAND, --taps.sh, --version.sh, casks.sh, formulae.sh, mcp-server.sh, setup-ruby.sh, shellenv.sh...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Library/Homebrew/utils/github.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.162)
- **Top Global Matches:** file_cluster_12: 7.162, file_cluster_15: 9.444, file_cluster_5: 9.455
- **Magnitude:** 821.68 | **LOC:** 1040 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **9**; blast radius 3.353; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (68.6%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_bump_pr` **(Many-Argument Workhorses)** (Impact: 55.8)
    * *Intent:* # --write-only without --commit means don't take any git actions at all. return if args.write_only? ...
  * `check_for_duplicate_pull_requests` **(Many-Argument Workhorses)** (Impact: 31.9)
  * `fetch_pull_requests` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `organisation_repositories` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `sponsorships` **(I/O & Config Routines)** (Impact: 18.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 91 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 353
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 171`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 2`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.353
  * `Betweenness (structural):` 0.000942 | `Closeness (structural):` 0.161597
  * `Imports (Out-Degree: 8):` SystemCommand::Mixin, Utils::Output::Mixin, system_command, uri, curl, actions, api, output...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `Library/Homebrew/formulary.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.54)
- **Top Global Matches:** file_cluster_12: 7.54, file_cluster_15: 8.001, file_cluster_4: 8.488
- **Magnitude:** 777.84 | **LOC:** 1232 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 70.0%
- **Blast Radius:** changing it is visible to **82** in-repo importer(s); it depends on **19**; blast radius 6.252; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.1%)
- **Documentation Coverage:** 83.0125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_formula_from_struct!` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `tap_formula_name_type` **(Compute Cores)** (Impact: 33.6)
  * `resolve` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `load_formula` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `try_new` **(Compute Cores)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 83 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 296
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 130`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 7`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 4`, Test Assertions `test: 15`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.252
  * `Betweenness (structural):` 0.011417 | `Closeness (structural):` 0.154195
  * `Imports (Out-Degree: 21):` Cachable, Context, Utils::Output::Mixin, cachable, deprecate_disable, sha2, deep_transform_values, keys...
  * `Imported By (In-Degree: 82):` (Excluded from Brief to save tokens)

### `Library/Homebrew/cmd/update.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.996)
- **Top Global Matches:** file_cluster_6: 7.996, file_cluster_8: 12.992, file_cluster_4: 14.228
- **Magnitude:** 757.72 | **LOC:** 1053 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (94.2%), Complexity Load (formerly Cognitive Load) (81.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `homebrew-update` **(Compute Cores)** (Impact: 244.2)
  * `merge_or_rebase` **(Many-Argument Workhorses)** (Impact: 87.3)
  * `fetch_api_file` **(Compute Cores)** (Impact: 40.7)
  * `simulate_from_current_branch` **(Many-Argument Workhorses)** (Impact: 10.1)
    * *Intent:* # Used for testing purposes, e.g. for testing formula migration after # renaming it in the currently...
  * `macos_version_name` **(I/O & Config Routines)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 69 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 228
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 144`, Structural Keywords (return/def/void/export) `structural_boundaries: 640`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 90`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 11`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` lock.sh, Hide
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Library/Homebrew/deprecate_disable.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.528)
- **Top Global Matches:** file_cluster_2: 4.528, file_cluster_17: 5.342, file_cluster_15: 5.975
- **Magnitude:** 752.98 | **LOC:** 132 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 0.504; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (53.8%), Complexity Load (formerly Cognitive Load) (43.7%), Connectivity (formerly Api Exposure) (19.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.504
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.124253
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Library/Homebrew/dev-cmd/bump.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.841)
- **Top Global Matches:** file_cluster_6: 6.841, file_cluster_4: 10.357, file_cluster_8: 16.211
- **Magnitude:** 726.04 | **LOC:** 846 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 55.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.234; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (85.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `retrieve_and_display_info_and_open_pr` **(Many-Argument Workhorses)** (Impact: 169.6)
  * `run` **(I/O & Config Routines)** (Impact: 37.1)
  * `compare_versions` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `livecheck_result` **(Compute Cores)** (Impact: 19.5)
  * `handle_formulae_and_casks` **(Defensive Guards)** (Impact: 17.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 112 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 15
* *State Mutation (weighted view):* 363
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 23`, State Mutation `state_mutation: 139`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.234
  * `Betweenness (structural):` 5.7e-05 | `Closeness (structural):` 0.000582
  * `Imports (Out-Degree: 19):` abstract_command, bump_version_parser, json, livecheck, repology
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Library/Homebrew/utils/curl.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.073)
- **Top Global Matches:** file_cluster_4: 9.073, file_cluster_12: 9.126, file_cluster_5: 10.482
- **Magnitude:** 712.58 | **LOC:** 776 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **6**; blast radius 3.669; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.1%)
- **Documentation Coverage:** 74.0741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `curl_check_http_content` **(Many-Argument Workhorses)** (Impact: 126.5)
  * `curl_http_content_headers_and_checksum` **(Many-Argument Workhorses)** (Impact: 43.9)
  * `curl_with_workarounds` **(Many-Argument Workhorses)** (Impact: 35.6)
  * `curl_headers` **(Defensive Guards)** (Impact: 30.2)
  * `curl_args` **(Many-Argument Workhorses)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 340
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 126`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 16`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.669
  * `Betweenness (structural):` 0.002474 | `Closeness (structural):` 0.160745
  * `Imports (Out-Degree: 6):` SystemCommand::Mixin, T::Helpers, Utils::Output::Mixin, open3, system_command, timer
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `Library/Homebrew/cmd/update-report.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.827)
- **Top Global Matches:** file_cluster_4: 7.827, file_cluster_6: 9.786, file_cluster_12: 13.447
- **Magnitude:** 673.36 | **LOC:** 1000 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.238; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `report` **(Compute Cores)** (Impact: 62.8)
  * `output_update_report` **(I/O & Config Routines)** (Impact: 53.4)
  * `migrate_tap_migration` **(I/O & Config Routines)** (Impact: 23.4)
  * `dump` **(Compute Cores)** (Impact: 19.5)
  * `tap_or_untap_core_taps_if_necessary` **(Defensive Guards)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 109 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *State Mutation (weighted view):* 346
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 128`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Test Assertions `test: 15`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.238
  * `Betweenness (structural):` 6.7e-05 | `Closeness (structural):` 0.000582
  * `Imports (Out-Degree: 26):` Utils::Output::Mixin, abstract_command, cask_loader, migrator, cleanup, description_cache_store, descriptions, update-report...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Library/Homebrew/diagnostic.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.069)
- **Top Global Matches:** file_cluster_10: 7.069, file_cluster_15: 7.435, file_cluster_11: 7.881
- **Magnitude:** 638.96 | **LOC:** 1209 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **15**; blast radius 1.751; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (83.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.2%)
- **Documentation Coverage:** 90.1688% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checks` **(Defensive Guards)** (Impact: 14.7)
  * `__check_stray_files` **(Callbacks & Closures)** (Impact: 12.0)
  * `check_cask_xattr` **(I/O & Config Routines)** (Impact: 10.6)
    * *Intent:* # If quarantine is not available, a warning is already shown by check_cask_quarantine_support so jus...
  * `examine_git_origin` **(Compute Cores)** (Impact: 9.9)
  * `check_user_path_1` **(I/O & Config Routines)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 75 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 13
* *State Mutation (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 113`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 55`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Test Assertions `test: 9`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.751
  * `Betweenness (structural):` 0.00658 | `Closeness (structural):` 0.145008
  * `Imports (Out-Degree: 22):` SystemCommand::Mixin, Utils::Output::Mixin, caskroom, quarantine, development_tools, diagnostic, formula, formulary...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `Library/Homebrew/rust/brew-rs/src/commands/fetch.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.404)
- **Top Global Matches:** file_cluster_0: 8.404, file_cluster_15: 9.017, file_cluster_10: 9.152
- **Magnitude:** 615.72 | **LOC:** 1329 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **54**; blast radius 0.484; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.2%), Mutation Surface (formerly State Flux) (49.7%), Guard Balance (formerly Safety Score) (49.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetch_bottle` **(Many-Argument Workhorses)** (Impact: 48.3)
  * `load_formula_json` **(Stateful Encapsulated Methods)** (Impact: 30.9)
  * `resolve_bottle` **(Many-Argument Workhorses)** (Impact: 22.5)
  * `macos_version_name` **(Compute Cores)** (Impact: 22.2)
  * `start` **(Compute Cores)** (Impact: 21.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 159`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 31`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Test Assertions `test: 50`, Locks & Synchronization `sync_locks: 18`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.484
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.067729
  * `Imports (Out-Degree: 4):` anyhow::Context, anyhow::anyhow, anyhow::bail, crate::BrewResult, crate::delegate, crate::homebrew, crate::utils::tty, rayon::prelude::*...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Library/Homebrew/service.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.786)
- **Top Global Matches:** file_cluster_12: 8.786, file_cluster_5: 9.478, file_cluster_7: 10.39
- **Magnitude:** 592.72 | **LOC:** 674 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 0.685; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.4%), Complexity Load (formerly Cognitive Load) (73.2%)
- **Documentation Coverage:** 61.6538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_hash` **(Compute Cores)** (Impact: 27.3)
  * `to_plist` **(I/O & Config Routines)** (Impact: 26.9)
    * *Intent:* # command needs to be first because it initializes all other values base = { Label: plist_name, Prog...
  * `run` **(Compute Cores)** (Impact: 18.9)
    * *Intent:* # Save parameters for serialization if command @run_params = command elsif macos || linux @run_param...
  * `parse_cron` **(Defensive Guards)** (Impact: 15.8)
  * `to_systemd_unit` **(I/O & Config Routines)** (Impact: 15.8)
    * *Intent:* # command needs to be first because it initializes all other values cmd = command.map { |arg| Utils:...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 95 instances
* *State Mutation (weighted view):* 313
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 123`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Test Assertions `test: 24`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.685
  * `Betweenness (structural):` 0.000385 | `Closeness (structural):` 0.136317
  * `Imports (Out-Degree: 3):` Forwardable, OnSystem::MacOSAndLinux, ipaddr, on_system, service
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `Library/Homebrew/dev-cmd/bottle.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.106)
- **Top Global Matches:** file_cluster_4: 8.106, file_cluster_12: 8.86, file_cluster_5: 10.797
- **Magnitude:** 579.78 | **LOC:** 895 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%), Complexity Load (formerly Cognitive Load) (69.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge` **(I/O & Config Routines)** (Impact: 45.0)
  * `keg_contain?` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `merge_bottle_spec` **(Many-Argument Workhorses)** (Impact: 24.1)
  * `bottle_formula` **(Compute Cores)** (Impact: 15.4)
  * `bottle_output` **(Compute Cores)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 106 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 12
* *State Mutation (weighted view):* 374
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 162`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 1`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Test Assertions `test: 8`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.208
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 20):` FileUtils, abstract_command, api, erb, deep_merge, bottle, fileutils, formula...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Library/Homebrew/dev-cmd/bump-formula-pr.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.084)
- **Top Global Matches:** file_cluster_4: 7.084, file_cluster_9: 9.674, file_cluster_15: 11.357
- **Magnitude:** 577.34 | **LOC:** 875 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.297; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%), Complexity Load (formerly Cognitive Load) (70.4%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(I/O & Config Routines)** (Impact: 83.1)
  * `run_audit` **(Compute Cores)** (Impact: 29.5)
  * `update_resource_block!` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `check_new_version` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `fetch_resource_and_forced_version` **(Defensive Guards)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 99 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 25
* *State Mutation (weighted view):* 325
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 31`, State Mutation `state_mutation: 127`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.297
  * `Betweenness (structural):` 0.000122 | `Closeness (structural):` 0.000582
  * `Imports (Out-Degree: 14):` abstract_command, fileutils, formula, json, inreplace, pypi, tar
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Library/Homebrew/utils/pypi.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.711)
- **Top Global Matches:** file_cluster_4: 7.711, file_cluster_6: 9.198, file_cluster_15: 13.987
- **Magnitude:** 559.4 | **LOC:** 534 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 0.505; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.8%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_python_resources!` **(Many-Argument Workhorses)** (Impact: 238.5)
  * `basic_metadata` **(Defensive Guards)** (Impact: 21.7)
  * `pypi_info` **(Compute Cores)** (Impact: 21.2)
  * `pip_report` **(Compute Cores)** (Impact: 8.9)
  * `resource_blocks_from_formula` **(Compute Cores)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 63 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 81`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.505
  * `Betweenness (structural):` 0.000225 | `Closeness (structural):` 0.00285
  * `Imports (Out-Degree: 6):` Utils::Output::Mixin, formula, ast, inreplace, output
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Library/Homebrew/cleanup.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.937)
- **Top Global Matches:** file_cluster_4: 7.937, file_cluster_15: 9.547, file_cluster_10: 9.89
- **Magnitude:** 548.46 | **LOC:** 813 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **11**; blast radius 0.49; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%), Complexity Load (formerly Cognitive Load) (60.6%)
- **Documentation Coverage:** 91.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stale_formula?` **(Defensive Guards)** (Impact: 61.3)
  * `prune_prefix_symlinks_and_directories` **(I/O & Config Routines)** (Impact: 26.1)
  * `clean!` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `cleanup_cache` **(Compute Cores)** (Impact: 21.1)
  * `stale_cask?` **(Defensive Guards)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Test Assertions `test: 10`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.49
  * `Betweenness (structural):` 0.002646 | `Closeness (structural):` 0.065142
  * `Imports (Out-Degree: 20):` ObserverPathnameExtension, Utils::Output::Mixin, cask_loader, caskroom, cleanup, formula, installed_dependents, uninstall...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `Library/Homebrew/cli/parser.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.618)
- **Top Global Matches:** file_cluster_12: 8.618, file_cluster_4: 8.797, file_cluster_15: 10.426
- **Magnitude:** 548.02 | **LOC:** 766 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **11**; blast radius 4.237; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `switch` **(Many-Argument Workhorses)** (Impact: 72.1)
  * `named_args` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `parse` **(Many-Argument Workhorses)** (Impact: 27.2)
  * `generate_usage_banner` **(I/O & Config Routines)** (Impact: 24.7)
  * `parse_remaining` **(Defensive Guards)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 59 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 30
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 36`, State Mutation `state_mutation: 95`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Test Assertions `test: 20`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.237
  * `Betweenness (structural):` 0.005439 | `Closeness (structural):` 0.129407
  * `Imports (Out-Degree: 9):` Utils::Output::Mixin, abstract_command, config, args, error, commands, env_config, optparse...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `Library/Homebrew/bundle/brew.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.448)
- **Top Global Matches:** file_cluster_15: 7.448, file_cluster_4: 7.494, file_cluster_11: 8.659
- **Magnitude:** 545.9 | **LOC:** 592 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 0.629; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.3%), Guard Balance (formerly Safety Score) (69.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `install!` **(Many-Argument Workhorses)** (Impact: 30.8)
  * `formula_to_hash` **(Compute Cores)** (Impact: 29.9)
  * `link_change_state!` **(Compute Cores)** (Impact: 25.5)
  * `sort!` **(Compute Cores)** (Impact: 20.5)
    * *Intent:* # Step 1: Sort by formula full name while putting tap formulae behind core formulae. # So we can hav...
  * `dump` **(Callbacks & Closures)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 89`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.629
  * `Betweenness (structural):` 0.001983 | `Closeness (structural):` 0.006081
  * `Imports (Out-Degree: 11):` TSort, Utils::Output::Mixin, brew_services, package_type, formula, formulary, json, tab...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `Library/Homebrew/cask/installer.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.081)
- **Top Global Matches:** file_cluster_15: 7.081, file_cluster_11: 7.233, file_cluster_10: 8.134
- **Magnitude:** 528.4 | **LOC:** 923 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **12**; blast radius 7.537; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.8%), Complexity Load (formerly Cognitive Load) (61.4%)
- **Documentation Coverage:** 98.6111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `forbidden_tap_check` **(I/O & Config Routines)** (Impact: 20.9)
  * `forbidden_cask_and_formula_check` **(I/O & Config Routines)** (Impact: 20.2)
  * `install_artifacts` **(Defensive Guards)** (Impact: 12.6)
  * `install` **(I/O & Config Routines)** (Impact: 12.4)
  * `satisfy_cask_and_formula_dependencies` **(I/O & Config Routines)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 69 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *State Mutation (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 103`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.537
  * `Betweenness (structural):` 0.009016 | `Closeness (structural):` 0.078665
  * `Imports (Out-Degree: 19):` ::Utils::Output::Mixin, config, download, migrator, quarantine, tab, installer, formula_installer...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `Library/Homebrew/extend/os/linux/dev-cmd/bottle.rb` (RUBY) | Magnitude: 20.24 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 5), Class / Struct Declarations (class_start: 4)
- `Library/Homebrew/services/formulae.rb` (RUBY) | Magnitude: 16.54 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Class / Struct Declarations (class_start: 3), State Mutation (state_mutation: 3)
- `Library/Homebrew/unpack_strategy/executable.rb` (RUBY) | Magnitude: 7.58 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Regex & String Matching (regex_execution: 4), Function Declarations (func_start: 2)
- `Library/Homebrew/unpack_strategy/ttf.rb` (RUBY) | Magnitude: 7.68 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Regex & String Matching (regex_execution: 4), Function Declarations (func_start: 2)
- `Library/Homebrew/unpack_strategy/self_extracting_executable.rb` (RUBY) | Magnitude: 7.58 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Function Declarations (func_start: 2), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `Library/Homebrew/cask/caskroom.rb` (RUBY) | Magnitude: 26.56 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Function Declarations (func_start: 7), Short-Circuit Boolean Operators (short_circuit: 4)
- `Library/Homebrew/sorbet/tapioca/compilers/args.rb` (RUBY) | Magnitude: 35.44 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 8), Branches & Conditionals (branch: 6)
- `Library/Homebrew/test/rubocops/shell_commands_spec.rb` (RUBY) | Magnitude: 6.44 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 184), Process Exit, Eval & Shell Execution (high_risk_execution: 35), Test Assertions (test: 16), Closures & Lambdas (closures: 15)
- `Library/Homebrew/test/rubocops/text_spec.rb` (RUBY) | Magnitude: 8.24 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 229), Process Exit, Eval & Shell Execution (high_risk_execution: 44), Test Assertions (test: 20), Closures & Lambdas (closures: 19)
- `Library/Homebrew/test/support/fixtures/cask/Casks/appdir-interpolation.rb` (RUBY) | Magnitude: 0.0 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Closures & Lambdas (closures: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Library/Homebrew/cask/dsl/container.rb` (RUBY) | Magnitude: 19.68 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Function Declarations (func_start: 4), Class / Struct Declarations (class_start: 3)
- `Library/Homebrew/cask/dsl/version.rb` (RUBY) | Magnitude: 64.42 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Function Declarations (func_start: 24), Documentation Blocks (doc: 13)
- `Library/Homebrew/patch.rb` (RUBY) | Magnitude: 103.8 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Structural Keywords (return/def/void/export) (structural_boundaries: 36), State Mutation (state_mutation: 22), Branches & Conditionals (branch: 15)
- `Library/Homebrew/os/linux/libstdcxx.rb` (RUBY) | Magnitude: 34.86 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 7), Short-Circuit Boolean Operators (short_circuit: 6)
- `Library/Homebrew/cask/dsl/conflicts_with.rb` (RUBY) | Magnitude: 10.4 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Function Declarations (func_start: 3), Class / Struct Declarations (class_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `Library/Homebrew/test/test_bot/test_formulae_spec.rb` (RUBY) | Magnitude: 7.06 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Closures & Lambdas (closures: 7), Test Assertions (test: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `Library/Homebrew/extend/blank.rb` (RUBY) | Magnitude: 30.04 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Function Declarations (func_start: 21), Duplicated Logic (duplicate_logic: 18)
- `Library/Homebrew/bundle/extensions/extension.rb` (RUBY) | Magnitude: 186.38 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 291), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Function Declarations (func_start: 46), State Mutation (state_mutation: 25)
- `Library/Homebrew/development_tools.rb` (RUBY) | Magnitude: 104.66 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Function Declarations (func_start: 21), Short-Circuit Boolean Operators (short_circuit: 14)
- `Library/Homebrew/on_system.rb` (RUBY) | Magnitude: 116.22 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Branches & Conditionals (branch: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `Library/Homebrew/extend/hash/keys.rb` (RUBY) | Magnitude: 52.16 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 12), Branches & Conditionals (branch: 9)
- `Library/Homebrew/utils/analytics.sh` (SHELL) | Magnitude: 18.02 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Space Indentation (indent_spaces: 24), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Library/Homebrew/test_bot/test.rb` (RUBY) | Magnitude: 58.4 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 18), State Mutation (state_mutation: 10), Function Declarations (func_start: 8)
- `Library/Homebrew/dev-cmd/generate-cask-api.rb` (RUBY) | Magnitude: 50.06 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), State Mutation (state_mutation: 15), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 14)
- `Library/Homebrew/bundle/brew.rb` (RUBY) | Magnitude: 545.9 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 464), Structural Keywords (return/def/void/export) (structural_boundaries: 116), Branches & Conditionals (branch: 97), State Mutation (state_mutation: 89)
- `Library/Homebrew/extend/ENV.rb` (RUBY) | Magnitude: 20.84 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Function Declarations (func_start: 5), Imports & Includes (import: 5)
- `Library/Homebrew/rubocops/cask/stanza_order.rb` (RUBY) | Magnitude: 44.84 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `Library/Homebrew/test/support/lib/startup/config.rb` (RUBY) | Magnitude: 10.08 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 28), Defensive Checks (assert/try/guards) (safety: 27), UPPER_CASE Names (design_upper_case: 27), Immutability (const/readonly/final) (immutability_locks: 21)
- `Library/Homebrew/shims/mac/super/ruby` (SHELL) | Magnitude: 6.44 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 2), Branches & Conditionals (branch: 1), Short-Circuit Boolean Operators (short_circuit: 1)
- `Library/Homebrew/shims/mac/super/swift` (SHELL) | Magnitude: 6.34 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 2), Branches & Conditionals (branch: 1), Short-Circuit Boolean Operators (short_circuit: 1)
- `Library/Homebrew/startup/ruby_path.rb` (RUBY) | Magnitude: 1.24 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Defensive Checks (assert/try/guards) (safety: 2), Immutability (const/readonly/final) (immutability_locks: 2), Variable Declarations (core_var_decl: 2), UPPER_CASE Names (design_upper_case: 2)
- `Library/Homebrew/rubocops/all.rb` (RUBY) | Magnitude: 4.24 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 42), Imports & Includes (import: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Library/Homebrew/extend/os/mac/utils/socket.rb` (RUBY) | Magnitude: 7.26 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Class / Struct Declarations (class_start: 4), Branches & Conditionals (branch: 1)
- `Library/Homebrew/test/rubocops/lines/generate_completions_spec.rb` (RUBY) | Magnitude: 6.0 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Process Exit, Eval & Shell Execution (high_risk_execution: 14), Test Assertions (test: 9), Closures & Lambdas (closures: 9)
- `Library/Homebrew/test/rubocops/cask/no_overrides_spec.rb` (RUBY) | Magnitude: 6.56 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 190), Process Exit, Eval & Shell Execution (high_risk_execution: 37), Test Assertions (test: 15), Closures & Lambdas (closures: 15)
- `Library/Homebrew/test/rubocops/checksum/checksum_case_spec.rb` (RUBY) | Magnitude: 3.9 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Test Assertions (test: 5), Process Exit, Eval & Shell Execution (high_risk_execution: 4), Closures & Lambdas (closures: 4)
- `Library/Homebrew/items.sh` (SHELL) | Magnitude: 26.0 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `Library/Homebrew/rubocops/lines.rb` (RUBY) | Magnitude: 517.38 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 764), Branches & Conditionals (branch: 137), Process Exit, Eval & Shell Execution (high_risk_execution: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 123)
- `Library/Homebrew/utils/curl.rb` (RUBY) | Magnitude: 712.58 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 544), State Mutation (state_mutation: 126), Branches & Conditionals (branch: 99), Variable Declarations (core_var_decl: 80)
- `Library/Homebrew/github_packages.rb` (RUBY) | Magnitude: 425.34 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 453), Variable Declarations (core_var_decl: 91), State Mutation (state_mutation: 79), snake_case Names (design_snake_case: 78)
- `Library/Homebrew/dev-cmd/contributions.rb` (RUBY) | Magnitude: 201.68 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), State Mutation (state_mutation: 46), Variable Declarations (core_var_decl: 45), snake_case Names (design_snake_case: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `Library/Homebrew/formula_info.rb` (RUBY) | Magnitude: 39.84 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Function Declarations (func_start: 10), Branches & Conditionals (branch: 6)
- `Library/Homebrew/lazy_object.rb` (RUBY) | Magnitude: 29.94 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 8), Function Declarations (func_start: 6)
- `Library/Homebrew/cask/artifact.rb` (RUBY) | Magnitude: 3.76 | Delta: **0.163** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 32), Imports & Includes (import: 30), Space Indentation (indent_spaces: 21), Defensive Checks (assert/try/guards) (safety: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `Library/Homebrew/ignorable.rb` (RUBY) | Magnitude: 13.78 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Error Exits (raise/throw/abort) (panics_and_aborts: 6), Function Declarations (func_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `Library/Homebrew/dev-cmd/vendor-gems.rb` (RUBY) | Magnitude: 24.3 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Branches & Conditionals (branch: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Process Exit, Eval & Shell Execution (high_risk_execution: 7)
- `Library/Homebrew/dev-cmd/generate-formula-api.rb` (RUBY) | Magnitude: 47.06 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 13)
- `Library/Homebrew/rubocops/deprecate_disable.rb` (RUBY) | Magnitude: 48.08 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 11), Branches & Conditionals (branch: 9)
- `Library/Homebrew/rubocops/move_to_extend_os.rb` (RUBY) | Magnitude: 23.06 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 8), Process Exit, Eval & Shell Execution (high_risk_execution: 6)
- `Library/Homebrew/language/perl.rb` (RUBY) | Magnitude: 17.5 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 4), Branches & Conditionals (branch: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `Library/Homebrew/bundle.rb` -> Churn: **92.31%** | Cog Load: 71.4233% | Debt: 0.0%
- `Library/Homebrew/cask/cask_loader.rb` -> Churn: **85.43%** | Cog Load: 52.6339% | Debt: 8.9628%
- `Library/Homebrew/formula_installer.rb` -> Churn: **85.43%** | Cog Load: 73.2187% | Debt: 0.0%
- `Library/Homebrew/dev-cmd/bump.rb` -> Churn: **85.39%** | Cog Load: 76.893% | Debt: 0.0%
- `Library/Homebrew/download_queue.rb` -> Churn: **79.2%** | Cog Load: 99.5024% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `Library/Homebrew/cmd/update.sh` -> **Divyansh Singh** (100.0% isolated ownership) | Magnitude: 757.72
- `Library/Homebrew/dev-cmd/bottle.rb` -> **Douglas Eichelberger** (100.0% isolated ownership) | Magnitude: 579.78
- `Library/Homebrew/bundle/brew.rb` -> **Mike McQuaid** (100.0% isolated ownership) | Magnitude: 545.9
- `Library/Homebrew/bundle/extensions/flatpak.rb` -> **Mike McQuaid** (100.0% isolated ownership) | Magnitude: 418.4
- `Library/Homebrew/dev-cmd/pr-pull.rb` -> **Douglas Eichelberger** (100.0% isolated ownership) | Magnitude: 401.82

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Library/Homebrew/formula.rb` -> **Severity: 3.947** (Bridge: 0.0395 * Flux: 99.979%)
- `Library/Homebrew/exceptions.rb` -> **Severity: 3.731** (Bridge: 0.0373 * Flux: 99.9755%)
- `Library/Homebrew/utils/output.rb` -> **Severity: 2.114** (Bridge: 0.0211 * Flux: 100.0%)
- `Library/Homebrew/formula_installer.rb` -> **Severity: 2.033** (Bridge: 0.0203 * Flux: 100.0%)
- `Library/Homebrew/tap.rb` -> **Severity: 1.898** (Bridge: 0.019 * Flux: 99.9984%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `Library/Homebrew/env_config.rb` -> **Severity: 16.704** (Embedded: 0.1684 * Error Risk: 99.21%)
- `Library/Homebrew/utils/output.rb` -> **Severity: 15.988** (Embedded: 0.2341 * Error Risk: 68.2799%)
- `Library/Homebrew/exceptions.rb` -> **Severity: 13.633** (Embedded: 0.1955 * Error Risk: 69.7434%)
- `Library/Homebrew/utils.rb` -> **Severity: 12.955** (Embedded: 0.2101 * Error Risk: 61.6567%)
- `Library/Homebrew/utils/formatter.rb` -> **Severity: 12.924** (Embedded: 0.204 * Error Risk: 63.3643%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `Library/Homebrew/utils/output.rb` -> **Severity: 2027.192** (Blast Radius: 28.565 * Doc Risk: 70.9677%)
- `Library/Homebrew/context.rb` -> **Severity: 1781.528** (Blast Radius: 19.449 * Doc Risk: 91.6%)
- `Library/Homebrew/version/parser.rb` -> **Severity: 1506.5** (Blast Radius: 15.065 * Doc Risk: 100.0%)
- `Library/Homebrew/exceptions.rb` -> **Severity: 1480.073** (Blast Radius: 16.158 * Doc Risk: 91.6%)
- `Library/Homebrew/utils/popen.rb` -> **Severity: 1461.3** (Blast Radius: 14.613 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 888 literal sites + 6 sites through wrappers = 894
- **`panics_and_aborts`:** 906 literal sites + 1 sites through wrappers = 907

- `exec_editor` (function, debug_prints, primitive): 3 call sites in 3 files -- `Library/Homebrew/extend/kernel.rb`
- `inreplace` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `Library/Homebrew/formula.rb`
- `print_cask_cache` (function, debug_prints, primitive): 1 call sites in 1 files -- `Library/Homebrew/cmd/--cache.rb`
- `print_tap_json` (function, debug_prints, primitive): 1 call sites in 1 files -- `Library/Homebrew/cmd/tap-info.rb`
- `stdout_print_and_flush` (function, debug_prints, primitive): 1 call sites in 1 files -- `Library/Homebrew/download_queue.rb`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 45934 call pairs -- scoped 18.4%, unique 1.1%, ambiguous 31.6%, external 49.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| ruby | 44035 | 18.1% | 1.1% | 32.9% | 47.9% |
| rust | 1244 | 20.6% | 0.0% | 0.0% | 79.4% |
| shell | 504 | 35.3% | 3.6% | 3.8% | 57.3% |
| javascript | 149 | 8.7% | 0.0% | 0.0% | 91.3% |
| swift | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 844 source files by call graph, 0 headers by include count, 875 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Library/Homebrew/standalone/sorbet.rb` | 301 | 745 | 961 |
| `Library/Homebrew/lazy_object.rb` | 172 (+1 possible) | 360 | 357 |
| `Library/Homebrew/sbom.rb` | 145 | 260 | 458 |
| `Library/Homebrew/formula.rb` | 140 (+47 possible) | 240 | 163 |
| `Library/Homebrew/version.rb` | 136 (+73 possible) | 188 | 228 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| anyhow | 5 | 10 | 0 |
| sha2 | 2 | 3 | 0 |
| rayon | 1 | 1 | 0 |
| regex | 1 | 1 | 0 |
| reqwest | 1 | 4 | 0 |
| rust_fuzzy_search | 1 | 1 | 0 |
| serde | 1 | 1 | 0 |
| serde_json | 1 | 1 | 0 |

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
