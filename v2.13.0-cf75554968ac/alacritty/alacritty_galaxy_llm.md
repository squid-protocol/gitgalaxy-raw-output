# ARCHITECTURAL_BRIEF: alacritty
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/alacritty/alacritty.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 263 analyzed artifact(s), 26153 LOC.
- **Load-bearing artifact:** `alacritty_terminal/src/index.rs` -- 22 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `alacritty/src/event.rs` -- pulls in 99 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `alacritty_terminal/src/term/mod.rs` at magnitude 1337.84 (structural weight, not risk).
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
| Total Artifacts | 338 |
| Analyzed Artifacts (Scanned) | 263 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 75 |
| Total LOC | 26153 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 77.8% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4371 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2316 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 26.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.0081 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JSON | 135 | 135 | 51.3% |
| RUST | 88 | 24789 | 33.5% |
| MARKDOWN | 9 | 0 | 3.4% |
| PLAINTEXT | 8 | 0 | 3.0% |
| XML | 8 | 0 | 3.0% |
| SHELL | 6 | 774 | 2.3% |
| GLSL | 6 | 267 | 2.3% |
| YAML | 2 | 117 | 0.8% |
| MAKEFILE | 1 | 71 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 263 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 62%, Large Core Modules (3) 15%, State Mutators Files 8%, Generic / Templated Code Files 5%, Declarative / Non-Code 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 201 | 76.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Minified & Vendor Opaque Mass | 45 | 17.1% |
| Static: Literature & Documentation | 17 | 6.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 75*

