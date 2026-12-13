# ARCHITECTURAL_BRIEF: nushell
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/nushell/nushell.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1788 analyzed artifact(s), 289890 LOC.
- **Load-bearing artifact:** `crates/nu-protocol/src/value/mod.rs` -- 766 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `crates/nu-command/tests/commands/mod.rs` -- pulls in 139 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `crates/nu-parser/src/parser.rs` at magnitude 3895.1 (structural weight, not risk).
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
| Total Artifacts | 2227 |
| Analyzed Artifacts (Scanned) | 1788 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 439 |
| Total LOC | 289890 |
| Volatility Index | 0.008 |
| % Scanned of codebase = | 80.3% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4692 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1835 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 35.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.7349 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 16 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 1609 | 286930 | 90.0% |
| MARKDOWN | 60 | 0 | 3.4% |
| YAML | 39 | 1413 | 2.2% |
| JSON | 38 | 598 | 2.1% |
| PLAINTEXT | 25 | 3 | 1.4% |
| SHELL | 4 | 86 | 0.2% |
| CSV | 3 | 71 | 0.2% |
| DOCKERFILE | 2 | 80 | 0.1% |
| POWERSHELL | 2 | 25 | 0.1% |
| NIX | 2 | 289 | 0.1% |
| JAVASCRIPT | 1 | 181 | 0.1% |
| PYTHON | 1 | 189 | 0.1% |
| BATCH | 1 | 25 | 0.1% |
| XML | 1 | 0 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1788 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** State Mutators Files 40%, Declarative / Non-Code 18%, Data / Markup / Trivial 15%, Large Core Modules (3) 10%, Generic / Templated Code Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1701 | 95.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 84 | 4.7% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 439*

**Composition by Extension & Reason:**
- `.nu`: 157x Unsupported Format (.nu), 1x Excluded (ignored directory: log)
- `no_extension`: 49x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 31x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: '.blockcommandparser')
- `.hjson`: 59x Excluded (Unsupported Extension: '.hjson')
- `.toml`: 40x Unsupported Format (.toml), 7x Excluded (Unsupported Extension: '.toml'), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rs`: 25x Excluded (ignored directory: debug), 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 14x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.nuon`: 3x Excluded (Unsupported Extension: '.nuon')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock'), 1x Unsupported Format (.lock)
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.exe`: 2x Excluded (Explicitly Denied Extension: '.exe')
- `.ini`: 2x Excluded (Unsupported Extension: '.ini')
- `.ods`: 2x Excluded (Explicitly Denied Extension: '.ods')
- `.xlsx`: 2x Excluded (Explicitly Denied Extension: '.xlsx')
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 86.6 | 6.9 | 5.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 23.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.4 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 98.8 | 38.7 | 43.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.8 | 1.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 14.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.7 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 22.5 | 20.6 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 77.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2571 | 528 | 3 | `crates/nu-cli/tests/completions/mod.rs` |
| cleanup | 74 | 31 | 0 | `crates/nu-plugin-core/src/interface/stream/tests.rs` |
| guards | 4651 | 785 | 6 | `crates/nu-parser/src/parser.rs` |
| danger | 3609 | 506 | 3 | `crates/nu-parser/tests/test_parser.rs` |
| concurrency | 759 | 142 | 0 | `crates/nu-plugin-core/src/interface/stream/mod.rs` |
| connectivity | 14378 | 1547 | 17 | `tests/repl/test_parser.rs` |
| io | 409 | 131 | 0 | `crates/nu-command/src/strings/guess_width.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 79 | 36 | 0 | `crates/nu-plugin-core/src/interface/stream/tests.rs` |
| time | 219 | 65 | 0 | `crates/nu-cli/src/repl.rs` |
| serialization | 26 | 15 | 0 | `crates/nu_plugin_javascript/nu_plugin_node_example.js` |
| regex | 40 | 19 | 0 | `crates/nu-command/src/strings/detect_type.rs` |
| events | 300 | 73 | 0 | `crates/nu-parser/src/parser.rs` |
| tests | 14933 | 931 | 20 | `crates/nu-parser/tests/test_parser.rs` |
| docs | 12049 | 418 | 9 | `crates/nu-path/src/path.rs` |
| debt | 1127 | 374 | 1 | `crates/nu-parser/tests/test_parser.rs` |
| mutation | 32008 | 1343 | 42 | `crates/nu-parser/src/parser.rs` |
| dead_code | 1323 | 161 | 0 | `tests/overlays/mod.rs` |
| credential | 11 | 8 | 0 | `tests/assets/nu_json/charset_result.json` |
| threat | 36 | 5 | 0 | `tests/repl/test_commandline.rs` |
| ml_ai | 337 | 95 | 0 | `crates/nu-protocol/src/value/mod.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `crates/nu-command/src/strings/guess_width.rs` (Hits: 37)
- `crates/nu_plugin_python/nu_plugin_python_example.py` (Hits: 22)
- `crates/nu-cli/src/repl.rs` (Hits: 12)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **mod.rs** (`crates/nu-protocol/src/value/mod.rs`) — 766 inbound connections
2. **lib.rs** (`crates/nu-protocol/src/lib.rs`) — 687 inbound connections
3. **signature.rs** (`crates/nu-protocol/src/signature.rs`) — 656 inbound connections
4. **command_prelude.rs** (`crates/nu-engine/src/command_prelude.rs`) — 456 inbound connections
5. **span.rs** (`crates/nu-protocol/src/span.rs`) — 414 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **mod.rs** (`crates/nu-command/tests/commands/mod.rs`) — 139 outbound dependencies
2. **mod.rs** (`crates/nu-command/src/filters/mod.rs`) — 113 outbound dependencies
3. **repl.rs** (`crates/nu-cli/src/repl.rs`) — 93 outbound dependencies
4. **windows.rs** (`crates/nu-system/src/windows.rs`) — 83 outbound dependencies
5. **mod.rs** (`crates/nu_plugin_polars/src/dataframe/command/data/mod.rs`) — 78 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `compile_expression` **(Many-Argument Workhorses)** (@ `crates/nu-engine/src/compile/expression.rs`) -> Impact: **306.4** | LOC: 571
- `eval_instruction` **(Many-Argument Workhorses)** (@ `crates/nu-engine/src/eval_ir.rs`) -> Impact: **299.0** | LOC: 640
  * *Intent:* /// Perform an instruction
- `series_to_values` **(Many-Argument Workhorses)** (@ `crates/nu_plugin_polars/src/dataframe/values/nu_dataframe/conversion.rs`) -> Impact: **245.1** | LOC: 520
- `parse_signature_helper` **(Many-Argument Workhorses)** (@ `crates/nu-parser/src/parser.rs`) -> Impact: **221.2** | LOC: 704
- `rm` **(Many-Argument Workhorses)** (@ `crates/nu-command/src/filesystem/rm.rs`) -> Impact: **207.8** | LOC: 395
- `discover_captures_in_expr` **(Many-Argument Workhorses)** (@ `crates/nu-parser/src/parser.rs`) -> Impact: **198.3** | LOC: 292
  * *Intent:* // Closes over captured variables
- `compile_try` **(Many-Argument Workhorses)** (@ `crates/nu-engine/src/compile/keyword.rs`) -> Impact: **191.9** | LOC: 292
  * *Intent:* /// Compile a call to `try`, setting an error handler over the evaluated block
- `run` **(Many-Argument Workhorses)** (@ `crates/nu-command/src/filters/last.rs`) -> Impact: **174.4** | LOC: 255
- `lex_item` **(Many-Argument Workhorses)** (@ `crates/nu-parser/src/lex.rs`) -> Impact: **173.6** | LOC: 297
- `parse_internal_call` **(Many-Argument Workhorses)** (@ `crates/nu-parser/src/parser.rs`) -> Impact: **173.2** | LOC: 377

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `crates/nu-parser/src` | 12 | 7707.2 | 28.44% | 6.52% |
| `crates/nu-command/tests/commands` | 121 | 4996.62 | 1.12% | 0.0% |
| `crates/nu-command/src/filters` | 53 | 4645.74 | 10.89% | 4.03% |
| `crates/nu-protocol/src/value` | 10 | 3326.84 | 7.7% | 52.41% |
| `crates/nu-protocol/src/engine` | 20 | 2968.36 | 10.53% | 21.85% |
| `crates/nu-command/src/platform/input` | 6 | 2729.12 | 12.87% | 6.4% |
| `crates/nu-engine/src` | 13 | 2626.12 | 9.53% | 11.19% |
| `crates/nu-command/src/filesystem` | 16 | 2546.18 | 13.92% | 4.45% |
| `crates/nu-cli/src` | 13 | 2334.0 | 9.79% | 5.17% |
| `crates/nu_plugin_polars/src/dataframe/command/data` | 46 | 2165.68 | 7.3% | 1.27% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `crates/nu-explore/src/explore/commands/mod.rs` -> **100.0%** Exposure
- `crates/nu-plugin/src/plugin/command.rs` -> **100.0%** Exposure
- `crates/nu-protocol/src/value/record.rs` -> **100.0%** Exposure
- `crates/nu_plugin_query/src/query_webpage_info.rs` -> **99.9998%** Exposure
- `crates/nu-explore/src/explore/views/binary/mod.rs` -> **99.9992%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `crates/nu-command/src/env/config/config_reset.rs` -> **100.0%** Exposure
- `crates/nu-explore/src/explore/views/binary/binary_widget.rs` -> **100.0%** Exposure
- `crates/nu-explore/src/explore/views/colored_text_widget.rs` -> **100.0%** Exposure
- `crates/nu-explore/src/explore/views/cursor/mod.rs` -> **100.0%** Exposure
- `crates/nu-explore/src/explore/views/record/table_widget.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/overlays/mod.rs` -> **98** Orphaned Functions | **0** Duplicates
- `crates/nu-cli/tests/completions/mod.rs` -> **90** Orphaned Functions | **0** Duplicates
- `crates/nu-protocol/src/value/mod.rs` -> **81** Orphaned Functions | **0** Duplicates
- `tests/eval/mod.rs` -> **68** Orphaned Functions | **0** Duplicates
- `tests/parsing/mod.rs` -> **50** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `15336` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `crates/nu-parser/src/parser.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.68)
- **Top Global Matches:** file_cluster_6: 5.68, file_cluster_8: 12.353, file_cluster_4: 12.567
- **Magnitude:** 3895.1 | **LOC:** 7520 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **51**; blast radius 0.959; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (97.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.3%)
- **Documentation Coverage:** 90.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_signature_helper` **(Many-Argument Workhorses)** (Impact: 221.2)
  * `discover_captures_in_expr` **(Many-Argument Workhorses)** (Impact: 198.3)
    * *Intent:* // Closes over captured variables
  * `parse_internal_call` **(Many-Argument Workhorses)** (Impact: 173.2)
  * `parse_string_interpolation` **(Many-Argument Workhorses)** (Impact: 98.9)
  * `parse_record` **(Many-Argument Workhorses)** (Impact: 97.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 276 instances
* *State Mutation (weighted view):* 944
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 980`, Structural Keywords (return/def/void/export) `structural_boundaries: 1300`, Calls & Signatures With Arguments `args: 225`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 392`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 79`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 170`, Documentation Blocks `doc: 30`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.959
  * `Betweenness (structural):` 0.016115 | `Closeness (structural):` 0.253071
  * `Imports (Out-Degree: 25):` crate::Token, crate::TokenContents, crate::lex::LexState, crate::lex::is_assignment_operator, crate::lex::lex, crate::lex::lex_n_tokens, crate::lex::lex_signature, crate::lite_parser::LiteCommand...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `crates/nu-command/src/platform/input/list.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.216)
