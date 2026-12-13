# ARCHITECTURAL_BRIEF: tauri
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/tauri-apps/tauri` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 665 analyzed artifact(s), 78426 LOC.
- **Load-bearing artifact:** `crates/tauri-cli/src/error.rs` -- 68 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `crates/tauri-runtime-wry/src/lib.rs` -- pulls in 157 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `crates/tauri-runtime-wry/src/lib.rs` at magnitude 1912.38 (structural weight, not risk).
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
| Total Artifacts | 1064 |
| Analyzed Artifacts (Scanned) | 665 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 399 |
| Total LOC | 78426 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 62.5% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6045 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1254 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 26.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.5459 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 28 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 284 | 63959 | 42.7% |
| MARKDOWN | 72 | 0 | 10.8% |
| JSON | 56 | 2358 | 8.4% |
| KOTLIN | 42 | 1961 | 6.3% |
| PLAINTEXT | 38 | 0 | 5.7% |
| JAVASCRIPT | 34 | 1012 | 5.1% |
| YAML | 31 | 1949 | 4.7% |
| HTML | 31 | 2477 | 4.7% |
| TYPESCRIPT | 27 | 3525 | 4.1% |
| XML | 21 | 2 | 3.2% |
| SWIFT | 17 | 761 | 2.6% |
| CSS | 3 | 133 | 0.5% |
| GROOVY | 3 | 60 | 0.5% |
| SHELL | 2 | 134 | 0.3% |
| OBJECTIVE-C | 2 | 11 | 0.3% |
| BATCH | 1 | 66 | 0.2% |
| RUBY | 1 | 18 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 665 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 45%, Generic / Templated Code Files 12%, Large Core Modules (3) 9%, Large Core Modules (2) 8%, Declarative / Non-Code 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 553 | 83.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 110 | 16.5% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 399*

**Composition by Extension & Reason:**
- `.png`: 79x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 34x Excluded (Unsupported Extension: '.toml'), 23x Unsupported Format (.toml), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 46x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (Unsupported Extension: '.crate-manifest'), 2x Excluded (Unsupported Extension: 'no_extension')
- `.rs`: 35x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: vendor), 2x Excluded (ignored directory: build)
- `.md`: 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2402 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 4031 LOC)
- `.nsh`: 24x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.0`: 11x Excluded (Unsupported Extension: '.0'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.snap`: 12x Excluded (Unsupported Extension: '.snap')
- `.json`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: .vscode), 2x Excluded (Massive Static Asset Blob: 3877 LOC)
- `.ico`: 7x Excluded (Explicitly Denied Extension: '.ico')
- `.js`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 1 exceeds 500 chars), 1x Excluded (ignored directory: dist)
- `.html`: 6x Excluded (ignored directory: dist)
- `.pro`: 5x Excluded (Unsupported Extension: '.pro')
- `.xml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 27 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.4 | 5.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.0 | 29.7 | 47.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 92.6 | 19.4 | 7.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 20.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 40.1 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.8 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 88.7 | 5.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 51.0 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.9 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 503 | 105 | 1 | `crates/tauri-runtime-wry/src/lib.rs` |
| cleanup | 32 | 18 | 0 | `crates/tauri-runtime-wry/src/lib.rs` |
| guards | 2154 | 271 | 9 | `crates/tauri-runtime-wry/src/lib.rs` |
| danger | 1548 | 204 | 6 | `crates/tauri-runtime-wry/src/lib.rs` |
| concurrency | 1725 | 135 | 5 | `packages/api/src/window.ts` |
| connectivity | 4596 | 361 | 16 | `crates/tauri-utils/src/config.rs` |
| io | 369 | 126 | 2 | `examples/api/src/App.svelte` |
| crypto | 0 | 0 | 0 | - |
| ipc | 28 | 20 | 0 | `crates/tauri-macros/src/command/wrapper.rs` |
| time | 37 | 23 | 0 | `crates/tauri-cli/src/interface/rust.rs` |
| serialization | 149 | 60 | 0 | `crates/tauri-utils/src/config.rs` |
| regex | 13 | 9 | 0 | `crates/tauri-cli/templates/mobile/android/gradlew` |
| events | 461 | 119 | 1 | `crates/tauri-runtime-wry/src/lib.rs` |
| tests | 670 | 70 | 1 | `crates/tauri-utils/src/config.rs` |
| docs | 11820 | 248 | 23 | `crates/tauri-utils/src/config.rs` |
| debt | 419 | 108 | 1 | `crates/tauri-runtime/src/lib.rs` |
| mutation | 10106 | 373 | 42 | `crates/tauri-runtime-wry/src/lib.rs` |
| dead_code | 664 | 111 | 1 | `crates/tauri/src/window/mod.rs` |
| credential | 8 | 7 | 0 | `crates/tauri-utils/src/acl/build.rs` |
| threat | 24 | 1 | 0 | `crates/tauri/src/ipc/format_callback.rs` |
| ml_ai | 221 | 29 | 0 | `crates/tauri-runtime-wry/src/lib.rs` |
| ui | 356 | 81 | 1 | `examples/api/src/views/Window.svelte` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `examples/api/src/App.svelte` (Hits: 16)
- `crates/tauri-cli/templates/plugin/__example-api/tauri-app/src/App.svelte` (Hits: 12)
- `.github/workflows/publish-cli-js.yml` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **error.rs** (`crates/tauri-cli/src/error.rs`) — 68 inbound connections
2. **app.rs** (`crates/tauri/src/app.rs`) — 62 inbound connections
3. **lib.rs** (`crates/tauri/src/lib.rs`) — 62 inbound connections
4. **config.rs** (`crates/tauri-utils/src/config.rs`) — 43 inbound connections
5. **mod.rs** (`crates/tauri/src/path/mod.rs`) — 41 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`crates/tauri-runtime-wry/src/lib.rs`) — 157 outbound dependencies
2. **lib.rs** (`crates/tauri/src/lib.rs`) — 124 outbound dependencies
3. **mod.rs** (`crates/tauri/src/webview/mod.rs`) — 86 outbound dependencies
4. **app.rs** (`crates/tauri/src/app.rs`) — 82 outbound dependencies
5. **mod.rs** (`crates/tauri/src/window/mod.rs`) — 66 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `create_webview` **(Many-Argument Workhorses)** (@ `crates/tauri-runtime-wry/src/lib.rs`) -> Impact: **202.7** | LOC: 604
- `handle_user_message` **(Many-Argument Workhorses)** (@ `crates/tauri-runtime-wry/src/lib.rs`) -> Impact: **162.8** | LOC: 817
- `resolve_access_message` **(Many-Argument Workhorses)** (@ `crates/tauri/src/ipc/authority.rs`) -> Impact: **129.5** | LOC: 209
- `tauri_config_to_bundle_settings` **(Many-Argument Workhorses)** (@ `crates/tauri-cli/src/interface/rust.rs`) -> Impact: **110.2** | LOC: 337
- `run_build` **(Many-Argument Workhorses)** (@ `crates/tauri-cli/src/mobile/ios/build.rs`) -> Impact: **108.3** | LOC: 187
- `android` **(Many-Argument Workhorses)** (@ `crates/tauri-cli/src/icon.rs`) -> Impact: **108.2** | LOC: 254
- `context_codegen` **(Compute Cores)** (@ `crates/tauri-codegen/src/context.rs`) -> Impact: **107.1** | LOC: 360
  * *Intent:* /// Build a `tauri::Context` for including in application code.