**Composition by Extension & Reason:**
- `.recording`: 45x Excluded (Unsupported Extension: '.recording')
- `.toml`: 5x Unsupported Format (.toml), 1x Excluded (Unsupported Extension: '.toml')
- `.scd`: 5x Excluded (Unsupported Extension: '.scd')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.yml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.manifest`: 1x Excluded (Unsupported Extension: '.manifest')
- `.rc`: 1x Excluded (Unsupported Extension: '.rc')
- `.wxs`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rtf`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 1x Excluded (ignored directory: docs)
- `.info`: 1x Excluded (Unsupported Extension: '.info')
- `.desktop`: 1x Excluded (Unsupported Extension: '.desktop')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 65.9 | 4.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.7 | 16.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 5.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 99.1 | 15.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 2.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 16.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.7 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 51.4 | 1.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 23.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 615 | 55 | 4 | `alacritty/src/renderer/text/builtin_font.rs` |
| cleanup | 15 | 6 | 0 | `alacritty/src/display/mod.rs` |
| guards | 510 | 72 | 6 | `alacritty_terminal/src/term/mod.rs` |
| danger | 328 | 45 | 4 | `alacritty_terminal/src/term/search.rs` |
| concurrency | 94 | 19 | 0 | `alacritty_terminal/src/tty/windows/blocking.rs` |
| connectivity | 1499 | 87 | 18 | `alacritty/src/event.rs` |
| io | 68 | 22 | 0 | `Makefile` |
| crypto | 0 | 0 | 0 | - |
| ipc | 8 | 5 | 0 | `.github/workflows/upload_asset.sh` |
| time | 36 | 13 | 0 | `alacritty/src/event.rs` |
| serialization | 24 | 7 | 0 | `alacritty_config_derive/tests/config.rs` |
| regex | 7 | 3 | 0 | `.github/workflows/upload_asset.sh` |
| events | 191 | 32 | 2 | `alacritty_terminal/src/term/mod.rs` |
| tests | 947 | 35 | 3 | `alacritty_terminal/src/grid/tests.rs` |
| docs | 2028 | 82 | 21 | `alacritty_terminal/src/term/mod.rs` |
| debt | 74 | 27 | 1 | `scripts/24-bit-color.sh` |
| mutation | 5100 | 93 | 51 | `alacritty_terminal/src/term/mod.rs` |
| dead_code | 161 | 21 | 0 | `alacritty_terminal/src/term/mod.rs` |
| credential | 4 | 4 | 0 | `extra/logo/alacritty-term+scanlines.svg` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 301 | 29 | 1 | `alacritty/src/renderer/text/builtin_font.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Makefile` (Hits: 10)
- `alacritty/src/polling/ipc.rs` (Hits: 8)
- `alacritty/src/logging.rs` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.rs** (`alacritty_terminal/src/index.rs`) — 22 inbound connections
2. **mod.rs** (`alacritty_terminal/src/term/mod.rs`) — 21 inbound connections
3. **ui_config.rs** (`alacritty/src/config/ui_config.rs`) — 20 inbound connections
4. **mod.rs** (`alacritty_terminal/src/grid/mod.rs`) — 20 inbound connections
5. **cell.rs** (`alacritty_terminal/src/term/cell.rs`) — 19 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **event.rs** (`alacritty/src/event.rs`) — 99 outbound dependencies
2. **mod.rs** (`alacritty/src/display/mod.rs`) — 93 outbound dependencies
3. **mod.rs** (`alacritty/src/input/mod.rs`) — 75 outbound dependencies
4. **mod.rs** (`alacritty_terminal/src/term/mod.rs`) — 61 outbound dependencies
5. **ui_config.rs** (`alacritty/src/config/ui_config.rs`) — 52 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_alacritty` **(Many-Argument Workhorses)** (@ `extra/completions/alacritty.bash`) -> Impact: **194.2** | LOC: 525
- `box_drawing` **(Many-Argument Workhorses)** (@ `alacritty/src/renderer/text/builtin_font.rs`) -> Impact: **113.5** | LOC: 549
- `draw` **(Many-Argument Workhorses)** (@ `alacritty/src/display/mod.rs`) -> Impact: **98.3** | LOC: 273
  * *Intent:* /// Draw the screen. /// /// A reference to Term whose state is being drawn must be provided. /// /// This call may block if vsync is enabled.
- `regex_search_internal` **(Many-Argument Workhorses)** (@ `alacritty_terminal/src/term/search.rs`) -> Impact: **97.4** | LOC: 160
  * *Intent:* /// Find the next regex match. /// /// To automatically log regex complexity errors, use [`Self::regex_search`] instead.
- `shrink_columns` **(Many-Argument Workhorses)** (@ `alacritty_terminal/src/grid/resize.rs`) -> Impact: **87.2** | LOC: 144
  * *Intent:* /// Shrink number of columns in each row, reflowing if necessary.
- `user_event` **(Many-Argument Workhorses)** (@ `alacritty/src/event.rs`) -> Impact: **81.0** | LOC: 180
- `grow_columns` **(Many-Argument Workhorses)** (@ `alacritty_terminal/src/grid/resize.rs`) -> Impact: **71.1** | LOC: 142
  * *Intent:* /// Grow number of columns in each row, reflowing if necessary.
- `scroll_terminal` **(Many-Argument Workhorses)** (@ `alacritty/src/input/mod.rs`) -> Impact: **68.3** | LOC: 69
- `visit_map` **(Many-Argument Workhorses)** (@ `alacritty/src/config/bindings.rs`) -> Impact: **68.1** | LOC: 149
- `deserialize` **(Generic / Templated Code)** (@ `alacritty/src/config/bindings.rs`) -> Impact: **65.8** | LOC: 212

*Function archetypes referenced above:*
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `alacritty_terminal/src/term` | 4 | 2034.82 | 13.46% | 13.78% |
| `alacritty/src` | 11 | 1918.96 | 10.14% | 6.68% |
| `alacritty/src/display` | 9 | 1866.4 | 15.3% | 4.39% |
| `alacritty/src/config` | 16 | 1378.24 | 4.34% | 1.66% |
| `alacritty_terminal/src` | 8 | 1211.24 | 11.26% | 5.1% |
| `alacritty_terminal/src/grid` | 5 | 999.6 | 20.86% | 14.7% |
| `alacritty/src/input` | 2 | 976.76 | 10.72% | 6.66% |
| `alacritty/src/renderer/text` | 6 | 922.54 | 9.65% | 11.46% |
| `extra/completions` | 2 | 575.42 | 35.72% | 0.0% |
| `alacritty/src/renderer` | 4 | 431.82 | 6.36% | 15.37% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `alacritty_terminal/src/tty/mod.rs` -> **99.8629%** Exposure
- `alacritty_terminal/src/tty/windows/mod.rs` -> **99.6676%** Exposure
- `alacritty_config/src/lib.rs` -> **99.2663%** Exposure
- `.github/workflows/release.yml` -> **96.7148%** Exposure
- `alacritty_config_derive/src/lib.rs` -> **96.3358%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `extra/completions/alacritty.bash` -> **100.0%** Exposure
- `alacritty/src/config/mod.rs` -> **100.0%** Exposure
- `alacritty/src/config/monitor.rs` -> **100.0%** Exposure
- `alacritty/src/config/serde_utils.rs` -> **100.0%** Exposure
- `alacritty_terminal/src/grid/resize.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `alacritty_terminal/src/term/mod.rs` -> **65** Orphaned Functions | **0** Duplicates
- `alacritty_terminal/src/grid/mod.rs` -> **15** Orphaned Functions | **0** Duplicates
- `alacritty/src/display/mod.rs` -> **13** Orphaned Functions | **0** Duplicates
- `alacritty_terminal/src/tty/windows/mod.rs` -> **9** Orphaned Functions | **0** Duplicates
- `alacritty/src/input/mod.rs` -> **8** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1678` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `alacritty_terminal/src/term/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.28)
- **Top Global Matches:** file_cluster_15: 8.28, file_cluster_0: 8.327, file_cluster_13: 8.777
- **Magnitude:** 1337.84 | **LOC:** 3303 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **61**; blast radius 25.694; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.1%), Debt Markers (formerly Tech Debt) (55.1%)
- **Documentation Coverage:** 60.3175% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `line_to_string` **(Many-Argument Workhorses)** (Impact: 43.3)
    * *Intent:* /// Convert a single line in the grid to a String.
  * `input` **(Many-Argument Workhorses)** (Impact: 31.6)
    * *Intent:* /// A character to be displayed.
  * `clear_screen` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `put_tab` **(Compute Cores)** (Impact: 18.8)
    * *Intent:* /// Insert tab at cursor position.
  * `write_at_cursor` **(Compute Cores)** (Impact: 15.7)
    * *Intent:* /// Write `c` to the cell at the cursor position.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 102 instances
* *State Mutation (weighted view):* 474
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 218`, Structural Keywords (return/def/void/export) `structural_boundaries: 573`, Calls & Signatures With Arguments `args: 183`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 270`, Unreferenced Definitions `unreferenced_by_name: 65`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 182`, Test Assertions `test: 141`, Immutability (const/readonly/final) `immutability_locks: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.694
  * `Betweenness (structural):` 0.009984 | `Closeness (structural):` 0.132502
  * `Imports (Out-Degree: 10):` cell, color, search, base64::Engine, base64::engine::general_purpose::STANDARD, bitflags::bitflags, crate::event::Event, crate::event::EventListener...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `alacritty/src/event.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.111)
- **Top Global Matches:** file_cluster_0: 8.111, file_cluster_15: 8.232, file_cluster_12: 9.306
- **Magnitude:** 971.2 | **LOC:** 2094 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **99**; blast radius 11.006; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.3%), Guard Balance (formerly Safety Score) (55.2%)
- **Documentation Coverage:** 55.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `user_event` **(Many-Argument Workhorses)** (Impact: 81.0)
  * `handle_event` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* /// Handle events from winit.
  * `paste` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* /// Paste a text into the terminal.
  * `semantic_word` **(Compute Cores)** (Impact: 21.4)
    * *Intent:* /// Get the semantic word at the specified point.
  * `scroll` **(Compute Cores)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 68 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 402`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 120`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 98`, Imports & Includes `import: 52`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 87`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.006
  * `Betweenness (structural):` 0.024434 | `Closeness (structural):` 0.071391
  * `Imports (Out-Degree: 26):` ahash::RandomState, alacritty_terminal::event::Event, alacritty_terminal::event::EventListener, alacritty_terminal::event::Notify, alacritty_terminal::event_loop::Notifier, alacritty_terminal::grid::BidirectionalIterator, alacritty_terminal::grid::Dimensions, alacritty_terminal::grid::Scroll...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `alacritty/src/input/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.383)