- **Top Global Matches:** file_cluster_6: 7.216, file_cluster_4: 7.279, file_cluster_15: 14.918
- **Magnitude:** 2265.78 | **LOC:** 3702 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **41**; blast radius 0.156; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.9%), Guard Balance (formerly Safety Score) (56.7%), Connectivity (formerly Api Exposure) (37.1%)
- **Documentation Coverage:** 42.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Many-Argument Workhorses)** (Impact: 164.6)
  * `render_table_cells` **(Many-Argument Workhorses)** (Impact: 159.6)
    * *Intent:* /// Render table cells with proper alignment and optional fuzzy highlighting
  * `run` **(Many-Argument Workhorses)** (Impact: 128.9)
  * `render_truncated_fuzzy_text` **(Many-Argument Workhorses)** (Impact: 77.6)
    * *Intent:* /// Render fuzzy-highlighted text, truncating with ellipsis if needed. /// The ellipsis is highlight...
  * `handle_fuzzy_multi_key` **(Many-Argument Workhorses)** (Impact: 67.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 154 instances
* *State Mutation (weighted view):* 502
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 656`, Structural Keywords (return/def/void/export) `structural_boundaries: 550`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 194`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 8`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 98`, Test Assertions `test: 16`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.156
  * `Betweenness (structural):` 0.000124 | `Closeness (structural):` 0.032091
  * `Imports (Out-Degree: 16):` crossterm::cursor::Hide, crossterm::cursor::MoveDown, crossterm::cursor::MoveToColumn, crossterm::cursor::MoveUp, crossterm::cursor::Show, crossterm::event, crossterm::event::Event, crossterm::event::KeyCode...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/nu-protocol/src/value/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.476)