- `migrate_imports` **(Many-Argument Workhorses)** (@ `crates/tauri-cli/src/migrate/migrations/v1/frontend.rs`) -> Impact: **100.3** | LOC: 218
- `get_response` **(Many-Argument Workhorses)** (@ `crates/tauri/src/protocol/asset.rs`) -> Impact: **93.9** | LOC: 198
- `create_window` **(Many-Argument Workhorses)** (@ `crates/tauri-runtime-wry/src/lib.rs`) -> Impact: **90.4** | LOC: 221

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `crates/tauri-runtime-wry/src` | 4 | 2134.28 | 9.95% | 8.91% |
| `crates/tauri-utils/src` | 12 | 1853.4 | 6.72% | 8.22% |
| `crates/tauri/src` | 9 | 1777.62 | 15.63% | 32.54% |
| `packages/api/src` | 14 | 1662.91 | 27.95% | 9.29% |
| `crates/tauri/src/webview` | 3 | 1523.28 | 11.92% | 35.89% |
| `crates/tauri-cli/src` | 12 | 1416.88 | 12.82% | 2.79% |
| `crates/tauri/src/menu` | 8 | 1296.06 | 5.66% | 10.46% |
| `crates/tauri-cli/src/helpers` | 17 | 1285.3 | 14.0% | 5.85% |
| `crates/tauri/src/ipc` | 7 | 1192.72 | 7.84% | 20.64% |
| `crates/tauri-cli/src/mobile/ios` | 6 | 1042.64 | 11.78% | 5.37% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `crates/tauri-runtime/src/lib.rs` -> **100.0%** Exposure
- `.github/ISSUE_TEMPLATE/bug_report.yml` -> **99.9995%** Exposure
- `.github/workflows/publish-cli-js.yml` -> **99.9964%** Exposure
- `crates/tauri/src/resources/mod.rs` -> **99.996%** Exposure
- `crates/tauri/mobile/android/src/main/java/app/tauri/plugin/PluginManager.kt` -> **99.9933%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `crates/tauri-cli/src/helpers/cargo_manifest.rs` -> **100.0%** Exposure
- `crates/tauri-cli/src/helpers/mod.rs` -> **100.0%** Exposure
- `crates/tauri-cli/src/helpers/pbxproj.rs` -> **100.0%** Exposure
- `crates/tauri-cli/src/helpers/prompts.rs` -> **100.0%** Exposure
- `examples/api/src/components/MenuItemBuilder.svelte` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `crates/tauri-runtime/src/lib.rs` -> **94** Orphaned Functions | **27** Duplicates
- `crates/tauri/src/window/mod.rs` -> **104** Orphaned Functions | **0** Duplicates
- `crates/tauri/src/webview/mod.rs` -> **69** Orphaned Functions | **0** Duplicates
- `crates/tauri-runtime-wry/src/lib.rs` -> **36** Orphaned Functions | **9** Duplicates
- `crates/tauri/src/lib.rs` -> **38** Orphaned Functions | **5** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/api/src/core.ts` -> **99.9218%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `9` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4040` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `crates/tauri-runtime-wry/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.553)
- **Top Global Matches:** file_cluster_5: 8.553, file_cluster_12: 9.397, file_cluster_0: 10.192
- **Magnitude:** 1912.38 | **LOC:** 5291 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **157**; blast radius 1.68; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.6%), Guard Balance (formerly Safety Score) (55.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.7%)
- **Documentation Coverage:** 93.0403% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_webview` **(Many-Argument Workhorses)** (Impact: 202.7)
  * `handle_user_message` **(Many-Argument Workhorses)** (Impact: 162.8)
  * `create_window` **(Many-Argument Workhorses)** (Impact: 90.4)
  * `handle_event_loop` **(Many-Argument Workhorses)** (Impact: 84.0)
  * `with_config` **(Defensive Guards)** (Impact: 30.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 114 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 436
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 310`, Structural Keywords (return/def/void/export) `structural_boundaries: 676`, Calls & Signatures With Arguments `args: 368`, Function Declarations `func_start: 262`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 106`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 208`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 98`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 114`, Documentation Blocks `doc: 34`, Locks & Synchronization `sync_locks: 72`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.68
  * `Betweenness (structural):` 0.006581 | `Closeness (structural):` 0.101833
  * `Imports (Out-Degree: 15):` dialog, monitor, undecorated_resizing, util, webview, window, CursorIcon::*, http::Request...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/tauri-utils/src/config.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.905)
- **Top Global Matches:** file_cluster_0: 7.905, file_cluster_5: 9.501, file_cluster_12: 9.602
- **Magnitude:** 964.02 | **LOC:** 4454 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **38**; blast radius 22.07; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (92.6%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.7%), Guard Balance (formerly Safety Score) (46.4%)
- **Documentation Coverage:** 75.1515% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_configured_headers` **(Defensive Guards)** (Impact: 29.4)
    * *Intent:* /// Add the headers defined in the tauri configuration file to http responses /// /// this is a util...
  * `visit_str` **(Defensive Guards)** (Impact: 20.8)
  * `deserialize` **(Defensive Guards)** (Impact: 19.6)
  * `fmt` **(Generic / Templated Code)** (Impact: 11.3)
  * `fmt` **(Compute Cores)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 546`, Calls & Signatures With Arguments `args: 152`, Function Declarations `func_start: 134`, Class / Struct Declarations `class_start: 66`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 358`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 1311`, Test Assertions `test: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.07
  * `Betweenness (structural):` 0.004302 | `Closeness (structural):` 0.145778
  * `Imports (Out-Degree: 6):` parse, crate::TitleBarStyle, crate::WindowEffect, crate::WindowEffectState, crate::acl::capability::Capability, crate::literal_struct, crate::tokens::*, http::response::Builder...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `crates/tauri/src/webview/webview_window.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.241)
- **Top Global Matches:** file_cluster_0: 7.241, file_cluster_13: 9.706, file_cluster_15: 10.698
- **Magnitude:** 831.2 | **LOC:** 2649 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **58**; blast radius 2.585; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (94.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (78.2%), Connectivity (formerly Api Exposure) (76.4%)
- **Documentation Coverage:** 4.3902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `window_features` **(Many-Argument Workhorses)** (Impact: 7.6)
    * *Intent:* /// Set the window features. /// Useful if you need to share the same window features, for instance ...
  * `transient_for` **(Generic / Templated Code)** (Impact: 4.0)
    * *Intent:* /// Sets the window to be created transient for parent. /// /// See <https://docs.gtk.org/gtk3/metho...
  * `from_config` **(Generic / Templated Code)** (Impact: 3.8)
    * *Intent:* /// async fn open_window_multiple(app: tauri::AppHandle) { /// let mut conf = app.config().app.windo...
  * `icon` **(Generic / Templated Code)** (Impact: 3.7)
    * *Intent:* /// Sets the window icon.
  * `parent` **(Generic / Templated Code)** (Impact: 3.7)
    * *Intent:* /// Sets a parent to the window to be created. /// /// ## Platform-specific /// /// - **Windows**: T...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 214`, Function Declarations `func_start: 208`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 95`
* *Architecture:* Public / Exported Surface `api: 208`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1234`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.585
  * `Betweenness (structural):` 0.000606 | `Closeness (structural):` 0.106141
  * `Imports (Out-Degree: 19):` crate::AppHandle, crate::Emitter, crate::Event, crate::EventId, crate::EventName, crate::Listener, crate::Manager, crate::ResourceTable...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `crates/tauri/src/window/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.379)
- **Top Global Matches:** file_cluster_0: 8.379, file_cluster_13: 10.413, file_cluster_5: 10.551
- **Magnitude:** 817.12 | **LOC:** 2471 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **66**; blast radius 6.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (54.3%), Guard Balance (formerly Safety Score) (49.0%)
- **Documentation Coverage:** 6.8047% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_internal` **(Defensive Guards)** (Impact: 30.9)
    * *Intent:* /// Creates a new window with an optional webview.
  * `set_menu` **(Defensive Guards)** (Impact: 10.6)
    * *Intent:* /// Sets the window menu and returns the previous one. /// /// ## Platform-specific: /// /// - **mac...
  * `remove_menu` **(Defensive Guards)** (Impact: 8.7)
    * *Intent:* /// Removes the window menu and returns it. /// /// ## Platform-specific: /// /// - **macOS:** Unsup...
  * `is_menu_visible` **(Defensive Guards)** (Impact: 8.5)
    * *Intent:* /// Shows the window menu.
  * `hide_menu` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* /// Hides the window menu.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 230`, Function Declarations `func_start: 188`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 77`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 104`
* *Architecture:* Public / Exported Surface `api: 191`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 526`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.971
  * `Betweenness (structural):` 0.003313 | `Closeness (structural):` 0.109618
  * `Imports (Out-Degree: 21):` plugin, crate::CursorIcon, crate::Emitter, crate::EventLoopMessage, crate::EventName, crate::Listener, crate::Manager, crate::ResourceTable...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `crates/tauri-cli/src/interface/rust.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.128)