- **Top Global Matches:** file_cluster_15: 7.383, file_cluster_0: 7.918, file_cluster_4: 8.828
- **Magnitude:** 652.42 | **LOC:** 1560 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **75**; blast radius 2.593; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.6%), Mutation Surface (formerly State Flux) (48.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 84.4828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scroll_terminal` **(Many-Argument Workhorses)** (Impact: 68.3)
  * `execute` **(Many-Argument Workhorses)** (Impact: 45.0)
  * `mouse_moved` **(Compute Cores)** (Impact: 39.6)
  * `normal_mouse_report` **(Type Conversions)** (Impact: 23.6)
  * `mouse_input` **(Many-Argument Workhorses)** (Impact: 20.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 31`, Test Assertions `test: 6`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.593
  * `Betweenness (structural):` 0.000612 | `Closeness (structural):` 0.057912
  * `Imports (Out-Degree: 19):` keyboard, alacritty_terminal::event::Event, alacritty_terminal::event::EventListener, alacritty_terminal::grid::Dimensions, alacritty_terminal::grid::Scroll, alacritty_terminal::index::Boundary, alacritty_terminal::index::Column, alacritty_terminal::index::Direction...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `alacritty/src/display/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.062)
- **Top Global Matches:** file_cluster_12: 8.062, file_cluster_0: 8.432, file_cluster_15: 8.538
- **Magnitude:** 636.44 | **LOC:** 1635 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **93**; blast radius 7.093; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.2%), Debt Markers (formerly Tech Debt) (39.5%)
- **Documentation Coverage:** 60.6742% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw` **(Many-Argument Workhorses)** (Impact: 98.3)
    * *Intent:* /// Draw the screen. /// /// A reference to Term whose state is being drawn must be provided. /// //...
  * `update_highlighted_hints` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* /// Update the mouse/vi mode cursor hint highlighting. /// /// This will return whether the highligh...
  * `new` **(Many-Argument Workhorses)** (Impact: 38.4)
  * `handle_update` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* // XXX: this function must not call to any `OpenGL` related tasks. Renderer updates are // performed...
  * `draw_ime_preview` **(Many-Argument Workhorses)** (Impact: 25.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 373`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 63`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 86`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.093
  * `Betweenness (structural):` 0.020364 | `Closeness (structural):` 0.061343
  * `Imports (Out-Degree: 27):` bell, color, content, cursor, damage, hint, meter, window...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `extra/completions/alacritty.bash` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.857)
- **Top Global Matches:** file_cluster_1: 4.857, file_cluster_3: 48.119, file_cluster_8: 69.981
- **Magnitude:** 564.96 | **LOC:** 532 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%), Complexity Load (formerly Cognitive Load) (65.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_alacritty` **(Many-Argument Workhorses)** (Impact: 194.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 355
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 270`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 147`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.507
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alacritty_terminal/src/term/search.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.641)
- **Top Global Matches:** file_cluster_5: 7.641, file_cluster_12: 8.86, file_cluster_7: 9.741
- **Magnitude:** 551.08 | **LOC:** 1252 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **33**; blast radius 4.11; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.4%), Guard Balance (formerly Safety Score) (57.4%)
- **Documentation Coverage:** 69.3069% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `regex_search_internal` **(Many-Argument Workhorses)** (Impact: 97.4)
    * *Intent:* /// Find the next regex match. /// /// To automatically log regex complexity errors, use [`Self::reg...
  * `bracket_search` **(Compute Cores)** (Impact: 31.5)
    * *Intent:* /// Find next matching bracket.
  * `skip_fullwidth` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* /// Advance a grid iterator over fullwidth characters.
  * `inline_search_right` **(Many-Argument Workhorses)** (Impact: 19.3)
    * *Intent:* /// Searching to the right, find the next character contained in `needles`.
  * `next_match_right` **(Many-Argument Workhorses)** (Impact: 16.5)
    * *Intent:* /// Find the next match to the right of the origin.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 482`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 46`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 31`, Test Assertions `test: 87`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.11
  * `Betweenness (structural):` 0.00023 | `Closeness (structural):` 0.106171
  * `Imports (Out-Degree: 4):` crate::grid::BidirectionalIterator, crate::grid::Dimensions, crate::grid::GridIterator, crate::grid::Indexed, crate::index::Boundary, crate::index::Column, crate::index::Direction, crate::index::Line...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `alacritty/src/config/bindings.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.188)
- **Top Global Matches:** file_cluster_0: 7.188, file_cluster_13: 9.665, file_cluster_15: 10.193
- **Magnitude:** 444.46 | **LOC:** 1453 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **30**; blast radius 8.084; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.1%), Guard Balance (formerly Safety Score) (47.7%), Mutation Surface (formerly State Flux) (32.3%)
- **Documentation Coverage:** 92.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_map` **(Many-Argument Workhorses)** (Impact: 68.1)
  * `deserialize` **(Generic / Templated Code)** (Impact: 65.8)
  * `triggers_match` **(Compute Cores)** (Impact: 18.4)
  * `deserialize` **(I/O & Config Routines)** (Impact: 18.1)
  * `deserialize` **(Generic / Templated Code)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 107`, Test Assertions `test: 52`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.084
  * `Betweenness (structural):` 0.000437 | `Closeness (structural):` 0.075976
  * `Imports (Out-Degree: 4):` alacritty_config_derive::ConfigDeserialize, alacritty_config_derive::SerdeReplace, alacritty_terminal::term::TermMode, alacritty_terminal::vi_mode::ViMotion, bitflags::bitflags, crate::config::ui_config::Hint, crate::config::ui_config::Program, crate::config::ui_config::StringVisitor...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `alacritty_terminal/src/vi_mode.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.829)