- **Top Global Matches:** file_cluster_4: 7.476, file_cluster_0: 9.872, file_cluster_15: 10.132
- **Magnitude:** 1850.44 | **LOC:** 4827 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **766** in-repo importer(s); it depends on **68**; blast radius 32.326; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (61.4%), Guard Balance (formerly Safety Score) (46.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.6%)
- **Documentation Coverage:** 52.7586% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `modulo` **(Many-Argument Workhorses)** (Impact: 120.0)
  * `floor_div` **(Many-Argument Workhorses)** (Impact: 111.0)
  * `get_value_member` **(Many-Argument Workhorses)** (Impact: 83.8)
  * `insert_data_at_cell_path` **(Many-Argument Workhorses)** (Impact: 75.4)
  * `div` **(Many-Argument Workhorses)** (Impact: 75.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 519`, Structural Keywords (return/def/void/export) `structural_boundaries: 409`, Calls & Signatures With Arguments `args: 274`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 81`
* *Architecture:* Public / Exported Surface `api: 137`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 115`, Documentation Blocks `doc: 323`, Test Assertions `test: 79`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.326
  * `Betweenness (structural):` 0.020876 | `Closeness (structural):` 0.535613
  * `Imports (Out-Degree: 26):` custom_value, duration, filesize, from_value, glob, into_value, range, record...
  * `Imported By (In-Degree: 766):` (Excluded from Brief to save tokens)

### `crates/nu-parser/src/parse_keywords.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.718)
- **Top Global Matches:** file_cluster_8: 6.718, file_cluster_6: 18.116, file_cluster_3: 18.756
- **Magnitude:** 1651.14 | **LOC:** 4122 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **76**; blast radius 0.167; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.8%), Mutation Surface (formerly State Flux) (51.6%), Guard Balance (formerly Safety Score) (49.2%)
- **Documentation Coverage:** 85.9155% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_alias` **(Many-Argument Workhorses)** (Impact: 90.8)
  * `parse_def_inner` **(Many-Argument Workhorses)** (Impact: 89.1)
    * *Intent:* // Returns also the parsed command name and ID
  * `parse_overlay_use` **(Many-Argument Workhorses)** (Impact: 77.7)
  * `parse_export_in_module` **(Many-Argument Workhorses)** (Impact: 76.1)
    * *Intent:* // This one will trigger only in a module
  * `parse_module_block` **(Many-Argument Workhorses)** (Impact: 73.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 466`, Structural Keywords (return/def/void/export) `structural_boundaries: 761`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 91`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 144`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.167
  * `Betweenness (structural):` 0.007583 | `Closeness (structural):` 0.193723
  * `Imports (Out-Degree: 32):` crate::Token, crate::TokenContents, crate::exportable::Exportable, crate::is_math_expression_like, crate::known_external::KnownExternal, crate::lex, crate::lite_parser::LiteCommand, crate::lite_parser::lite_parse...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `crates/nu-engine/src/eval_ir.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.744)
- **Top Global Matches:** file_cluster_4: 8.744, file_cluster_6: 8.961, file_cluster_0: 14.915
- **Magnitude:** 955.22 | **LOC:** 1838 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **60**; blast radius 0.182; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (75.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.9%), Guard Balance (formerly Safety Score) (50.9%)
- **Documentation Coverage:** 21.2121% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eval_instruction` **(Many-Argument Workhorses)** (Impact: 299.0)
    * *Intent:* /// Perform an instruction
  * `binary_op` **(Many-Argument Workhorses)** (Impact: 107.0)
  * `gather_arguments` **(Many-Argument Workhorses)** (Impact: 68.6)
    * *Intent:* /// Move arguments from the stack into variables for a custom command
  * `literal_value` **(Many-Argument Workhorses)** (Impact: 40.0)
  * `eval_ir_block_impl` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* /// Eval an IR block on the provided slice of registers.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 273`, Structural Keywords (return/def/void/export) `structural_boundaries: 325`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 62`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 45`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.182
  * `Betweenness (structural):` 0.000842 | `Closeness (structural):` 0.2088
  * `Imports (Out-Degree: 34):` crate::ENV_CONVERSIONS, crate::convert_env_vars, crate::eval::is_automatic_env_var, crate::eval_block_with_early_return, nu_path::expand_path, nu_path::expand_path_with, nu_protocol::DeclId, nu_protocol::ENV_VARIABLE_ID...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `crates/nu-engine/src/compile/keyword.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.614)
- **Top Global Matches:** file_cluster_3: 6.614, file_cluster_8: 20.9, file_cluster_6: 33.804
- **Magnitude:** 795.76 | **LOC:** 1131 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.4%), Connectivity (formerly Api Exposure) (21.6%)
- **Documentation Coverage:** 4.3478% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile_try` **(Many-Argument Workhorses)** (Impact: 191.9)
    * *Intent:* /// Compile a call to `try`, setting an error handler over the evaluated block
  * `compile_match` **(Many-Argument Workhorses)** (Impact: 84.2)
    * *Intent:* /// Compile a call to `match`
  * `compile_for` **(Many-Argument Workhorses)** (Impact: 66.2)
    * *Intent:* /// Compile a call to `for` (via `iterate`)
  * `compile_if` **(Many-Argument Workhorses)** (Impact: 64.6)
    * *Intent:* /// Compile a call to `if` as a branch-if
  * `compile_let` **(Many-Argument Workhorses)** (Impact: 52.9)
    * *Intent:* /// 1. `let var = expr` - Evaluates expr and stores result in variable (no output) /// 2. `input | l...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 44`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.160065
  * `Imports (Out-Degree: 13):` nu_protocol::IntoSpanned, nu_protocol::RegId, nu_protocol::Span, nu_protocol::Type, nu_protocol::VarId, nu_protocol::ast::Block, nu_protocol::ast::Call, nu_protocol::ast::Expr...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/nu-cli/src/reedline_config.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.987)
- **Top Global Matches:** file_cluster_4: 6.987, file_cluster_6: 9.4, file_cluster_12: 13.033
- **Magnitude:** 761.0 | **LOC:** 1777 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **51**; blast radius 0.167; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (65.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.7%), Guard Balance (formerly Safety Score) (51.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `edit_from_record` **(Many-Argument Workhorses)** (Impact: 133.5)
  * `add_ide_menu` **(Many-Argument Workhorses)** (Impact: 123.7)
    * *Intent:* // Adds an IDE menu to the line editor
  * `add_description_menu` **(Many-Argument Workhorses)** (Impact: 40.9)
    * *Intent:* // Adds a description menu to the line editor
  * `add_parsed_keybinding` **(Many-Argument Workhorses)** (Impact: 39.7)
  * `add_columnar_menu` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* // Adds a columnar menu to the editor engine
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 43`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Test Assertions `test: 23`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.167
  * `Betweenness (structural):` 0.000602 | `Closeness (structural):` 0.002116
  * `Imports (Out-Degree: 16):` EditCommandDiscriminants, ReedlineEventDiscriminants, crate::NuHelpCompleter, crate::menus::NuMenuCompleter, crossterm::event::KeyCode, crossterm::event::KeyModifiers, nu_ansi_term::Style, nu_color_config::color_record_to_nustyle...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `crates/nu-table/src/table.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.652)
- **Top Global Matches:** file_cluster_0: 7.652, file_cluster_15: 7.839, file_cluster_4: 8.515
- **Magnitude:** 732.64 | **LOC:** 1384 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **37**; blast radius 0.323; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.8%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 85.2632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `truncate_columns_by_content` **(Many-Argument Workhorses)** (Impact: 62.0)
    * *Intent:* // VERSION where we are showing AS LITTLE COLUMNS AS POSSIBLE but WITH AS MUCH CONTENT AS POSSIBLE.
  * `truncate_columns_by_head` **(Many-Argument Workhorses)** (Impact: 44.9)
    * *Intent:* // VERSION where we are showing AS MANY COLUMNS AS POSSIBLE solely based on first column.
  * `truncate_columns_by_columns` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* // VERSION where we are showing AS MANY COLUMNS AS POSSIBLE but as a side affect they MIGHT CONTAIN ...
  * `width_ctrl_truncate` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `load_theme` **(Many-Argument Workhorses)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 53 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 217
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 326`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 111`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 11`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.323
  * `Betweenness (structural):` 0.002417 | `Closeness (structural):` 0.12628
  * `Imports (Out-Degree: 6):` crate::convert_style, crate::is_color_empty, crate::table_theme::TableTheme, nu_ansi_term::Style, nu_color_config::TextStyle, nu_protocol::TableIndent, nu_protocol::TrimStrategy, std::cmp::max...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `crates/nu-parser/tests/test_parser.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.538)