- **Top Global Matches:** file_cluster_4: 9.128, file_cluster_5: 10.775, file_cluster_12: 11.389
- **Magnitude:** 785.98 | **LOC:** 1895 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 41.7%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **65**; blast radius 3.314; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (88.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (68.6%), Connectivity (formerly Api Exposure) (60.8%)
- **Documentation Coverage:** 80.5195% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tauri_config_to_bundle_settings` **(Many-Argument Workhorses)** (Impact: 110.2)
  * `run_dev_watcher` **(Many-Argument Workhorses)** (Impact: 54.8)
  * `get_bundle_settings` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `get_binaries` **(Many-Argument Workhorses)** (Impact: 36.5)
  * `dev_options` **(Many-Argument Workhorses)** (Impact: 29.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 42 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 125`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 48`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 73`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 41`, Test Assertions `test: 20`, Locks & Synchronization `sync_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.314
  * `Betweenness (structural):` 0.002702 | `Closeness (structural):` 0.027723
  * `Imports (Out-Degree: 15):` cargo_config, desktop, installation, manifest, cargo_config::Config, crate::ConfigValue, crate::error::Context, crate::error::Error...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `crates/tauri/src/app.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.767)
- **Top Global Matches:** file_cluster_5: 7.767, file_cluster_0: 9.207, file_cluster_12: 9.67
- **Magnitude:** 785.26 | **LOC:** 2606 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **62** in-repo importer(s); it depends on **82**; blast radius 21.527; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (93.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.1%), Debt Markers (formerly Tech Debt) (63.3%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 57.0)
    * *Intent:* /// Builds the application.
  * `on_event_loop_event` **(Many-Argument Workhorses)** (Impact: 29.8)
  * `register_core_plugins` **(Compute Cores)** (Impact: 15.0)
  * `set_menu` **(Compute Cores)** (Impact: 13.8)
    * *Intent:* /// Sets the app-wide menu and returns the previous one. /// /// If a window was not created with an...
  * `remove_data_store` **(Defensive Guards)** (Impact: 11.3)
    * *Intent:* /// Deletes a Data Store of this app /// /// Needs to be called from Main Thread
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Async & Concurrency (weighted view):* 141
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 117`, Async & Concurrency `concurrency: 61`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 844`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 34`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.527
  * `Betweenness (structural):` 0.010241 | `Closeness (structural):` 0.118491
  * `Imports (Out-Degree: 32):` plugin, crate::ActivationPolicy, crate::Context, crate::DeviceEventFilter, crate::Emitter, crate::Event, crate::EventLoopMessage, crate::EventName...
  * `Imported By (In-Degree: 62):` (Excluded from Brief to save tokens)

### `crates/tauri-utils/src/config_v1/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.583)
- **Top Global Matches:** file_cluster_0: 6.583, file_cluster_13: 9.544, file_cluster_15: 10.051
- **Magnitude:** 768.92 | **LOC:** 3166 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **20**; blast radius 3.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.5%), Debt Markers (formerly Tech Debt) (31.9%), Mutation Surface (formerly State Flux) (25.8%)
- **Documentation Coverage:** 75.5319% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_str` **(Defensive Guards)** (Impact: 20.7)
  * `deserialize` **(Defensive Guards)** (Impact: 19.5)
  * `fmt` **(Generic / Templated Code)** (Impact: 11.3)
  * `merge` **(State Mutators)** (Impact: 7.5)
  * `deserialize` **(Generic / Templated Code)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 264`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 335`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 853`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.742
  * `Betweenness (structural):` 0.000841 | `Closeness (structural):` 0.112604
  * `Imports (Out-Degree: 3):` parse, schemars::schema::Metadata, schemars::schema::Schema, self::*, semver::Version, serde::Deserialize, serde::Serialize, serde::Serializer...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `crates/tauri/src/test/mock_runtime.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.218)
- **Top Global Matches:** file_cluster_0: 9.218, file_cluster_5: 11.299, file_cluster_13: 11.41
- **Magnitude:** 656.24 | **LOC:** 1387 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **49**; blast radius 0.854; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (75.6%), Guard Balance (formerly Safety Score) (59.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.0%), Complexity Load (formerly Cognitive Load) (6.5%)
- **Documentation Coverage:** 98.1073% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 25.9)
  * `create_window` **(Generic / Templated Code)** (Impact: 8.2)
    * *Intent:* /// Create a new webview window.
  * `create_window` **(Generic / Templated Code)** (Impact: 8.2)
  * `create_window` **(Generic / Templated Code)** (Impact: 8.2)
  * `send_message` **(State Mutators)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 209`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 19`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 23`