- **Top Global Matches:** file_cluster_0: 6.829, file_cluster_13: 7.671, file_cluster_10: 8.754
- **Magnitude:** 433.5 | **LOC:** 894 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **19**; blast radius 6.447; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (54.6%), Guard Balance (formerly Safety Score) (54.1%), Complexity Load (formerly Cognitive Load) (34.7%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `semantic` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* /// Move by semantically separated word, like w/b/e/ge in vi.
  * `motion` **(Many-Argument Workhorses)** (Impact: 31.7)
    * *Intent:* /// Move vi mode cursor.
  * `word` **(Many-Argument Workhorses)** (Impact: 26.5)
    * *Intent:* /// Move by whitespace separated word, like W/B/E/gE in vi.
  * `first_occupied` **(Defensive Guards)** (Impact: 21.2)
    * *Intent:* /// Find next non-empty cell to move to.
  * `is_boundary` **(Generic / Templated Code)** (Impact: 12.3)
    * *Intent:* /// Check if point is at screen boundary.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 133`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 36`, Test Assertions `test: 105`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.447
  * `Betweenness (structural):` 0.000205 | `Closeness (structural):` 0.098588
  * `Imports (Out-Degree: 7):` crate::event::EventListener, crate::event::VoidListener, crate::grid::Dimensions, crate::grid::GridCell, crate::index::Boundary, crate::index::Column, crate::index::Direction, crate::index::Line...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `alacritty/src/renderer/text/builtin_font.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.066)
- **Top Global Matches:** file_cluster_4: 7.066, file_cluster_15: 10.555, file_cluster_16: 11.759
- **Magnitude:** 345.26 | **LOC:** 1033 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 2.196; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.7%), Mutation Surface (formerly State Flux) (43.0%), Connectivity (formerly Api Exposure) (29.4%)
- **Documentation Coverage:** 36.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `box_drawing` **(Many-Argument Workhorses)** (Impact: 113.5)
  * `draw_rounded_corner` **(Compute Cores)** (Impact: 36.2)
    * *Intent:* /// Draws a quarter of a circle centered in `(0., self.height - radius)` with radius /// `self.width...
  * `draw_line` **(Type Conversions)** (Impact: 35.2)
    * *Intent:* /// Xiaolin Wu's line drawing from (`from_x`, `from_y`) to (`to_x`, `to_y`).
  * `powerline_drawing` **(Type Conversions)** (Impact: 29.6)
  * `builtin_glyph` **(Many-Argument Workhorses)** (Impact: 8.0)
    * *Intent:* /// Returns the rasterized glyph if the character is part of the built-in font.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 39`, Test Assertions `test: 7`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.196
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.042687
  * `Imports (Out-Degree: 1):` crate::config::ui_config::Delta, crossfont::BitmapBuffer, crossfont::Metrics, crossfont::RasterizedGlyph, self::*, std::cmp, std::mem, std::ops
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `alacritty_terminal/src/selection.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.548)
- **Top Global Matches:** file_cluster_5: 7.548, file_cluster_12: 7.958, file_cluster_7: 9.634
- **Magnitude:** 337.98 | **LOC:** 669 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **20**; blast radius 6.788; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.1%), Guard Balance (formerly Safety Score) (56.0%)
- **Documentation Coverage:** 58.6207% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rotate` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `contains_cell` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* /// Check if the cell at a point is part of the selection.
  * `range_simple` **(Many-Argument Workhorses)** (Impact: 21.8)
  * `is_empty` **(Compute Cores)** (Impact: 21.4)
  * `range_block` **(Compute Cores)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 83`, Test Assertions `test: 48`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.788
  * `Betweenness (structural):` 0.000143 | `Closeness (structural):` 0.106171
  * `Imports (Out-Degree: 6):` crate::grid::Dimensions, crate::grid::GridCell, crate::grid::Indexed, crate::index::Boundary, crate::index::Column, crate::index::Line, crate::index::Point, crate::index::Side...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `alacritty/src/display/hint.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.166)