- **Top Global Matches:** file_cluster_13: 7.538, file_cluster_12: 8.478, file_cluster_0: 8.692
- **Magnitude:** 684.16 | **LOC:** 3252 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **41**; blast radius 0.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.0%), Guard Balance (formerly Safety Score) (55.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 97.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_int` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `parse_variable_range` **(Many-Argument Workhorses)** (Impact: 12.9)
  * `parse_bounded_range` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `parse_right_unbounded_range` **(Annotated & Test Methods)** (Impact: 12.2)
  * `parse_left_unbounded_range` **(Annotated & Test Methods)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 10 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 83
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 674`, Calls & Signatures With Arguments `args: 183`, Function Declarations `func_start: 155`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 93`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 14`, Duplicated Logic `duplicate_logic: 18`
* *Architecture:* Public / Exported Surface `api: 100`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 4`, Test Assertions `test: 380`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 21):` mock::*, mock::Alias, mock::AttrEcho, mock::Const, mock::Def, mock::IfMocked, mock::Let, mock::Mut...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/nu-protocol/src/engine/engine_state.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.033)
- **Top Global Matches:** file_cluster_5: 7.033, file_cluster_12: 9.15, file_cluster_7: 10.323
- **Magnitude:** 682.88 | **LOC:** 1444 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **351** in-repo importer(s); it depends on **76**; blast radius 10.908; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.6%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 72.381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge_delta` **(Many-Argument Workhorses)** (Impact: 43.2)
    * *Intent:* /// Merges a `StateDelta` onto the current state. These deltas come from a system, like the parser, ...
  * `cwd` **(Defensive Guards)** (Impact: 26.2)
    * *Intent:* /// Returns the current working directory, which is guaranteed to be an /// absolute path without tr...
  * `update_plugin_file` **(Compute Cores)** (Impact: 16.1)
  * `merge_env` **(Defensive Guards)** (Impact: 15.3)
    * *Intent:* /// Merge the environment from the runtime Stack into the engine state
  * `find_decl_name` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* /// Find the name of the declaration corresponding to `decl_id`. /// /// Searches within active over...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 239`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 57`, State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 138`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 95`, Test Assertions `test: 33`, Locks & Synchronization `sync_locks: 20`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.908
  * `Betweenness (structural):` 0.010962 | `Closeness (structural):` 0.390303
  * `Imports (Out-Degree: 29):` crate::BlockId, crate::Config, crate::DeclId, crate::FileId, crate::GetSpan, crate::Handlers, crate::HistoryConfig, crate::JobId...
  * `Imported By (In-Degree: 351):` (Excluded from Brief to save tokens)

### `crates/nu_plugin_polars/src/dataframe/values/nu_dataframe/conversion.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.677)
- **Top Global Matches:** file_cluster_4: 8.677, file_cluster_0: 12.137, file_cluster_6: 12.448
- **Magnitude:** 681.68 | **LOC:** 1957 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **92** in-repo importer(s); it depends on **73**; blast radius 0.676; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (47.7%), Guard Balance (formerly Safety Score) (46.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `series_to_values` **(Many-Argument Workhorses)** (Impact: 245.1)
  * `typed_column_to_series` **(Many-Argument Workhorses)** (Impact: 86.7)
  * `input_type_list_to_series` **(Many-Argument Workhorses)** (Impact: 41.9)
  * `test_any_value_to_value` **(I/O & Config Routines)** (Impact: 30.9)
  * `insert_value` **(Many-Argument Workhorses)** (Impact: 24.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 305`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Test Assertions `test: 53`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.676
  * `Betweenness (structural):` 0.011535 | `Closeness (structural):` 0.06249
  * `Imports (Out-Degree: 8):` chrono::DateTime, chrono::Duration, chrono::FixedOffset, chrono::NaiveDate, chrono::NaiveDateTime, chrono::NaiveTime, chrono::TimeZone, chrono::Utc...
  * `Imported By (In-Degree: 92):` (Excluded from Brief to save tokens)

### `crates/nu-explore/src/explore/pager/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.257)
- **Top Global Matches:** file_cluster_0: 7.257, file_cluster_15: 8.501, file_cluster_4: 9.038
- **Magnitude:** 677.72 | **LOC:** 1135 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **46**; blast radius 0.889; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.8%), Complexity Load (formerly Cognitive Load) (34.3%)
- **Documentation Coverage:** 95.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render_ui` **(Many-Argument Workhorses)** (Impact: 64.8)
  * `search_input_key_event` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `handle_general_key_events2` **(Many-Argument Workhorses)** (Impact: 32.9)
  * `render_cmd_bar_cmd` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `cmd_input_key_event` **(Many-Argument Workhorses)** (Impact: 28.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 61 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 83`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.889
  * `Betweenness (structural):` 0.016869 | `Closeness (structural):` 0.142335
  * `Imports (Out-Degree: 17):` command_bar, events, report, status_bar, title_bar, anyhow::Result, crossterm::event::KeyCode, crossterm::event::KeyEvent...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `crates/nu-command/src/filesystem/ls.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.33)
- **Top Global Matches:** file_cluster_6: 7.33, file_cluster_4: 8.855, file_cluster_15: 16.324
- **Magnitude:** 671.98 | **LOC:** 1170 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **48**; blast radius 0.133; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.4%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ls_for_one_pattern` **(Many-Argument Workhorses)** (Impact: 151.1)
  * `dir_entry_dict` **(Many-Argument Workhorses)** (Impact: 148.5)
  * `run` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `get_file_type` **(Many-Argument Workhorses)** (Impact: 39.9)
  * `dir_entry_dict_windows_fallback` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* /// A secondary way to get file info on Windows, for when std::fs::symlink_metadata() fails. /// dir...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 16`, Test Assertions `test: 6`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.133
  * `Betweenness (structural):` 8e-05 | `Closeness (structural):` 0.031753
  * `Imports (Out-Degree: 18):` chrono::DateTime, chrono::Local, chrono::LocalResult, chrono::TimeZone, chrono::Utc, crate::DirBuilder, crate::DirInfo, nu_engine::command_prelude::*...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/nu-protocol/src/engine/state_working_set.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.322)