* *Architecture:* Public / Exported Surface `api: 121`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.854
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.081799
  * `Imports (Out-Degree: 7):` std::cell::RefCell, std::collections::HashMap, std::fmt, std::sync::Arc, std::sync::Mutex, std::sync::atomic::AtomicBool, std::sync::atomic::AtomicU32, std::sync::atomic::Ordering...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/tauri/src/webview/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.785)
- **Top Global Matches:** file_cluster_0: 7.785, file_cluster_5: 8.788, file_cluster_12: 9.289
- **Magnitude:** 618.36 | **LOC:** 2342 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **86**; blast radius 6.608; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.0%), Guard Balance (formerly Safety Score) (49.1%)
- **Documentation Coverage:** 8.4656% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on_message` **(Many-Argument Workhorses)** (Impact: 44.5)
    * *Intent:* /// Handles this window receiving an [`InvokeRequest`].
  * `into_pending_webview` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `resolve_command_scope` **(Many-Argument Workhorses)** (Impact: 17.9)
    * *Intent:* /// use tauri::Manager; /// /// #[derive(Debug, serde::Deserialize)] /// struct ScopeType { /// some...
  * `is_local_url` **(Compute Cores)** (Impact: 10.8)
  * `from_config` **(Callbacks & Closures)** (Impact: 10.3)
    * *Intent:* /// Initializes a webview builder from a [`WindowConfig`] from tauri.conf.json. /// Keep in mind tha...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 48`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* Public / Exported Surface `api: 140`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 533`, Test Assertions `test: 4`, Locks & Synchronization `sync_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.608
  * `Betweenness (structural):` 0.001868 | `Closeness (structural):` 0.111003
  * `Imports (Out-Degree: 23):` plugin, webview_window, cookie, crate::AppHandle, crate::Emitter, crate::Event, crate::EventId, crate::EventLoopMessage...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `packages/api/src/window.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.131)
- **Top Global Matches:** file_cluster_0: 7.131, file_cluster_15: 8.149, file_cluster_11: 8.359
- **Magnitude:** 586.18 | **LOC:** 2673 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 1.565; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.3%), Guard Balance (formerly Safety Score) (49.1%)
- **Documentation Coverage:** 3.4091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitTo` **(Generic / Templated Code)** (Impact: 10.9)
    * *Intent:* /** * * @example * ```typescript * import { getCurrentWindow } from '@tauri-apps/api/window'; * awai...
  * `setSizeConstraints` **(Defensive Guards)** (Impact: 10.7)
    * *Intent:* /** * Sets the window inner size constraints. * @example * ```typescript * import { getCurrentWindow...
  * `constructor` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* * ```typescript * import { Window } from '@tauri-apps/api/window'; * const appWindow = new Window('m...
  * `emit` **(Generic / Templated Code)** (Impact: 9.4)
    * *Intent:* /** * @example * ```typescript * import { getCurrentWindow } from '@tauri-apps/api/window'; * await ...
  * `_handleTauriEvent` **(Generic / Templated Code)** (Impact: 7.6)
    * *Intent:* /** @ignore */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 217
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 84`, Async & Concurrency `concurrency: 197`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 209`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.565
  * `Betweenness (structural):` 0.00012 | `Closeness (structural):` 0.010179
  * `Imports (Out-Degree: 6):` core, dpi, event, image, webview, webviewWindow
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `crates/tauri-cli/src/migrate/migrations/v1/config.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.553)
- **Top Global Matches:** file_cluster_4: 9.553, file_cluster_6: 10.093, file_cluster_12: 13.988
- **Magnitude:** 532.3 | **LOC:** 1257 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.782; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.1%), Connectivity (formerly Api Exposure) (53.5%), Complexity Load (formerly Cognitive Load) (33.7%), Test Surface (formerly Verification) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_bundle` **(Defensive Guards)** (Impact: 54.8)
  * `allowlist_to_permissions` **(Compute Cores)** (Impact: 37.8)
  * `migrate_config` **(Defensive Guards)** (Impact: 30.8)
  * `process_security` **(Defensive Guards)** (Impact: 20.9)
  * `migrate` **(Compute Cores)** (Impact: 19.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 74 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 84`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 17`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Test Assertions `test: 62`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.782
  * `Betweenness (structural):` 8.3e-05 | `Closeness (structural):` 0.01556
  * `Imports (Out-Degree: 6):` crate::ErrorExt, crate::Result, crate::error::Context, serde_json::Map, serde_json::Value, std::collections::BTreeMap, std::collections::HashSet, std::fs...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/tauri-cli/src/icon.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.882)