- **Top Global Matches:** file_cluster_0: 8.166, file_cluster_4: 9.95, file_cluster_12: 10.206
- **Magnitude:** 332.84 | **LOC:** 704 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **26**; blast radius 2.627; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.2%), Guard Balance (formerly Safety Score) (51.4%)
- **Documentation Coverage:** 30.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hint_post_processing` **(Compute Cores)** (Impact: 37.5)
    * *Intent:* /// Apply some hint post processing heuristics. /// /// This will check the end of the hint and make...
  * `update_matches` **(Defensive Guards)** (Impact: 21.9)
    * *Intent:* /// Update the visible hint matches and key labels.
  * `keyboard_input` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* /// Handle keyboard input during hint selection.
  * `hyperlink_at` **(Defensive Guards)** (Impact: 18.6)
    * *Intent:* /// Retrieve the hyperlink with its range, if there is one at the specified point. /// /// This will...
  * `highlighted_at` **(Many-Argument Workhorses)** (Impact: 17.4)
    * *Intent:* /// Check if there is a hint highlighted at the specified point.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 64`, Test Assertions `test: 40`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.627
  * `Betweenness (structural):` 0.000322 | `Closeness (structural):` 0.080402
  * `Imports (Out-Degree: 7):` ahash::RandomState, alacritty_terminal::grid::BidirectionalIterator, alacritty_terminal::grid::Dimensions, alacritty_terminal::index::Boundary, alacritty_terminal::index::Column, alacritty_terminal::index::Direction, alacritty_terminal::index::Line, alacritty_terminal::index::Point...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `alacritty_terminal/src/grid/resize.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.166)
- **Top Global Matches:** file_cluster_8: 12.166, file_cluster_3: 14.572, file_cluster_6: 24.014
- **Magnitude:** 332.58 | **LOC:** 390 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 7.149; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.9%), Complexity Load (formerly Cognitive Load) (38.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shrink_columns` **(Many-Argument Workhorses)** (Impact: 87.2)
    * *Intent:* /// Shrink number of columns in each row, reflowing if necessary.
  * `grow_columns` **(Many-Argument Workhorses)** (Impact: 71.1)
    * *Intent:* /// Grow number of columns in each row, reflowing if necessary.
  * `resize` **(Generic / Templated Code)** (Impact: 7.9)
    * *Intent:* /// Resize the grid's width and/or height.
  * `grow_lines` **(Generic / Templated Code)** (Impact: 4.8)
    * *Intent:* /// Add lines to the visible area. /// /// Alacritty keeps the cursor at the bottom of the terminal ...
  * `shrink_lines` **(Type Conversions)** (Impact: 4.5)
    * *Intent:* /// Remove lines from the visible area. /// /// The behavior in Terminal.app and iTerm.app is to kee...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.149
  * `Betweenness (structural):` 8.8e-05 | `Closeness (structural):` 0.095188
  * `Imports (Out-Degree: 4):` crate::grid::Dimensions, crate::grid::Grid, crate::grid::GridCell, crate::grid::row::Row, crate::index::Boundary, crate::index::Column, crate::index::Line, crate::term::cell::Flags...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `alacritty/src/input/keyboard.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.305)
- **Top Global Matches:** file_cluster_6: 7.305, file_cluster_8: 9.753, file_cluster_4: 15.232
- **Magnitude:** 324.34 | **LOC:** 719 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **23**; blast radius 1.722; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Connectivity (formerly Api Exposure) (31.0%), Mutation Surface (formerly State Flux) (29.3%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_sequence` **(Many-Argument Workhorses)** (Impact: 35.5)
    * *Intent:* /// Build a key's keyboard escape sequence based on the given `key`, `mods`, and `mode`. /// /// The...
  * `key_input` **(Many-Argument Workhorses)** (Impact: 35.3)
    * *Intent:* /// Process key input.
  * `try_build_textual` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* /// Try building sequence from the event's emitting text.
  * `process_key_bindings` **(Defensive Guards)** (Impact: 33.0)
    * *Intent:* /// Attempt to find a binding and execute its action. /// /// The provided mode, mods, and key must ...
  * `try_build_control_char_or_mod` **(Many-Argument Workhorses)** (Impact: 25.3)
    * *Intent:* /// Try building escape from control characters (e.g. Enter) and modifiers.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 30`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.722
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.055955
  * `Imports (Out-Degree: 7):` alacritty_terminal::event::EventListener, alacritty_terminal::term::TermMode, crate::config::Action, crate::config::BindingKey, crate::config::BindingMode, crate::config::KeyBinding, crate::display::window::ImeInhibitor, crate::event::TYPING_SEARCH_DELAY...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `alacritty_terminal/src/grid/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.773)
- **Top Global Matches:** file_cluster_0: 6.773, file_cluster_13: 9.542, file_cluster_15: 9.67
- **Magnitude:** 265.32 | **LOC:** 657 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **23**; blast radius 65.368; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.6%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (73.5%), Guard Balance (formerly Safety Score) (53.1%)
- **Documentation Coverage:** 47.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scroll_up` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* /// Move lines at the bottom toward the top. /// /// This is the performance-sensitive part of scrol...
  * `scroll_down` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `clear_viewport` **(Type Conversions)** (Impact: 9.7)
  * `reset_region` **(Type Conversions)** (Impact: 8.1)
    * *Intent:* /// Reset a visible region within the grid.
  * `eq` **(State Mutators)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 81`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 65.368
  * `Betweenness (structural):` 0.025881 | `Closeness (structural):` 0.12002
  * `Imports (Out-Degree: 8):` resize, row, storage, tests, crate::index::Column, crate::index::Line, crate::index::Point, crate::term::cell::Flags...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `alacritty/src/display/content.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.796)