- **Top Global Matches:** file_cluster_12: 7.322, file_cluster_15: 8.211, file_cluster_0: 8.233
- **Magnitude:** 668.9 | **LOC:** 1241 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **164** in-repo importer(s); it depends on **40**; blast radius 6.307; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (74.7%), Connectivity (formerly Api Exposure) (72.6%), Guard Balance (formerly Safety Score) (54.1%)
- **Documentation Coverage:** 77.5148% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_span` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `find_decl_name` **(Compute Cores)** (Impact: 22.8)
    * *Intent:* /// Find the name of the declaration corresponding to `decl_id`. /// /// Extends [`EngineState::find...
  * `find_decl` **(Compute Cores)** (Impact: 20.8)
    * *Intent:* /// Find the [`DeclId`](crate::DeclId) corresponding to a declaration with `name`. /// /// Extends [...
  * `hide_decl` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `add_overlay` **(Many-Argument Workhorses)** (Impact: 14.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 239`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 42`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 93`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.307
  * `Betweenness (structural):` 0.001409 | `Closeness (structural):` 0.332553
  * `Imports (Out-Degree: 16):` core::panic, crate::BlockId, crate::Category, crate::CompileError, crate::Config, crate::DeclId, crate::FileId, crate::GetSpan...
  * `Imported By (In-Degree: 164):` (Excluded from Brief to save tokens)

### `crates/nu-command/src/database/values/sqlite.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.519)
- **Top Global Matches:** file_cluster_5: 6.519, file_cluster_12: 7.543, file_cluster_7: 9.716
- **Magnitude:** 654.2 | **LOC:** 1591 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **37**; blast radius 0.612; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.3%), Guard Balance (formerly Safety Score) (55.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (54.6%)
- **Documentation Coverage:** 91.7808% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepared_statement_to_nu_list` **(Many-Argument Workhorses)** (Impact: 25.5)
  * `split_select_expressions` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* /// Splits a SELECT projection list on top-level commas. /// /// We only split commas that are outsi...
  * `nu_value_to_params` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `read_entire_sqlite_db` **(Compute Cores)** (Impact: 15.3)
  * `split_alias` **(Compute Cores)** (Impact: 13.8)
    * *Intent:* /// Finds an `AS` alias split in a projection expression. /// /// This intentionally requires whites...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 22 instances
* *Api Near Db Sink:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 72`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 60`, Test Assertions `test: 37`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.612
  * `Betweenness (structural):` 0.012196 | `Closeness (structural):` 0.035044
  * `Imports (Out-Degree: 19):` nu_protocol::CustomValue, nu_protocol::IntoPipelineData, nu_protocol::PipelineData, nu_protocol::Record, nu_protocol::ShellError, nu_protocol::Signals, nu_protocol::Span, nu_protocol::Spanned...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `crates/nu-cli/src/repl.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.969)
- **Top Global Matches:** file_cluster_12: 7.969, file_cluster_5: 8.519, file_cluster_4: 9.916
- **Magnitude:** 614.92 | **LOC:** 1773 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **93**; blast radius 0.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (90.3%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (67.5%), Guard Balance (formerly Safety Score) (54.5%)
- **Documentation Coverage:** 78.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loop_iteration` **(Many-Argument Workhorses)** (Impact: 75.8)
    * *Intent:* /// Perform one iteration of the REPL loop /// Result is bool: continue loop, current reedline
  * `evaluate_repl` **(Many-Argument Workhorses)** (Impact: 53.1)
    * *Intent:* /// The main REPL loop, including spinning up the prompt itself.
  * `do_auto_cd` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* /// /// Execute an "auto-cd" operation, changing the current working directory. ///
  * `do_run_cmd` **(Many-Argument Workhorses)** (Impact: 25.5)
    * *Intent:* /// /// Run a command as received from reedline. This is where we are actually /// running a thing! ...
  * `get_command_finished_marker` **(Many-Argument Workhorses)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 331`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 20`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 51`, Test Assertions `test: 40`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.136
  * `Betweenness (structural):` 0.00016 | `Closeness (structural):` 0.001259
  * `Imports (Out-Degree: 34):` crate::NuHighlighter, crate::NuValidator, crate::NushellPrompt, crate::completions::NuCompleter, crate::hints::ExternalHinter, crate::nu_highlight::NoOpHighlighter, crate::prompt_update, crate::prompt_update::POST_EXECUTION_MARKER_PREFIX...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/nu-plugin-engine/src/interface/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.328)
- **Top Global Matches:** file_cluster_0: 7.328, file_cluster_15: 8.918, file_cluster_10: 9.181
- **Magnitude:** 570.14 | **LOC:** 1482 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **57**; blast radius 0.221; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.1%), Concurrency Surface (formerly Concurrency) (38.5%)
- **Documentation Coverage:** 15.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consume` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `handle_engine_call` **(Many-Argument Workhorses)** (Impact: 36.2)
    * *Intent:* /// Handle an engine call.
  * `receive_plugin_call_response` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* /// Read the channel for plugin call messages and handle them until the response is received.
  * `write_plugin_call` **(Many-Argument Workhorses)** (Impact: 27.4)
    * *Intent:* /// Write a plugin call message. Returns the writer for the stream.
  * `set_foreground` **(Defensive Guards)** (Impact: 19.8)
    * *Intent:* /// Implements enter/exit foreground
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 110`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.221
  * `Betweenness (structural):` 0.00323 | `Closeness (structural):` 0.141004
  * `Imports (Out-Degree: 24):` tests, crate::PluginCustomValueWithSource, crate::PluginExecutionContext, crate::PluginGc, crate::PluginSource, crate::process::PluginProcess, nu_plugin_core::Interface, nu_plugin_core::InterfaceManager...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `crates/nu-command/src/viewers/table.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.461)
- **Top Global Matches:** file_cluster_0: 7.461, file_cluster_15: 8.356, file_cluster_4: 8.618
- **Magnitude:** 534.24 | **LOC:** 1369 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **39**; blast radius 0.228; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.5%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.4%), Guard Balance (formerly Safety Score) (52.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_row_stream` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `handle_record` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `stream_collect_abbreviated` **(Many-Argument Workhorses)** (Impact: 26.7)
  * `render_path_name` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `get_cli_args` **(Many-Argument Workhorses)** (Impact: 23.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 232`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.228
  * `Betweenness (structural):` 0.00105 | `Closeness (structural):` 0.033019
  * `Imports (Out-Degree: 35):` devicons::icon_for_file, lscolors::LsColors, lscolors::Style, nu_color_config::StyleComputer, nu_color_config::TextStyle, nu_color_config::color_from_hex, nu_color_config::lookup_ansi_color_style, nu_engine::command_prelude::*...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `crates/nu-command/src/formats/to/md.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.347)
- **Top Global Matches:** file_cluster_12: 8.347, file_cluster_4: 8.652, file_cluster_5: 9.359
- **Magnitude:** 526.7 | **LOC:** 1548 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.135; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.2%), Guard Balance (formerly Safety Score) (55.0%)
- **Documentation Coverage:** 95.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_output_string` **(Many-Argument Workhorses)** (Impact: 79.0)
  * `table` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `run` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `to_md` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `fragment` **(Many-Argument Workhorses)** (Impact: 18.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 8`, Test Assertions `test: 51`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.135
  * `Betweenness (structural):` 0.000104 | `Closeness (structural):` 0.0272
  * `Imports (Out-Degree: 18):` crate::Get, crate::Metadata, indexmap::IndexMap, nu_cmd_base::formats::to::delimited::merge_descriptors, nu_cmd_lang::eval_pipeline_without_terminal_expression, nu_engine::command_prelude::*, nu_protocol::Config, nu_protocol::IntoPipelineData...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/nu-protocol/src/pipeline/byte_stream.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.0)