- **Top Global Matches:** file_cluster_6: 6.882, file_cluster_4: 11.769, file_cluster_8: 14.806
- **Magnitude:** 460.68 | **LOC:** 987 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **35**; blast radius 0.761; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.9%), Mutation Surface (formerly State Flux) (51.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `android` **(Many-Argument Workhorses)** (Impact: 108.2)
  * `apply_round_mask` **(Many-Argument Workhorses)** (Impact: 51.9)
  * `png` **(Many-Argument Workhorses)** (Impact: 38.4)
    * *Intent:* // Generate .png files in 32x32, 64x64, 128x128, 256x256, 512x512 (icon.png) // Main target: Linux
  * `command` **(Defensive Guards)** (Impact: 30.0)
  * `ico` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* // Generate .ico file with layers for the most common sizes. // Main target: Windows
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.761
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.024609
  * `Imports (Out-Degree: 2):` clap::Parser, crate::Result, crate::error::Context, crate::error::Error, crate::error::ErrorExt, icns::IconFamily, icns::IconType, image::DynamicImage...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/tauri/src/menu/plugin.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.874)
- **Top Global Matches:** file_cluster_0: 7.874, file_cluster_9: 9.782, file_cluster_5: 9.836
- **Magnitude:** 458.48 | **LOC:** 927 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **23**; blast radius 0.886; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (67.8%), Connectivity (formerly Api Exposure) (59.9%), Guard Balance (formerly Safety Score) (50.2%), Complexity Load (formerly Cognitive Load) (15.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `insert` **(Generic / Templated Code)** (Impact: 21.0)
  * `popup` **(Generic / Templated Code)** (Impact: 20.0)
  * `create_item` **(Defensive Guards)** (Impact: 19.8)
  * `create_item` **(Defensive Guards)** (Impact: 19.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Locks & Synchronization `sync_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.886
  * `Betweenness (structural):` 0.000196 | `Closeness (structural):` 0.081231
  * `Imports (Out-Degree: 22):` crate::Manager, crate::ResourceTable, crate::RunEvent, crate::Runtime, crate::State, crate::Webview, crate::Window, crate::command...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/tauri/src/ipc/authority.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.115)
- **Top Global Matches:** file_cluster_5: 7.115, file_cluster_12: 8.489, file_cluster_0: 10.178
- **Magnitude:** 440.5 | **LOC:** 1194 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **27**; blast radius 6.047; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (62.8%), Guard Balance (formerly Safety Score) (53.6%), Connectivity (formerly Api Exposure) (46.7%)
- **Documentation Coverage:** 48.2759% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_access_message` **(Many-Argument Workhorses)** (Impact: 129.5)
  * `has_permissions_allowing_command` **(Defensive Guards)** (Impact: 23.2)
  * `resolve_access` **(Many-Argument Workhorses)** (Impact: 18.8)
    * *Intent:* /// Checks if the given IPC execution is allowed and returns the [`ResolvedCommand`] if it is.
  * `add_capability_inner` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `get_global_scope_typed` **(Stateful Encapsulated Methods)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 20 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 28`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 133`, Test Assertions `test: 21`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.047
  * `Betweenness (structural):` 0.001121 | `Closeness (structural):` 0.103789
  * `Imports (Out-Degree: 15):` crate::AppHandle, crate::Manager, crate::Runtime, crate::StateManager, crate::Webview, crate::ipc::InvokeError, crate::ipc::Origin, crate::sealed::ManagerBase...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `crates/tauri/src/manager/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.365)
- **Top Global Matches:** file_cluster_5: 6.365, file_cluster_12: 8.121, file_cluster_0: 8.966
- **Magnitude:** 380.38 | **LOC:** 1029 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **64**; blast radius 3.478; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.4%), Mutation Surface (formerly State Flux) (54.3%), Debt Markers (formerly Tech Debt) (49.4%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_asset` **(Many-Argument Workhorses)** (Impact: 22.1)
    * *Intent:* // TODO: Change to return `crate::Result` here in v3
  * `emit_to` **(Many-Argument Workhorses)** (Impact: 18.2)
  * `emit_filter` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `emit` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `set_csp` **(Many-Argument Workhorses)** (Impact: 12.5)
    * *Intent:* /// Sets the CSP value to the asset HTML if needed (on Linux). /// Returns the CSP string for access...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 28`, Test Assertions `test: 15`, Locks & Synchronization `sync_locks: 16`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.478
  * `Betweenness (structural):` 0.002195 | `Closeness (structural):` 0.107934
  * `Imports (Out-Degree: 25):` menu, tray, webview, window, crate::App, crate::Assets, crate::Context, crate::DebugAppIcon...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `crates/tauri-runtime/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.822)
- **Top Global Matches:** file_cluster_0: 6.822, file_cluster_13: 9.917, file_cluster_15: 11.725
- **Magnitude:** 331.44 | **LOC:** 994 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **34**; blast radius 4.931; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (92.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (43.2%)
- **Documentation Coverage:** 2.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_class` **(Generic / Templated Code)** (Impact: 2.6)
    * *Intent:* /// Finds an Android class in the project scope.
  * `remove_data_store` **(Generic / Templated Code)** (Impact: 2.4)
  * `new_any_thread` **(State Mutators)** (Impact: 2.4)
    * *Intent:* /// Creates a new webview runtime on any thread.
  * `create_window` **(Generic / Templated Code)** (Impact: 2.2)
    * *Intent:* /// Create a new window.
  * `create_webview` **(Generic / Templated Code)** (Impact: 2.2)
    * *Intent:* /// Create a new webview.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 150`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 27`, Unreferenced Definitions `unreferenced_by_name: 94`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 352`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.931
  * `Betweenness (structural):` 0.000636 | `Closeness (structural):` 0.112785
  * `Imports (Out-Degree: 6):` dpi, monitor, webview, window, cookie::Cookie, dpi::PhysicalPosition, dpi::PhysicalSize, dpi::Position...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `crates/tauri/src/manager/webview.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.976)
- **Top Global Matches:** file_cluster_6: 9.976, file_cluster_4: 10.526, file_cluster_5: 14.583
- **Magnitude:** 328.34 | **LOC:** 740 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **42**; blast radius 1.573; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (67.4%), Guard Balance (formerly Safety Score) (55.3%), Connectivity (formerly Api Exposure) (44.0%)
- **Documentation Coverage:** 78.2609% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_webview` **(Many-Argument Workhorses)** (Impact: 89.4)
  * `prepare_pending_webview` **(Many-Argument Workhorses)** (Impact: 82.4)
  * `on_webview_event` **(Compute Cores)** (Impact: 19.3)
  * `initialization_script` **(Generic / Templated Code)** (Impact: 17.5)
  * `attach_webview` **(Many-Argument Workhorses)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 24`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 10`, Test Assertions `test: 6`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.000466 | `Closeness (structural):` 0.088273
  * `Imports (Out-Degree: 19):` crate::EventLoopMessage, crate::EventTarget, crate::Manager, crate::Runtime, crate::Scopes, crate::UriSchemeContext, crate::Webview, crate::Window...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `crates/tauri/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.254)
- **Top Global Matches:** file_cluster_0: 7.254, file_cluster_5: 7.576, file_cluster_12: 9.877
- **Magnitude:** 321.54 | **LOC:** 1255 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **62** in-repo importer(s); it depends on **124**; blast radius 31.656; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (82.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (46.6%)
- **Documentation Coverage:** 28.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_webview_window` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* /// Fetch a single webview window from the manager.
  * `encode` **(Type Conversions)** (Impact: 5.1)
    * *Intent:* /// Encode bytes with [Z85]. /// /// # Panics /// /// Will panic if the input bytes are not a multip...
  * `webview_windows` **(Generic / Templated Code)** (Impact: 5.0)
    * *Intent:* /// Fetch all managed webview windows.
  * `emit_to` **(Generic / Templated Code)** (Impact: 4.9)
    * *Intent:* /// for i in 1..100 { /// std::thread::sleep(std::time::Duration::from_millis(150)); /// // emit a d...
  * `emit_str_to` **(Generic / Templated Code)** (Impact: 4.9)
    * *Intent:* /// Similar to [`Emitter::emit_to`] but the payload is json serialized.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 84`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 444`, Test Assertions `test: 10`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.656
  * `Betweenness (structural):` 0.032784 | `Closeness (structural):` 0.147926
  * `Imports (Out-Degree: 33):` app, async_runtime, error, event, image, ios, ipc, manager...
  * `Imported By (In-Degree: 62):` (Excluded from Brief to save tokens)

### `crates/tauri-cli/src/mobile/ios/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.775)
- **Top Global Matches:** file_cluster_6: 7.775, file_cluster_4: 10.976, file_cluster_8: 16.723
- **Magnitude:** 309.8 | **LOC:** 699 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **52**; blast radius 1.334; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.8%), Mutation Surface (formerly State Flux) (31.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_config` **(Many-Argument Workhorses)** (Impact: 74.2)
  * `synchronize_project_config` **(Many-Argument Workhorses)** (Impact: 71.2)
  * `simulator_prompt` **(Defensive Guards)** (Impact: 25.4)
  * `connected_device_prompt` **(Defensive Guards)** (Impact: 21.4)
  * `inject_resources` **(Defensive Guards)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 16`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.334
  * `Betweenness (structural):` 0.001373 | `Closeness (structural):` 0.020162
  * `Imports (Out-Degree: 18):` build, dev, project, run, xcode_script, cargo_mobile2::apple::config::Config, cargo_mobile2::apple::config::Metadata, cargo_mobile2::apple::config::Platform...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `crates/tauri-cli/src/mobile/android/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.068)
- **Top Global Matches:** file_cluster_4: 8.068, file_cluster_12: 9.735, file_cluster_9: 10.444
- **Magnitude:** 290.38 | **LOC:** 679 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **53**; blast radius 1.49; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.2%), Mutation Surface (formerly State Flux) (41.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_tauri_properties` **(Defensive Guards)** (Impact: 33.1)
  * `ensure_sdk` **(Compute Cores)** (Impact: 33.0)
  * `ensure_ndk` **(Defensive Guards)** (Impact: 25.4)
  * `adb_device_prompt` **(Defensive Guards)** (Impact: 21.3)
  * `emulator_prompt` **(Defensive Guards)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.49
  * `Betweenness (structural):` 0.000599 | `Closeness (structural):` 0.020041
  * `Imports (Out-Degree: 14):` android_studio_script, build, dev, project, run, cargo_mobile2::android::adb, cargo_mobile2::android::config::Config, cargo_mobile2::android::config::Metadata...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `examples/drag/index.html` (HTML | Tier 1)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.451)
- **Top Global Matches:** file_cluster_13: 4.451, file_cluster_2: 5.78, file_cluster_17: 6.366
- **Magnitude:** 290.36 | **LOC:** 419 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.0%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/tauri-runtime/src/webview.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.581)
- **Top Global Matches:** file_cluster_0: 6.581, file_cluster_13: 8.838, file_cluster_15: 10.641
- **Magnitude:** 289.54 | **LOC:** 815 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **19**; blast radius 3.532; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (90.5%), Connectivity (formerly Api Exposure) (89.6%), Mutation Surface (formerly State Flux) (88.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 13.0435% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from` **(Defensive Guards)** (Impact: 16.9)
  * `new` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /// Create a new [`PendingWebview`] with a label from the given [`WebviewAttributes`].
  * `new` **(State Mutators)** (Impact: 2.5)
  * `new` **(State Mutators)** (Impact: 2.4)
    * *Intent:* /// Initializes the default attributes for a webview.
  * `on_webview_created` **(Generic / Templated Code)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 106`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 230`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.532
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.09173
  * `Imports (Out-Degree: 4):` crate::Rect, crate::Runtime, crate::UserEvent, crate::window::WindowId, crate::window::is_label_valid, http::Request, std::borrow::Cow, std::collections::HashMap...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `crates/tauri-build/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.564)