- **Top Global Matches:** file_cluster_0: 8.796, file_cluster_5: 9.177, file_cluster_12: 9.229
- **Magnitude:** 253.34 | **LOC:** 553 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **34**; blast radius 2.657; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.4%), Guard Balance (formerly Safety Score) (53.9%)
- **Documentation Coverage:** 47.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 35.7)
  * `new` **(Many-Argument Workhorses)** (Impact: 27.0)
  * `compute_fg_rgb` **(Type Conversions)** (Impact: 16.2)
    * *Intent:* /// Get the RGB color from a cell's foreground color.
  * `renderable_cursor` **(Compute Cores)** (Impact: 15.8)
    * *Intent:* /// Assemble the information required to render the terminal cursor.
  * `advance` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* /// Advance the regex tracker to the next point. /// /// This will return `true` if the point passed...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 45`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.657
  * `Betweenness (structural):` 0.000871 | `Closeness (structural):` 0.050343
  * `Imports (Out-Degree: 13):` alacritty_terminal::event::EventListener, alacritty_terminal::grid::Dimensions, alacritty_terminal::grid::Indexed, alacritty_terminal::index::Column, alacritty_terminal::index::Line, alacritty_terminal::index::Point, alacritty_terminal::selection::SelectionRange, alacritty_terminal::term...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `alacritty/src/config/ui_config.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.816)
- **Top Global Matches:** file_cluster_0: 5.816, file_cluster_13: 8.969, file_cluster_5: 9.661
- **Magnitude:** 229.56 | **LOC:** 738 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **52**; blast radius 16.156; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.9%), Guard Balance (formerly Safety Score) (50.8%), Mutation Surface (formerly State Flux) (33.6%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_map` **(Generic / Templated Code)** (Impact: 15.9)
  * `deserialize` **(Generic / Templated Code)** (Impact: 15.6)
  * `deserialize_bindings` **(Generic / Templated Code)** (Impact: 10.2)
  * `deserialize` **(Generic / Templated Code)** (Impact: 8.1)
  * `compiled` **(Compute Cores)** (Impact: 6.9)
    * *Intent:* /// Get a reference to the compiled regex. /// /// If the regex is not already compiled, this will c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 67`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.156
  * `Betweenness (structural):` 0.035174 | `Closeness (structural):` 0.103517
  * `Imports (Out-Degree: 19):` alacritty_config::SerdeReplace, alacritty_config_derive::ConfigDeserialize, alacritty_config_derive::SerdeReplace, alacritty_terminal::term::Config, alacritty_terminal::term::search::RegexSearch, alacritty_terminal::term::test::mock_term, alacritty_terminal::tty::Options, alacritty_terminal::tty::Shell...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `alacritty_terminal/src/event_loop.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.65)
- **Top Global Matches:** file_cluster_4: 8.65, file_cluster_0: 11.31, file_cluster_5: 11.757
- **Magnitude:** 221.5 | **LOC:** 487 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **32**; blast radius 4.722; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (54.8%), Guard Balance (formerly Safety Score) (52.4%), Connectivity (formerly Api Exposure) (43.5%)
- **Documentation Coverage:** 85.1852% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spawn` **(Compute Cores)** (Impact: 49.8)
  * `pty_read` **(Many-Argument Workhorses)** (Impact: 41.5)
  * `pty_write` **(Compute Cores)** (Impact: 17.1)
  * `recv` **(Generic / Templated Code)** (Impact: 6.2)
  * `new` **(Generic / Templated Code)** (Impact: 5.9)
    * *Intent:* /// Create a new event loop.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 22`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.722
  * `Betweenness (structural):` 0.00016 | `Closeness (structural):` 0.093049
  * `Imports (Out-Degree: 5):` crate::event, crate::event::Event, crate::event::EventListener, crate::event::WindowSize, crate::sync::FairMutex, crate::term::Term, crate::thread, crate::tty...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `alacritty/src/window_context.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.837)
- **Top Global Matches:** file_cluster_12: 7.837, file_cluster_5: 8.257, file_cluster_0: 8.489
- **Magnitude:** 217.0 | **LOC:** 569 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **51**; blast radius 1.87; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.1%), Guard Balance (formerly Safety Score) (56.0%), Connectivity (formerly Api Exposure) (49.8%)
- **Documentation Coverage:** 8.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_event` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* /// Process events for this terminal window.
  * `submit_display_update` **(Many-Argument Workhorses)** (Impact: 32.7)
    * *Intent:* /// Submit the pending changes to the `Display`.
  * `update_config` **(Many-Argument Workhorses)** (Impact: 21.0)
    * *Intent:* /// Update the terminal window to the latest config.
  * `initial` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* /// Create initial window context that does bootstrapping the graphics API we're going to use.
  * `additional` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* /// Create additional context with the graphics platform other windows are using.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 35`
* *Defense:* Documentation Blocks `doc: 14`, Locks & Synchronization `sync_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.87
  * `Betweenness (structural):` 0.002657 | `Closeness (structural):` 0.05751
  * `Imports (Out-Degree: 19):` alacritty_terminal::event::Event, alacritty_terminal::event_loop::EventLoop, alacritty_terminal::event_loop::Msg, alacritty_terminal::event_loop::Notifier, alacritty_terminal::grid::Dimensions, alacritty_terminal::grid::Scroll, alacritty_terminal::index::Direction, alacritty_terminal::sync::FairMutex...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `alacritty/src/display/window.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.157)