- **Top Global Matches:** file_cluster_0: 7.0, file_cluster_12: 8.574, file_cluster_5: 8.66
- **Magnitude:** 513.52 | **LOC:** 1301 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **28**; blast radius 1.062; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.2%), Guard Balance (formerly Safety Score) (51.0%), Mutation Surface (formerly State Flux) (47.6%)
- **Documentation Coverage:** 45.0382% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generic_copy` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* // Copied from [`std::io::copy`]
  * `next` **(Compute Cores)** (Impact: 20.9)
  * `copy_with_signals` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `slice` **(Many-Argument Workhorses)** (Impact: 19.7)
  * `next_string` **(Compute Cores)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 23`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 61`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 178`, Test Assertions `test: 17`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.062
  * `Betweenness (structural):` 0.013494 | `Closeness (structural):` 0.272711
  * `Imports (Out-Degree: 12):` crate::IntRange, crate::PipelineData, crate::ShellError, crate::Signals, crate::Span, crate::Type, crate::Value, crate::process::ChildPipe...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `crates/nu-parser/src/lex.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.94)
- **Top Global Matches:** file_cluster_6: 6.94, file_cluster_4: 10.884, file_cluster_8: 15.48
- **Magnitude:** 509.78 | **LOC:** 700 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **2**; blast radius 0.493; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.1%), Guard Balance (formerly Safety Score) (59.5%)
- **Documentation Coverage:** 72.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lex_item` **(Many-Argument Workhorses)** (Impact: 173.6)
  * `lex_internal` **(Many-Argument Workhorses)** (Impact: 108.4)
  * `lex_raw_string` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `is_item_terminator` **(State Mutators)** (Impact: 7.5)
    * *Intent:* // A baseline token is terminated if it's not nested inside of a paired // delimiter and the next ch...
  * `lex_n_tokens` **(Many-Argument Workhorses)** (Impact: 6.2)
    * *Intent:* /// Lex until the output is `max_tokens` longer than before the call, or until the input is exhauste...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 54`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.493
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.194292
  * `Imports (Out-Degree: 2):` nu_protocol::ParseError, nu_protocol::Span
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `crates/nu-command/src/strings/detect_columns.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.678)
- **Top Global Matches:** file_cluster_4: 7.678, file_cluster_0: 10.556, file_cluster_15: 11.076
- **Magnitude:** 507.8 | **LOC:** 1069 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.134; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.1%), Guard Balance (formerly Safety Score) (52.5%)
- **Documentation Coverage:** 57.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_with_box_filter` **(Many-Argument Workhorses)** (Impact: 60.4)
    * *Intent:* /// Process input when ignore_box_chars is enabled. /// Handles both position-based and whitespace-b...
  * `baseline` **(Compute Cores)** (Impact: 53.0)
    * *Intent:* /// Tokenizes a single "baseline" token from the input stream. /// A baseline token is a sequence of...
  * `guess_width` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `process_standard` **(Many-Argument Workhorses)** (Impact: 33.0)
    * *Intent:* /// Process input with standard whitespace-based column detection.
  * `run` **(Many-Argument Workhorses)** (Impact: 21.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 55`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` 0.000109 | `Closeness (structural):` 0.032468
  * `Imports (Out-Degree: 18):` itertools::Itertools, nu_engine::command_prelude::*, nu_protocol::Config, nu_protocol::Range, self::*, std::io::Cursor, std::iter::Peekable, std::str::CharIndices...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/nu-command/src/network/http/client.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.799)
- **Top Global Matches:** file_cluster_0: 7.799, file_cluster_12: 9.065, file_cluster_10: 9.193
- **Magnitude:** 507.38 | **LOC:** 1313 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **57**; blast radius 0.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.8%), Connectivity (formerly Api Exposure) (47.4%)
- **Documentation Coverage:** 90.1639% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transform_response_using_content_type` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `send_request` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* // remove once all commands have been migrated
  * `request_add_custom_headers` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `send_form_request` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `send_multipart_request` **(Many-Argument Workhorses)** (Impact: 22.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 4`, Test Assertions `test: 12`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.806
  * `Betweenness (structural):` 0.002675 | `Closeness (structural):` 0.027541
  * `Imports (Out-Degree: 23):` base64::Engine, base64::alphabet, base64::engine::GeneralPurpose, base64::engine::general_purpose::PAD, crate::formats::value_to_json_value, crate::network::http::interruptible_tcp::InterruptibleTcpConnector, crate::network::http::interruptible_tcp::make_on_connect, crate::network::http::interruptible_unix::InterruptibleUnixSocketConnector...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `crates/nu-path/src/path.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.914)
- **Top Global Matches:** file_cluster_0: 6.914, file_cluster_13: 10.909, file_cluster_5: 12.012
- **Magnitude:** 503.5 | **LOC:** 3098 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **101** in-repo importer(s); it depends on **34**; blast radius 46.612; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.0%), Guard Balance (formerly Safety Score) (41.4%)
- **Documentation Coverage:** 45.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cow_to_box` **(Generic / Templated Code)** (Impact: 4.9)
  * `try_absolute` **(State Mutators)** (Impact: 4.6)
    * *Intent:* /// Returns an `Ok` [`AbsolutePath`] if the [`Path`] is absolute. /// Otherwise, returns an `Err` [`...
  * `try_relative` **(State Mutators)** (Impact: 4.6)
    * *Intent:* /// Returns an `Ok` [`RelativePath`] if the [`Path`] is relative. /// Otherwise, returns an `Err` [`...
  * `canonicalize` **(Generic / Templated Code)** (Impact: 4.6)
    * *Intent:* /// normalized and symbolic links resolved. /// /// On Windows, this will also simplify to a winuser...
  * `try_into_relative` **(Generic / Templated Code)** (Impact: 4.6)
    * *Intent:* /// Consumes a [`PathBuf`], returning an `Ok` [`RelativePathBuf`] if the [`PathBuf`] /// is relative...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 156`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 232`, Function Declarations `func_start: 182`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`, Duplicated Logic `duplicate_logic: 36`