- **Top Global Matches:** file_cluster_4: 9.564, file_cluster_5: 10.327, file_cluster_12: 10.737
- **Magnitude:** 284.46 | **LOC:** 701 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **26**; blast radius 6.052; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.1%), Mutation Surface (formerly State Flux) (28.7%)
- **Documentation Coverage:** 26.3158% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_build` **(Defensive Guards)** (Impact: 85.8)
    * *Intent:* /// Same as [`build()`], but takes an extra configuration argument, and does not panic.
  * `copy_frameworks` **(Compute Cores)** (Impact: 40.1)
    * *Intent:* // Copies the macOS application bundle frameworks to the target folder
  * `copy_dir` **(Compute Cores)** (Impact: 27.0)
  * `copy_binaries` **(Many-Argument Workhorses)** (Impact: 14.9)
  * `copy_resources` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* /// Copies resources to a path.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 19`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 130`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.052
  * `Betweenness (structural):` 0.002698 | `Closeness (structural):` 0.016682
  * `Imports (Out-Degree: 12):` acl, codegen, manifest, mobile, static_vcruntime, acl::AppManifest, acl::DefaultPermissionRule, acl::InlinedPlugin...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `crates/tauri-cli/src/mobile/ios/build.rs` (RUST | Tier 1)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.365)
- **Top Global Matches:** file_cluster_8: 9.365, file_cluster_6: 10.712, file_cluster_4: 18.381
- **Magnitude:** 283.76 | **LOC:** 560 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **51**; blast radius 0.742; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.6%), Connectivity (formerly Api Exposure) (66.8%), Guard Balance (formerly Safety Score) (53.3%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_build` **(Many-Argument Workhorses)** (Impact: 108.3)
  * `run` **(Many-Argument Workhorses)** (Impact: 84.8)
  * `fmt` **(Generic / Templated Code)** (Impact: 3.8)
  * `pre_xcode_15_4_name` **(State Mutators)** (Impact: 3.2)
    * *Intent:* /// Xcode 15.4 deprecated these names (in this case we should use the Display impl).
  * `from_str` **(Generic / Templated Code)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 20`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.742
  * `Betweenness (structural):` 0.000153 | `Closeness (structural):` 0.015842
  * `Imports (Out-Degree: 16):` cargo_mobile2::apple::config::Config, cargo_mobile2::apple::target::ArchiveConfig, cargo_mobile2::apple::target::BuildConfig, cargo_mobile2::apple::target::ExportConfig, cargo_mobile2::apple::target::Target, cargo_mobile2::env::Env, cargo_mobile2::opts::NoiseLevel, cargo_mobile2::opts::Profile...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/tauri/src/plugin.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.658)
- **Top Global Matches:** file_cluster_0: 6.658, file_cluster_5: 10.129, file_cluster_10: 11.096
- **Magnitude:** 279.68 | **LOC:** 1062 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **32**; blast radius 8.162; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (66.0%), Guard Balance (formerly Safety Score) (43.4%), Debt Markers (formerly Tech Debt) (29.7%)
- **Documentation Coverage:** 25.2874% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialize` **(Many-Argument Workhorses)** (Impact: 11.6)
  * `on_navigation` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `extend_api` **(Stateful Encapsulated Methods)** (Impact: 6.5)
    * *Intent:* /// Runs the plugin `extend_api` hook if it exists. Returns whether the invoke message was handled o...
  * `deserialize` **(Generic / Templated Code)** (Impact: 4.9)
  * `fmt` **(Generic / Templated Code)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Async & Concurrency (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 434`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.162
  * `Betweenness (structural):` 0.000789 | `Closeness (structural):` 0.109107
  * `Imports (Out-Degree: 12):` mobile, crate::AppHandle, crate::Error, crate::RunEvent, crate::Runtime, crate::UriSchemeContext, crate::Webview, crate::Window...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `crates/tauri/src/event/plugin.rs` (RUST) | Magnitude: 19.46 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Generics & Type Parameters (generics: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Decorators, Annotations & Attributes (decorators: 8)
- `bench/src/utils.rs` (RUST) | Magnitude: 109.66 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Branches & Conditionals (branch: 30), Public / Exported Surface (api: 27)
- `crates/tauri/mobile/ios-api/Sources/Tauri/Plugin/Plugin.swift` (SWIFT) | Magnitude: 54.32 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Public / Exported Surface (api: 13), Variable Declarations (core_var_decl: 11)
- `crates/tauri-cli/src/migrate/migrations/v1/frontend/partial_loader/svelte.rs` (RUST) | Magnitude: 24.6 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18)
- `crates/tauri/src/tray/mod.rs` (RUST) | Magnitude: 186.48 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 400), Documentation Blocks (doc: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Generics & Type Parameters (generics: 59)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `crates/tauri/scripts/pattern.js` (JAVASCRIPT) | Magnitude: 5.08 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/api/src/tray.ts` (TYPESCRIPT) | Magnitude: 139.56 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Documentation Blocks (doc: 33), Async & Concurrency (concurrency: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `crates/tauri-cli/src/helpers/mod.rs` (RUST) | Magnitude: 81.42 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Public / Exported Surface (api: 20), Branches & Conditionals (branch: 14)
- `crates/tauri/mobile/android/src/main/java/app/tauri/plugin/InvalidPluginMethodException.kt` (KOTLIN) | Magnitude: 5.92 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3), Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `crates/tauri/mobile/android/src/main/java/app/tauri/plugin/Channel.kt` (KOTLIN) | Magnitude: 15.58 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 4), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `crates/tauri/src/pattern.rs` (RUST) | Magnitude: 23.3 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Documentation Blocks (doc: 17), Decorators, Annotations & Attributes (decorators: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/api/src/index.ts` (TYPESCRIPT) | Magnitude: 16.52 | Delta: **0.178** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 12), Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `crates/tauri/mobile/ios-api/Sources/Tauri/UiUtils.swift` (SWIFT) | Magnitude: 6.0 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 3), UI Components (ui_framework: 3), Public / Exported Surface (api: 2)
- `examples/file-associations/index.html` (HTML) | Magnitude: 25.98 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Variable Declarations (core_var_decl: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), snake_case Names (design_snake_case: 4)
- `crates/tauri-runtime-wry/src/monitor/macos.rs` (RUST) | Magnitude: 8.0 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `packages/api/src/menu.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 6), Imports & Includes (import: 6), Documentation Blocks (doc: 1)
- `crates/tauri-cli/templates/plugin/build.rs` (RUST) | Magnitude: 2.44 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `crates/tauri-cli/src/bundle.rs` (RUST) | Magnitude: 137.5 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 224), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 42), Variable Declarations (core_var_decl: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `examples/multiwindow/main.rs` (RUST) | Magnitude: 5.84 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), UI Components (ui_framework: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3)
- `examples/multiwebview/main.rs` (RUST) | Magnitude: 9.7 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `crates/tauri-cli/src/signer/sign.rs` (RUST) | Magnitude: 35.0 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 9), Variable Declarations (core_var_decl: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `crates/tauri/src/webview/mod.rs` -> Churn: **61.99%** | Cog Load: 6.1317% | Debt: 98.3465%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `crates/tauri/src/manager/mod.rs` -> **Tony** (100.0% isolated ownership) | Magnitude: 380.38
- `crates/tauri/src/lib.rs` -> **Lucas Fernandes Nogueira** (100.0% isolated ownership) | Magnitude: 321.54
- `crates/tauri-cli/src/mobile/ios/mod.rs` -> **sftse** (100.0% isolated ownership) | Magnitude: 309.8
- `crates/tauri-cli/src/mobile/android/mod.rs` -> **sftse** (100.0% isolated ownership) | Magnitude: 290.38
- `examples/drag/index.html` -> **Amr Bashir** (100.0% isolated ownership) | Magnitude: 290.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `crates/tauri/src/path/mod.rs` -> **Severity: 2.184** (Bridge: 0.0252 * Flux: 86.6316%)
- `crates/tauri-runtime-wry/src/lib.rs` -> **Severity: 0.524** (Bridge: 0.0066 * Flux: 79.5625%)
- `crates/tauri/src/lib.rs` -> **Severity: 0.494** (Bridge: 0.0328 * Flux: 15.0534%)
- `crates/tauri-cli/src/helpers/mod.rs` -> **Severity: 0.44** (Bridge: 0.0044 * Flux: 100.0%)
- `crates/tauri-cli/src/lib.rs` -> **Severity: 0.389** (Bridge: 0.0077 * Flux: 50.7734%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `crates/tauri/src/path/mod.rs` -> **Severity: 8.205** (Embedded: 0.1649 * Error Risk: 49.7436%)
- `crates/tauri-utils/src/plugin.rs` -> **Severity: 7.353** (Embedded: 0.1065 * Error Risk: 69.0625%)
- `crates/tauri-utils/src/assets.rs` -> **Severity: 7.298** (Embedded: 0.1371 * Error Risk: 53.2484%)
- `crates/tauri/src/plugin/mobile.rs` -> **Severity: 7.201** (Embedded: 0.1029 * Error Risk: 70.0%)
- `crates/tauri-utils/src/acl/mod.rs` -> **Severity: 7.001** (Embedded: 0.1193 * Error Risk: 58.6885%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `crates/tauri-cli/src/error.rs` -> **Severity: 2156.963** (Blast Radius: 24.651 * Doc Risk: 87.5%)
- `crates/tauri-utils/src/config.rs` -> **Severity: 1658.594** (Blast Radius: 22.07 * Doc Risk: 75.1515%)
- `crates/tauri-macos-sign/src/lib.rs` -> **Severity: 980.7** (Blast Radius: 9.807 * Doc Risk: 100.0%)
- `crates/tauri/src/path/mod.rs` -> **Severity: 901.858** (Blast Radius: 24.479 * Doc Risk: 36.8421%)
- `crates/tauri/src/lib.rs` -> **Severity: 886.368** (Blast Radius: 31.656 * Doc Risk: 28.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 156 literal sites + 6 sites through wrappers = 162

- `env_var` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `crates/tauri/build.rs`
- `set` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `crates/tauri/src/async_runtime.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 19378 call pairs -- scoped 21.5%, unique 0.1%, ambiguous 15.7%, external 62.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 17779 | 20.2% | 0.0% | 16.7% | 63.0% |
| typescript | 552 | 65.9% | 0.0% | 2.2% | 31.9% |
| kotlin | 424 | 33.5% | 2.6% | 4.0% | 59.9% |
| html | 283 | 6.0% | 3.9% | 0.0% | 90.1% |
| javascript | 190 | 12.6% | 0.0% | 4.7% | 82.6% |
| swift | 127 | 18.9% | 5.5% | 17.3% | 58.3% |
| ruby | 13 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 9 | 33.3% | 0.0% | 0.0% | 66.7% |
| objective-c | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 391 source files by call graph, 1 headers by include count, 273 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `crates/tauri-cli/src/acl/permission/add.rs` | 136 | 319 | 241 |
| `crates/tauri-cli/src/error.rs` | 69 | 153 | 372 |
| `crates/tauri-utils/src/acl/mod.rs` | 58 (+5 possible) | 87 | 71 |
| `crates/tauri/src/resources/mod.rs` | 55 (+3 possible) | 93 | 61 |
| `crates/tauri-utils/src/config.rs` | 54 (+46 possible) | 90 | 160 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| serde | 68 | 125 | 0 |
| clap | 36 | 66 | 0 |
| quote | 20 | 49 | 0 |
| proc_macro2 | 19 | 25 | 0 |
| url | 18 | 18 | 0 |
| cargo_mobile2 | 14 | 112 | 0 |
| serde_json | 14 | 17 | 0 |
| serialize_to_javascript | 14 | 28 | 0 |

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