- **Top Global Matches:** file_cluster_12: 7.157, file_cluster_5: 7.489, file_cluster_0: 8.316
- **Magnitude:** 205.44 | **LOC:** 538 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **44**; blast radius 2.295; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.1%), Guard Balance (formerly Safety Score) (52.4%), Mutation Surface (formerly State Flux) (36.4%)
- **Documentation Coverage:** 61.9048% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 16.6)
    * *Intent:* /// Create a new window. /// /// This creates a window and fully initializes a window.
  * `get_platform_window` **(Defensive Guards)** (Impact: 7.3)
  * `update_ime_position` **(Type Conversions)** (Impact: 7.0)
    * *Intent:* /// Adjust the IME editor position according to the new location of the cursor.
  * `get_platform_window` **(Many-Argument Workhorses)** (Impact: 5.7)
  * `set_fullscreen` **(State Mutators)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 47`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 37`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.295
  * `Betweenness (structural):` 0.000223 | `Closeness (structural):` 0.058526
  * `Imports (Out-Degree: 5):` alacritty_terminal::index::Point, bitflags::bitflags, crate::cli::WindowOptions, crate::config::UiConfig, crate::config::window::Decorations, crate::config::window::Identity, crate::config::window::WindowConfig, crate::display::SizeInfo...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `alacritty/src/message_bar.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.259)
- **Top Global Matches:** file_cluster_12: 7.259, file_cluster_5: 7.644, file_cluster_7: 8.207
- **Magnitude:** 201.58 | **LOC:** 414 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 3.885; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (63.6%), Guard Balance (formerly Safety Score) (61.5%), Complexity Load (formerly Cognitive Load) (33.1%)
- **Documentation Coverage:** 54.902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `text` **(Many-Argument Workhorses)** (Impact: 29.5)
    * *Intent:* /// Formatted message text lines.
  * `remove_target` **(Annotated & Test Methods)** (Impact: 6.1)
  * `remove_duplicates` **(Annotated & Test Methods)** (Impact: 4.1)
  * `pop` **(Callbacks & Closures)** (Impact: 3.3)
    * *Intent:* /// Remove the currently visible message.
  * `remove_target` **(Callbacks & Closures)** (Impact: 2.1)
    * *Intent:* /// Remove all messages with a specific target.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 17`, Test Assertions `test: 32`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.885
  * `Betweenness (structural):` 0.006041 | `Closeness (structural):` 0.069591
  * `Imports (Out-Degree: 2):` alacritty_terminal::grid::Dimensions, crate::display::SizeInfo, self::*, std::collections::VecDeque, unicode_width::UnicodeWidthChar
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `alacritty/src/config/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.335)
- **Top Global Matches:** file_cluster_0: 7.335, file_cluster_12: 8.355, file_cluster_5: 8.633
- **Magnitude:** 197.04 | **LOC:** 454 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **47**; blast radius 3.084; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.9%), Debt Markers (formerly Tech Debt) (26.6%)
- **Documentation Coverage:** 37.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_imports` **(Many-Argument Workhorses)** (Impact: 19.9)
    * *Intent:* /// Load all referenced configuration files.
  * `imports` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* /// Get all import paths for a configuration.
  * `deserialize_config` **(Compute Cores)** (Impact: 15.1)
    * *Intent:* /// Deserialize a configuration file.
  * `prune_yaml_nulls` **(Callbacks & Closures)** (Impact: 10.0)
    * *Intent:* /// Prune the nulls from the YAML to ensure TOML compatibility.
  * `walk` **(Callbacks & Closures)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 26`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 27`, Test Assertions `test: 7`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.084
  * `Betweenness (structural):` 0.003221 | `Closeness (structural):` 0.058942
  * `Imports (Out-Degree: 17):` bell, bindings, color, cursor, debug, font, general, monitor...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `alacritty/src/display/color.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.9)
- **Top Global Matches:** file_cluster_0: 5.9, file_cluster_13: 9.551, file_cluster_15: 9.613
- **Magnitude:** 188.16 | **LOC:** 369 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **21**; blast radius 5.515; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.9%), Guard Balance (formerly Safety Score) (58.0%)
- **Documentation Coverage:** 91.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill_cube` **(Defensive Guards)** (Impact: 22.0)
  * `from_str` **(Type Conversions)** (Impact: 12.4)
  * `fill_gray_ramp` **(Defensive Guards)** (Impact: 8.1)
  * `deserialize` **(Generic / Templated Code)** (Impact: 7.9)
  * `fill_named` **(Many-Argument Workhorses)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.515
  * `Betweenness (structural):` 0.002174 | `Closeness (structural):` 0.072326
  * `Imports (Out-Degree: 4):` alacritty_config_derive::SerdeReplace, alacritty_terminal::term::color::COUNT, alacritty_terminal::vte::ansi::NamedColor, alacritty_terminal::vte::ansi::Rgb, crate::config::color::Colors, log::trace, serde::Deserialize, serde::Deserializer...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `alacritty/src/cli.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.585)
- **Top Global Matches:** file_cluster_5: 7.585, file_cluster_12: 8.17, file_cluster_0: 8.565
- **Magnitude:** 185.32 | **LOC:** 568 | **CtrlFlow:** 6.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **29**; blast radius 6.819; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (76.3%), Connectivity (formerly Api Exposure) (75.2%), Guard Balance (formerly Safety Score) (50.5%), Dead Code Surface (formerly Dead Code) (16.0%)
- **Documentation Coverage:** 60.7843% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `override_pty_config` **(Defensive Guards)** (Impact: 9.4)
    * *Intent:* /// Override the [`PtyOptions`]'s fields with the [`TerminalOptions`].
  * `from_options` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* /// Parse CLI config overrides.
  * `override_config` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* /// Override configuration file with options from the CLI.
  * `override_config` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* /// Apply CLI config overrides, removing broken ones.
  * `override_identity_config` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* /// Override the [`WindowIdentity`]'s fields with the [`WindowOptions`].
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 16`, Commented-Out Code `dead_code: 6`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 65`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 64`, Test Assertions `test: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.819
  * `Betweenness (structural):` 0.001534 | `Closeness (structural):` 0.070181
  * `Imports (Out-Degree: 5):` alacritty_config::SerdeReplace, alacritty_terminal::tty::Options, clap::ArgAction, clap::Args, clap::CommandFactory, clap::Parser, clap::Subcommand, clap::ValueHint...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `alacritty/src/renderer/rects.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.023)