* *Architecture:* Public / Exported Surface `api: 88`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1288`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.612
  * `Betweenness (structural):` 0.000248 | `Closeness (structural):` 0.364238
  * `Imports (Out-Degree: 1):` crate::form::Absolute, crate::form::Any, crate::form::Canonical, crate::form::IsAbsolute, crate::form::MaybeRelative, crate::form::PathCast, crate::form::PathForm, crate::form::PathJoin...
  * `Imported By (In-Degree: 101):` (Excluded from Brief to save tokens)

### `src/command.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.522)
- **Top Global Matches:** file_cluster_4: 8.522, file_cluster_5: 11.522, file_cluster_12: 11.671
- **Magnitude:** 496.4 | **LOC:** 1567 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 0.151; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (84.5%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.2%), Guard Balance (formerly Safety Score) (54.5%)
- **Documentation Coverage:** 93.829% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_cli_args` **(Compute Cores)** (Impact: 80.8)
    * *Intent:* // Parse CLI args into nushell options and script details.
  * `prevalidate_short_groups_before_lexopt` **(Compute Cores)** (Impact: 39.7)
    * *Intent:* // Validate combined short flags and reject unsupported inline values.
  * `parse_experimental_options` **(Defensive Guards)** (Impact: 30.8)
    * *Intent:* // Parse experimental options, allowing bracketed and comma-delimited forms.
  * `parse_log_filters` **(Defensive Guards)** (Impact: 21.6)
    * *Intent:* // Parse log filters and ensure they match known log levels. // Supports multiple formats: [error,wa...
  * `cli_help_text` **(I/O & Config Routines)** (Impact: 13.7)
    * *Intent:* // Generate help text with the legacy layout and default help colors.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 43 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Test Assertions `test: 24`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.151
  * `Betweenness (structural):` 0.000366 | `Closeness (structural):` 0.001679
  * `Imports (Out-Degree: 11):` crate::test_bins, lexopt::prelude::*, nu_experimental, nu_parser::escape_for_script_arg, nu_protocol::LabeledError, nu_protocol::ShellError, nu_protocol::Span, nu_protocol::Spanned...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `crates/nu-command/src/stor/import.rs` (RUST) | Magnitude: 30.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 7)
- `crates/nu-command/src/strings/base/mod.rs` (RUST) | Magnitude: 35.96 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `crates/nu-command/src/misc/source.rs` (RUST) | Magnitude: 55.3 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 14), Branches & Conditionals (branch: 13)
- `crates/nu-cmd-extra/src/extra/bits/rotate_left.rs` (RUST) | Magnitude: 76.8 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 204), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 24)
- `crates/nu_plugin_polars/src/dataframe/command/data/concat.rs` (RUST) | Magnitude: 55.1 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Calls & Signatures With Arguments (args: 14), Branches & Conditionals (branch: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `crates/nu-command/tests/commands/ucp.rs` (RUST) | Magnitude: 263.9 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 862), Test Assertions (test: 195), Variable Declarations (core_var_decl: 117), snake_case Names (design_snake_case: 116)
- `crates/nu-cmd-plugin/src/util.rs` (RUST) | Magnitude: 72.94 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 21), Calls & Signatures With Arguments (args: 20)
- `crates/nu-test-support-macros/src/lib.rs` (RUST) | Magnitude: 6.26 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Preprocessor Directives & Macros (macros: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3)
- `crates/nu-command/src/filters/each.rs` (RUST) | Magnitude: 67.44 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Calls & Signatures With Arguments (args: 36), Closures & Lambdas (closures: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `crates/nu-command/src/stor/delete.rs` (RUST) | Magnitude: 47.86 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)
- `crates/nu-command/src/system/registry_query.rs` (RUST) | Magnitude: 103.04 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 244), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 26)
- `crates/nu_plugin_polars/src/dataframe/command/string/concat_str.rs` (RUST) | Magnitude: 29.3 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 7)
- `crates/nu_plugin_polars/src/dataframe/command/integer/to_integer.rs` (RUST) | Magnitude: 44.3 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 13), Branches & Conditionals (branch: 9)
- `crates/nu_plugin_polars/src/dataframe/command/data/join_where.rs` (RUST) | Magnitude: 34.86 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `crates/nu-command/src/stor/export.rs` (RUST) | Magnitude: 30.54 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 7)
- `crates/nu-table/tests/constrains.rs` (RUST) | Magnitude: 40.52 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 409), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 20)
- `crates/nu_plugin_formats/src/main.rs` (RUST) | Magnitude: 2.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `crates/nu_plugin_gstat/src/main.rs` (RUST) | Magnitude: 2.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `crates/nu_plugin_inc/src/main.rs` (RUST) | Magnitude: 2.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `crates/nu-command/tests/commands/utouch.rs` (RUST) | Magnitude: 112.84 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 496), Test Assertions (test: 194), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 102)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `crates/nu_plugin_polars/src/dataframe/command/selector/mod.rs` (RUST) | Magnitude: 3.22 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 17), Manual Memory Allocation (memory_alloc: 15), Imports & Includes (import: 2)
- `crates/nu_plugin_polars/src/dataframe/command/aggregation/mod.rs` (RUST) | Magnitude: 13.76 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 39), Space Indentation (indent_spaces: 22), Manual Memory Allocation (memory_alloc: 20), Imports & Includes (import: 19)
- `crates/nu-cmd-extra/src/extra/bits/rotate_right.rs` (RUST) | Magnitude: 76.88 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 208), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 24)
- `crates/nu-term-grid/examples/grid_demo.rs` (RUST) | Magnitude: 8.24 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 3), Print / Console Output (debug_prints: 2)
- `crates/nu_plugin_polars/src/dataframe/command/data/mod.rs` (RUST) | Magnitude: 31.0 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 78), Space Indentation (indent_spaces: 45), Manual Memory Allocation (memory_alloc: 43), Imports & Includes (import: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `crates/nu-cli/src/prompt_update.rs` (RUST) | Magnitude: 65.32 | Delta: **0.159** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Public / Exported Surface (api: 26), Private Scope (private/static/_name) (encapsulation: 24)
- `crates/nu_plugin_polars/src/dataframe/command/core/mod.rs` (RUST) | Magnitude: 11.36 | Delta: **0.205** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Space Indentation (indent_spaces: 16), Manual Memory Allocation (memory_alloc: 14), Imports & Includes (import: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `crates/nu-cmd-extra/src/extra/mod.rs` (RUST) | Magnitude: 14.42 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `crates/nu-command/src/network/url/mod.rs` (RUST) | Magnitude: 22.3 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `crates/nu-command/src/random/mod.rs` (RUST) | Magnitude: 22.3 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `crates/nu-explore/src/explore_config/mod.rs` (RUST) | Magnitude: 16.2 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Documentation Blocks (doc: 4), Public / Exported Surface (api: 1), Imports & Includes (import: 1)
- `tests/plugins/mod.rs` (RUST) | Magnitude: 15.22 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `crates/nu-protocol/src/pipeline/mod.rs` (RUST) | Magnitude: 24.28 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 9), Imports & Includes (import: 7)
- `crates/nu-cmd-lang/src/core_commands/scope/mod.rs` (RUST) | Magnitude: 22.28 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `crates/nu-command/src/date/utils.rs` (RUST) | Magnitude: 29.36 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 291), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 7)
- `crates/nu-table/tests/style.rs` (RUST) | Magnitude: 37.48 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 440), Test Assertions (test: 84), Calls & Signatures With Arguments (args: 23), Function Declarations (func_start: 14)
- `crates/nu-system/examples/sys_demo.rs` (RUST) | Magnitude: 14.12 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `crates/nu-protocol/src/module.rs` (RUST) | Magnitude: 323.76 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 401), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Branches & Conditionals (branch: 46), State Mutation (state_mutation: 44)
- `crates/nu-command/src/strings/guess_width.rs` (RUST) | Magnitude: 306.94 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 469), Structural Keywords (return/def/void/export) (structural_boundaries: 165), Variable Declarations (core_var_decl: 126), snake_case Names (design_snake_case: 126)
- `crates/nu-command/src/platform/input/input_listen.rs` (RUST) | Magnitude: 193.88 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 51), Calls & Signatures With Arguments (args: 37)
- `crates/nu_plugin_polars/src/dataframe/command/data/replace.rs` (RUST) | Magnitude: 88.24 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Branches & Conditionals (branch: 24), Calls & Signatures With Arguments (args: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `crates/nu_plugin_polars/src/dataframe/command/aggregation/implode.rs` (RUST) | Magnitude: 28.26 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 10), Calls & Signatures With Arguments (args: 8)
- `crates/nu_plugin_polars/src/dataframe/command/selector/selector_unsigned_integer.rs` (RUST) | Magnitude: 20.9 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 8)
- `crates/nu_plugin_polars/src/dataframe/command/data/reverse.rs` (RUST) | Magnitude: 24.08 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 6)
- `crates/nu-command/src/experimental/job_kill.rs` (RUST) | Magnitude: 26.52 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 6)
- `crates/nu_plugin_polars/src/dataframe/command/boolean/all_false.rs` (RUST) | Magnitude: 31.68 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 9), Variable Declarations (core_var_decl: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `crates/nu-command/src/platform/input/list.rs` (RUST) | Magnitude: 2265.78 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2872), Branches & Conditionals (branch: 656), Structural Keywords (return/def/void/export) (structural_boundaries: 550), Variable Declarations (core_var_decl: 374)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `crates/nu-explore/src/explore_regex/ui.rs` (RUST) | Magnitude: 258.24 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 488), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Branches & Conditionals (branch: 65), Variable Declarations (core_var_decl: 49)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `crates/nu-protocol/src/errors/shell_error/mod.rs` -> Churn: **84.76%** | Cog Load: 3.3189% | Debt: 71.218%
- `crates/nu-plugin/src/plugin/interface/mod.rs` -> Churn: **60.21%** | Cog Load: 5.8707% | Debt: 94.9682%
- `crates/nu_plugin_polars/src/dataframe/values/mod.rs` -> Churn: **60.21%** | Cog Load: 7.5912% | Debt: 85.8677%
- `crates/nu_plugin_polars/src/dataframe/values/nu_schema/mod.rs` -> Churn: **60.21%** | Cog Load: 9.9659% | Debt: 71.599%
- `crates/nu-command/src/database/values/sqlite.rs` -> Churn: **54.58%** | Cog Load: 6.6691% | Debt: 50.7183%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `crates/nu-protocol/src/value/mod.rs` -> **Piepmatz** (100.0% isolated ownership) | Magnitude: 1850.44
- `crates/nu-engine/src/compile/keyword.rs` -> **Wind** (100.0% isolated ownership) | Magnitude: 795.76
- `crates/nu-cli/src/reedline_config.rs` -> **Juhan** (100.0% isolated ownership) | Magnitude: 761.0
- `crates/nu-table/src/table.rs` -> **Maxim Zhiburt** (100.0% isolated ownership) | Magnitude: 732.64
- `crates/nu-protocol/src/engine/engine_state.rs` -> **Piepmatz** (100.0% isolated ownership) | Magnitude: 682.88

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `crates/nu_plugin_polars/src/cache/mod.rs` -> **Severity: 1.818** (Bridge: 0.0264 * Flux: 68.7995%)
- `crates/nu-explore/src/explore/pager/mod.rs` -> **Severity: 1.683** (Bridge: 0.0169 * Flux: 99.7689%)
- `crates/nu-explore/src/explore/views/cursor/mod.rs` -> **Severity: 1.573** (Bridge: 0.0157 * Flux: 100.0%)
- `crates/nu-parser/src/parser.rs` -> **Severity: 1.567** (Bridge: 0.0161 * Flux: 97.2106%)
- `crates/nu-protocol/src/engine/engine_state.rs` -> **Severity: 0.984** (Bridge: 0.011 * Flux: 89.7799%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `crates/nu-protocol/src/lib.rs` -> **Severity: 25.455** (Embedded: 0.5166 * Error Risk: 49.2772%)
- `crates/nu-protocol/src/value/mod.rs` -> **Severity: 24.986** (Embedded: 0.5356 * Error Risk: 46.6501%)
- `crates/nu-test-support/src/fs.rs` -> **Severity: 24.05** (Embedded: 0.3006 * Error Risk: 80.0%)
- `crates/nu-protocol/src/engine/engine_state.rs` -> **Severity: 23.099** (Embedded: 0.3903 * Error Risk: 59.1823%)
- `crates/nu-protocol/src/signature.rs` -> **Severity: 23.059** (Embedded: 0.4483 * Error Risk: 51.4333%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `crates/nu-path/src/path.rs` -> **Severity: 2113.798** (Blast Radius: 46.612 * Doc Risk: 45.3488%)
- `crates/nu-protocol/src/ty.rs` -> **Severity: 1959.122** (Blast Radius: 29.638 * Doc Risk: 66.1017%)
- `crates/nu-protocol/src/value/mod.rs` -> **Severity: 1705.475** (Blast Radius: 32.326 * Doc Risk: 52.7586%)
- `crates/nu-path/src/form.rs` -> **Severity: 1569.0** (Blast Radius: 39.225 * Doc Risk: 40.0%)
- `crates/nu-protocol/src/ast/cell_path.rs` -> **Severity: 1477.839** (Blast Radius: 17.162 * Doc Risk: 86.1111%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 292 literal sites + 14 sites through wrappers = 306
- **`panics_and_aborts`:** 479 literal sites + 11 sites through wrappers = 490

- `_print_lines` (function, debug_prints, primitive): 9 call sites in 1 files -- `crates/nu-command/tests/commands/table.rs`
- `outcome_err` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `src/test_bins.rs`
- `writeResponse` (function, debug_prints, primitive): 4 call sites in 1 files -- `crates/nu_plugin_javascript/nu_plugin_node_example.js`
- `fail` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/test_bins.rs`
- `outcome_ok` (function, debug_prints, primitive): 1 call sites in 1 files -- `src/test_bins.rs`
- `outcome_ok` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `src/test_bins.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 82271 call pairs -- scoped 35.4%, unique 0.0%, ambiguous 22.8%, external 41.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 82197 | 35.4% | 0.0% | 22.8% | 41.7% |
| javascript | 31 | 35.5% | 0.0% | 0.0% | 64.5% |
| python | 30 | 36.7% | 0.0% | 0.0% | 63.3% |
| shell | 13 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1449 source files by call graph, 0 headers by include count, 339 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `crates/nu-protocol/src/signature.rs` | 646 (+45 possible) | 692 | 250 |
| `crates/nu-protocol/src/span.rs` | 395 (+300 possible) | 814 | 1512 |
| `crates/nu-protocol/src/pipeline/pipeline_data.rs` | 392 (+160 possible) | 474 | 183 |
| `crates/nu-protocol/src/value/mod.rs` | 386 (+370 possible) | 774 | 669 |
| `crates/nu-parser/src/parser.rs` | 352 (+17 possible) | 718 | 2021 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| polars | 125 | 419 | 0 |
| serde | 85 | 167 | 0 |
| rstest | 50 | 52 | 0 |
| chrono | 49 | 141 | 0 |
| pretty_assertions | 29 | 29 | 0 |
| nu_ansi_term | 27 | 42 | 0 |
| itertools | 23 | 29 | 0 |
| crossterm | 21 | 105 | 0 |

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