- **Top Global Matches:** file_cluster_0: 7.023, file_cluster_15: 8.203, file_cluster_13: 8.851
- **Magnitude:** 168.52 | **LOC:** 497 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 2.387; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (61.6%), Connectivity (formerly Api Exposure) (60.4%), Guard Balance (formerly Safety Score) (51.9%)
- **Documentation Coverage:** 72.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_flag` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* /// Update the lines for a specific flag.
  * `update_uniforms` **(Defensive Guards)** (Impact: 17.6)
  * `draw` **(Many-Argument Workhorses)** (Impact: 13.7)
  * `new` **(Type Conversions)** (Impact: 11.5)
  * `push_rects` **(Many-Argument Workhorses)** (Impact: 8.2)
    * *Intent:* /// Push all rects required to draw the cell's line.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 18`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.387
  * `Betweenness (structural):` 0.002009 | `Closeness (structural):` 0.049738
  * `Imports (Out-Degree: 9):` ahash::RandomState, alacritty_terminal::grid::Dimensions, alacritty_terminal::index::Column, alacritty_terminal::index::Point, alacritty_terminal::term::cell::Flags, crate::display::SizeInfo, crate::display::color::Rgb, crate::display::content::RenderableCell...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `alacritty_terminal/src/grid/storage.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.988)
- **Top Global Matches:** file_cluster_0: 6.988, file_cluster_13: 7.259, file_cluster_15: 8.421
- **Magnitude:** 161.86 | **LOC:** 770 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 9.447; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (61.4%), Connectivity (formerly Api Exposure) (58.8%), Guard Balance (formerly Safety Score) (44.7%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 38.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compute_index` **(Type Conversions)** (Impact: 6.0)
    * *Intent:* /// Compute actual index in underlying storage given the requested index.
  * `swap` **(Type Conversions)** (Impact: 5.2)
    * *Intent:* /// Swap implementation for Row<T>. /// /// Exploits the known size of Row<T> to produce a slightly ...
  * `initialize` **(Generic / Templated Code)** (Impact: 4.7)
    * *Intent:* /// Dynamically grow the storage buffer at runtime.
  * `shrink_lines` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* /// Shrink the number of lines in the buffer.
  * `eq` **(State Mutators)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 159`, Test Assertions `test: 70`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.447
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.08159
  * `Imports (Out-Degree: 4):` crate::grid::GridCell, crate::grid::row::Row, crate::grid::storage::MAX_CACHE_SIZE, crate::grid::storage::Storage, crate::index::Column, crate::index::Line, crate::term::cell::Flags, serde::Deserialize...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `alacritty/src/config/debug.rs` (RUST) | Magnitude: 13.22 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Public / Exported Surface (api: 11), Documentation Blocks (doc: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `alacritty/src/event.rs` (RUST) | Magnitude: 971.2 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1422), Structural Keywords (return/def/void/export) (structural_boundaries: 402), Branches & Conditionals (branch: 186), Variable Declarations (core_var_decl: 172)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `alacritty/src/migrate/mod.rs` (RUST) | Magnitude: 152.92 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 198), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Branches & Conditionals (branch: 52), Variable Declarations (core_var_decl: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `alacritty_terminal/src/grid/tests.rs` (RUST) | Magnitude: 125.24 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 260), Test Assertions (test: 152), State Mutation (state_mutation: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `alacritty_terminal/src/term/mod.rs` (RUST) | Magnitude: 1337.84 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2293), Structural Keywords (return/def/void/export) (structural_boundaries: 573), Variable Declarations (core_var_decl: 331), snake_case Names (design_snake_case: 287)
- `alacritty_config_derive/src/config_deserialize/mod.rs` (RUST) | Magnitude: 4.84 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `alacritty/src/string.rs` (RUST) | Magnitude: 86.22 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 217), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Generics & Type Parameters (generics: 38), Test Assertions (test: 33)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/release.yml` -> Churn: **51.39%** | Cog Load: 5.437% | Debt: 96.7148%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `alacritty/src/event.rs` -> **Christian Duerr** (100.0% isolated ownership) | Magnitude: 971.2
- `alacritty/src/config/bindings.rs` -> **Jonas** (100.0% isolated ownership) | Magnitude: 444.46
- `alacritty/src/config/mod.rs` -> **Jonas** (100.0% isolated ownership) | Magnitude: 197.04
- `alacritty_terminal/src/tty/unix.rs` -> **Smit Barmase** (100.0% isolated ownership) | Magnitude: 140.6
- `alacritty/src/polling/ipc.rs` -> **Christian Duerr** (100.0% isolated ownership) | Magnitude: 88.32

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `alacritty/src/event.rs` -> **Severity: 2.405** (Bridge: 0.0244 * Flux: 98.4357%)
- `alacritty_terminal/src/grid/mod.rs` -> **Severity: 2.371** (Bridge: 0.0259 * Flux: 91.5964%)
- `alacritty/src/display/mod.rs` -> **Severity: 1.82** (Bridge: 0.0204 * Flux: 89.3686%)
- `alacritty/src/logging.rs` -> **Severity: 1.586** (Bridge: 0.0233 * Flux: 68.0896%)
- `alacritty/src/config/ui_config.rs` -> **Severity: 1.181** (Bridge: 0.0352 * Flux: 33.5649%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `alacritty_terminal/src/term/mod.rs` -> **Severity: 7.43** (Embedded: 0.1325 * Error Risk: 56.0723%)
- `alacritty_terminal/src/grid/resize.rs` -> **Severity: 6.942** (Embedded: 0.0952 * Error Risk: 72.9333%)
- `alacritty_terminal/src/grid/mod.rs` -> **Severity: 6.375** (Embedded: 0.12 * Error Risk: 53.1126%)
- `alacritty_terminal/src/term/search.rs` -> **Severity: 6.095** (Embedded: 0.1062 * Error Risk: 57.4037%)
- `alacritty_terminal/src/term/cell.rs` -> **Severity: 5.96** (Embedded: 0.1158 * Error Risk: 51.4594%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `alacritty_config_derive/src/serde_replace.rs` -> **Severity: 3800.869** (Blast Radius: 57.013 * Doc Risk: 66.6667%)
- `alacritty_terminal/src/index.rs` -> **Severity: 3615.604** (Blast Radius: 41.941 * Doc Risk: 86.2069%)
- `alacritty_terminal/src/grid/mod.rs` -> **Severity: 3117.55** (Blast Radius: 65.368 * Doc Risk: 47.6923%)
- `alacritty_config_derive/src/config_deserialize/mod.rs` -> **Severity: 3110.3** (Blast Radius: 31.103 * Doc Risk: 100.0%)
- `alacritty_config_derive/src/lib.rs` -> **Severity: 2985.811** (Blast Radius: 69.669 * Doc Risk: 42.8571%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7177 call pairs -- scoped 39.7%, unique 0.0%, ambiguous 6.6%, external 53.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 7137 | 39.8% | 0.0% | 6.7% | 53.5% |
| shell | 40 | 22.5% | 0.0% | 0.0% | 77.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 93 source files by call graph, 0 headers by include count, 170 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `alacritty/src/renderer/text/atlas.rs` | 15 | 30 | 81 |
| `alacritty/src/display/mod.rs` | 14 (+1 possible) | 35 | 27 |
| `alacritty_terminal/src/grid/mod.rs` | 14 (+1 possible) | 62 | 120 |
| `alacritty_terminal/src/term/mod.rs` | 14 (+1 possible) | 120 | 140 |
| `alacritty/src/config/ui_config.rs` | 13 (+2 possible) | 21 | 19 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| log | 30 | 55 | 0 |
| serde | 28 | 77 | 0 |
| winit | 19 | 110 | 0 |
| crossfont | 11 | 28 | 0 |
| glutin | 7 | 41 | 0 |
| toml | 7 | 12 | 0 |
| unicode_width | 7 | 7 | 0 |
| ahash | 5 | 5 | 0 |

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
