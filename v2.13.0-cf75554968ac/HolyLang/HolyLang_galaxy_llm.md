# ARCHITECTURAL_BRIEF: HolyLang
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/chadsec1/HolyLang` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 107 analyzed artifact(s), 26404 LOC.
- **Load-bearing artifact:** `src/semantic/blackbox_tests.rs` -- 30 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/semantic/blackbox_tests.rs` -- pulls in 66 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/semantic.rs` at magnitude 506.04 (structural weight, not risk).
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
| Total Artifacts | 111 |
| Analyzed Artifacts (Scanned) | 107 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4 |
| Total LOC | 26404 |
| Volatility Index | 0.056 |
| % Scanned of codebase = | 96.4% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5232 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6431 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 86.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.715 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 103 | 26321 | 96.3% |
| MARKDOWN | 2 | 0 | 1.9% |
| YAML | 2 | 83 | 1.9% |

## 4.1 SOURCE ENCODINGS
All 107 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 35%, Large Core Modules 29%, Large Core Modules (2) 7%, State Mutators Files 7%, Data / Markup / Trivial 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 105 | 98.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 1.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.toml`: 1x Unsupported Format (.toml)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 47.0 | 9.2 | 7.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.9 | 39.7 | 47.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 60.4 | 2.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 9.0 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 95.4 | 44.8 | 47.3 | 20.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 13.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.3 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.3 | 72.6 | 15.0 | 15.7 | 1.6 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 9.2 | 100.0 | 35.4 | 31.0 | 31.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 88.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1030 | 52 | 25 | `src/semantic/blackbox_tests/const_tests.rs` |
| cleanup | 0 | 0 | 0 | - |
| guards | 706 | 58 | 16 | `src/parser/blackbox_tests/while_stmt_tests.rs` |
| danger | 2095 | 88 | 42 | `src/semantic/blackbox_tests/ownership_tests.rs` |
| concurrency | 40 | 8 | 0 | `src/semantic/blackbox_tests/locking_unlocking_tests.rs` |
| connectivity | 1318 | 103 | 26 | `src/parser/helpers_tests.rs` |
| io | 10 | 2 | 0 | `src/compile.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 1 | 1 | 0 | `src/compile.rs` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 2 | 1 | 0 | `.github/workflows/codeql.yml` |
| tests | 4162 | 83 | 96 | `src/semantic/blackbox_tests/const_tests.rs` |
| docs | 237 | 30 | 5 | `src/semantic/blackbox_tests/if_stmt_tests.rs` |
| debt | 29 | 13 | 1 | `src/semantic/infer.rs` |
| mutation | 4487 | 95 | 96 | `src/semantic/blackbox_tests/const_tests.rs` |
| dead_code | 4 | 3 | 0 | `src/semantic/blackbox_tests/multi_return_tests.rs` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 26 | 9 | 0 | `src/parser/parse_expr_tests/float64_literal_tests.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0606**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/compile.rs` (Hits: 8)
- `src/main.rs` (Hits: 2)
- `.github/ISSUE_TEMPLATE/general-bug-report.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **blackbox_tests.rs** (`src/semantic/blackbox_tests.rs`) — 30 inbound connections
2. **blackbox_tests.rs** (`src/parser/blackbox_tests.rs`) — 28 inbound connections
3. **parse_expr_tests.rs** (`src/parser/parse_expr_tests.rs`) — 15 inbound connections
4. **types.rs** (`src/ast/types.rs`) — 12 inbound connections
5. **exprs.rs** (`src/ast/exprs.rs`) — 10 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **blackbox_tests.rs** (`src/semantic/blackbox_tests.rs`) — 66 outbound dependencies
2. **blackbox_tests.rs** (`src/parser/blackbox_tests.rs`) — 35 outbound dependencies
3. **parse_expr_tests.rs** (`src/parser/parse_expr_tests.rs`) — 19 outbound dependencies
4. **semantic.rs** (`src/semantic.rs`) — 17 outbound dependencies
5. **ast.rs** (`src/ast.rs`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `check_stmts` **(Many-Argument Workhorses)** (@ `src/semantic.rs`) -> Impact: **335.3** | LOC: 779
  * *Intent:* /// Parse holylang statements in a block, it does: /// Enforce language semantics, and ownership safety model, check function calls, etc.
- `infer_expr_type` **(Many-Argument Workhorses)** (@ `src/semantic/infer.rs`) -> Impact: **296.2** | LOC: 647
  * *Intent:* /// Infer the type of an expression, and update literal nodes (and nested nodes) where possible. /// Returns the deduced Type for the expression. /// ...
- `parse_expr` **(Many-Argument Workhorses)** (@ `src/parser/parse_expr.rs`) -> Impact: **196.1** | LOC: 528
  * *Intent:* /// Expression parser: /// - handles binary operations (left-associative), /// - handles unary operations (like negate, logical not, bitwise not ) ///...
- `eval_const_expr_and_fold_it_hazmat` **(Many-Argument Workhorses)** (@ `src/semantic/constants.rs`) -> Impact: **127.6** | LOC: 612
  * *Intent:* /// Evaluate a constant expression and fold it into a literal /// /// IMPORTANT NOTE: Do NOT call this function directly unless you 1000% know what yo...
- `parse_stmt_line` **(Many-Argument Workhorses)** (@ `src/parser.rs`) -> Impact: **96.7** | LOC: 236
  * *Intent:* /// Parse a single statement from a comments-removed trimmed line. `line_no` used for error messages.
- `return_branch_analysis` **(Many-Argument Workhorses)** (@ `src/semantic/branch_analysis.rs`) -> Impact: **80.6** | LOC: 181
- `parse_function` **(Many-Argument Workhorses)** (@ `src/parser.rs`) -> Impact: **56.4** | LOC: 123
  * *Intent:* /// Parse function starting at index `start_i`. /// Returns (Function, index after function end).
- `find_top_level_op_any` **(Defensive Guards)** (@ `src/parser/helpers.rs`) -> Impact: **54.7** | LOC: 105
- `dead_code_analysis` **(Many-Argument Workhorses)** (@ `src/semantic/branch_analysis.rs`) -> Impact: **49.8** | LOC: 129
- `transpile_stmt` **(Compute Cores)** (@ `src/transpiler.rs`) -> Impact: **47.1** | LOC: 207
  * *Intent:* /// Transpiles a statement into equivlent Rust code ///

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/parser/blackbox_tests` | 27 | 3126.14 | 11.39% | 4.8% |
| `src/semantic/blackbox_tests` | 29 | 2298.02 | 6.29% | 0.79% |
| `src` | 10 | 1445.38 | 11.24% | 5.66% |
| `src/parser` | 5 | 1057.08 | 18.04% | 1.72% |
| `src/semantic` | 7 | 1044.02 | 9.86% | 5.62% |
| `src/parser/parse_expr_tests` | 14 | 555.18 | 8.86% | 0.65% |
| `src/ast` | 9 | 432.46 | 6.17% | 0.0% |
| `src/semantic/branch_analysis_tests` | 2 | 306.64 | 6.42% | 0.0% |
| `.github/workflows` | 2 | 12.36 | 3.97% | 0.0% |
| `__monolith__` | 1 | 4.9 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/parser/blackbox_tests/lock_stmt_tests.rs` -> **60.4434%** Exposure
- `src/parser/blackbox_tests/unlock_stmt_tests.rs` -> **60.4434%** Exposure
- `src/main.rs` -> **37.7541%** Exposure
- `src/semantic/infer.rs` -> **25.2939%** Exposure
- `src/semantic/branch_analysis.rs` -> **14.0405%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/transpiler.rs` -> **100.0%** Exposure
- `src/parser/helpers.rs` -> **99.9999%** Exposure
- `src/ast/types_tests.rs` -> **99.5773%** Exposure
- `src/compile.rs` -> **99.1837%** Exposure
- `src/parser.rs` -> **97.9862%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/parser/blackbox_tests/lock_stmt_tests.rs` -> **0** Orphaned Functions | **2** Duplicates
- `src/parser/blackbox_tests/unlock_stmt_tests.rs` -> **0** Orphaned Functions | **2** Duplicates
- `src/main.rs` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `304` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/semantic.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.029)
- **Top Global Matches:** file_cluster_6: 8.029, file_cluster_4: 10.472, file_cluster_9: 15.846
- **Magnitude:** 506.04 | **LOC:** 1098 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 80.5%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **17**; blast radius 9.067; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (70.4%), Guard Balance (formerly Safety Score) (52.2%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_stmts` **(Many-Argument Workhorses)** (Impact: 335.3)
    * *Intent:* /// Parse holylang statements in a block, it does: /// Enforce language semantics, and ownership saf...
  * `check_call` **(Many-Argument Workhorses)** (Impact: 35.3)
    * *Intent:* /// Validate a call's arguments, infer literal arg types to parameter types, /// and apply move sema...
  * `check_function` **(Many-Argument Workhorses)** (Impact: 19.5)
    * *Intent:* /// Check single function, infer local var types where possible, check calls, returns.
  * `update_local_assignments_from_clone` **(Defensive Guards)** (Impact: 13.2)
  * `check_semantics` **(Generic / Templated Code)** (Impact: 11.2)
    * *Intent:* /// Checks semantics and fill in inferred types where possible. /// This mutates the AST, because in...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 11 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 14`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.067
  * `Betweenness (structural):` 0.074711 | `Closeness (structural):` 0.204987
  * `Imports (Out-Degree: 13):` blackbox_tests, branch_analysis, branch_analysis_tests, constants, helpers, helpers_tests, infer, crate::ast::AST...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/parser.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.822)
- **Top Global Matches:** file_cluster_8: 5.822, file_cluster_6: 12.912, file_cluster_4: 21.65
- **Magnitude:** 469.92 | **LOC:** 905 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 73.4%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 11.779; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (93.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.9%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_stmt_line` **(Many-Argument Workhorses)** (Impact: 96.7)
    * *Intent:* /// Parse a single statement from a comments-removed trimmed line. `line_no` used for error messages...
  * `parse_function` **(Many-Argument Workhorses)** (Impact: 56.4)
    * *Intent:* /// Parse function starting at index `start_i`. /// Returns (Function, index after function end).
  * `parse_if_stmt` **(Compute Cores)** (Impact: 35.2)
  * `parse_block` **(Compute Cores)** (Impact: 34.4)
  * `parse_for_stmt` **(Many-Argument Workhorses)** (Impact: 30.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 32 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 9`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.779
  * `Betweenness (structural):` 0.131936 | `Closeness (structural):` 0.234153
  * `Imports (Out-Degree: 8):` blackbox_tests, helpers, helpers_tests, parse_expr, parse_expr_tests, crate::ast::*, crate::error::HolyError
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/semantic/blackbox_tests/const_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.427)
- **Top Global Matches:** file_cluster_7: 7.427, file_cluster_12: 8.383, file_cluster_5: 9.277
- **Magnitude:** 446.72 | **LOC:** 2269 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 3.051; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (69.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.0%), Guard Balance (formerly Safety Score) (49.1%), Mutation Surface (formerly State Flux) (8.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `const_evaluated_numeric_comparison` **(Annotated & Test Methods)** (Impact: 12.7)
    * *Intent:* // This includes greater than/ less than
  * `const_evaluated_logical_and_with_equal_comparison` **(I/O & Config Routines)** (Impact: 12.6)
  * `const_all_arth_binop_on_literals` **(Annotated & Test Methods)** (Impact: 12.1)
  * `const_evaluated_equal_comparison` **(Annotated & Test Methods)** (Impact: 10.7)
  * `const_unary_negate_on_signed_consts` **(Annotated & Test Methods)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 11 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 819`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 111`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 111`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 111`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 378`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.051
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.163057
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/while_stmt_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.969)
- **Top Global Matches:** file_cluster_4: 8.969, file_cluster_13: 11.379, file_cluster_9: 11.502
- **Magnitude:** 430.6 | **LOC:** 1181 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (62.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.0%), Guard Balance (formerly Safety Score) (37.5%), Mutation Surface (formerly State Flux) (36.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vars_and_literals_spaces_before_expr` **(Defensive Guards)** (Impact: 22.8)
    * *Intent:* // Same test as above, but before the expression, there is an `i` of spaces.
  * `vars_and_literals_spaces_after_expr` **(Defensive Guards)** (Impact: 22.8)
    * *Intent:* // Same test as above, but after the expression, there is an `i` of spaces.
  * `vars_and_literals` **(Defensive Guards)** (Impact: 21.4)
  * `vars_spaces_before_expr` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* // Same test as above, but before the expression, there is an `i` of spaces.
  * `int_literals_spaces_before_expr` **(Defensive Guards)** (Impact: 12.6)
    * *Intent:* // Same test as above, but before the expression, there is an `i` of spaces.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 67 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 67`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Test Assertions `test: 148`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/helpers_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.651)
- **Top Global Matches:** file_cluster_7: 8.651, file_cluster_12: 9.52, file_cluster_5: 10.075
- **Magnitude:** 404.42 | **LOC:** 1275 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 70.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.2%), Guard Balance (formerly Safety Score) (41.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (12.5%)
- **Documentation Coverage:** 97.3941% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `name_containing_keyword_prefix_or_suffix_is_ok` **(I/O & Config Routines)** (Impact: 9.6)
  * `identifier_invalid_chars` **(Annotated & Test Methods)** (Impact: 6.5)
  * `nested_brackets_not_split` **(Annotated & Test Methods)** (Impact: 5.2)
  * `identifier_valid` **(Annotated & Test Methods)** (Impact: 3.5)
    * *Intent:* //
  * `potentinal_misuse_panic_guard_panics` **(Callbacks & Closures)** (Impact: 2.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 156`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 151`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 5`, Test Assertions `test: 367`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.303
  * `Betweenness (structural):` 0.000427 | `Closeness (structural):` 0.154368
  * `Imports (Out-Degree: 3):` crate::consts, crate::tests_consts::ALL_TYPES_NO_ARR, self::*, self::tests::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/semantic/infer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.442)
- **Top Global Matches:** file_cluster_8: 8.442, file_cluster_6: 18.457, file_cluster_3: 20.059
- **Magnitude:** 391.68 | **LOC:** 775 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 57.1%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 2.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.1%), Mutation Surface (formerly State Flux) (33.2%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `infer_expr_type` **(Many-Argument Workhorses)** (Impact: 296.2)
    * *Intent:* /// Infer the type of an expression, and update literal nodes (and nested nodes) where possible. ///...
  * `advanced_infer_2_types` **(Many-Argument Workhorses)** (Impact: 38.4)
    * *Intent:* /// This takes 2 expressions, and tries to get types, and convert each other types to the same type ...
  * `check_usize_literal_to_src` **(Many-Argument Workhorses)** (Impact: 23.2)
    * *Intent:* // helper: check an expression that's allowed to be an IntLiteral::Usize
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.132862
  * `Imports (Out-Degree: 4):` crate::ast::ArraySliceRange, crate::ast::BinOpKind, crate::ast::FixedArraySize, crate::ast::IntLiteralValue, crate::ast::UnaryOpKind, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/semantic/blackbox_tests/ownership_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.114)
- **Top Global Matches:** file_cluster_12: 8.114, file_cluster_7: 8.74, file_cluster_5: 10.014
- **Magnitude:** 391.26 | **LOC:** 1733 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 3.051; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (58.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.3%), Guard Balance (formerly Safety Score) (40.1%), Complexity Load (formerly Cognitive Load) (7.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vardecl_in_if_else_branch_moves_upstream_var` **(I/O & Config Routines)** (Impact: 15.1)
  * `vardecl_in_if_elif_branch_moves_upstream_var` **(I/O & Config Routines)** (Impact: 15.1)
  * `vardecl_in_if_main_branch_does_not_move_upstream_const` **(I/O & Config Routines)** (Impact: 15.0)
  * `vardecl_moving_local_var_in_if_stmt_elif_branch` **(I/O & Config Routines)** (Impact: 12.8)
  * `vardecl_moving_local_var_in_if_stmt_else_branch` **(I/O & Config Routines)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 55 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 415`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, Process Exit, Eval & Shell Execution `high_risk_execution: 55`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 5`, Test Assertions `test: 330`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.051
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.163057
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/transpiler.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.224)
- **Top Global Matches:** file_cluster_6: 9.224, file_cluster_4: 10.927, file_cluster_12: 15.886
- **Magnitude:** 351.56 | **LOC:** 492 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 2.27; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.5%)
- **Documentation Coverage:** 12.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transpile_stmt` **(Compute Cores)** (Impact: 47.1)
    * *Intent:* /// Transpiles a statement into equivlent Rust code ///
  * `holy_expr_to_rust_expr` **(Compute Cores)** (Impact: 25.7)
    * *Intent:* /// Turns a HolyLang expression, into equvilent Rust expression ///
  * `transpile_function` **(Compute Cores)** (Impact: 15.3)
    * *Intent:* /// Transpiles a function and its inner statements into equvilent Rust code ///
  * `holy_type_to_rust_type_str` **(State Mutators)** (Impact: 5.5)
    * *Intent:* /// Turns a holylang type e.g. Int32, Int64, etc, into equvilent Rust type ///
  * `transpile` **(Compute Cores)** (Impact: 5.1)
    * *Intent:* /// Takes a reference to a Abstract Syntax Tree, and returns equvilent code in Rust as a string ///
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 74 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 240
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 92`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 12`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.27
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.009434
  * `Imports (Out-Degree: 4):` crate::ast::AST, crate::ast::ArraySliceRange, crate::ast::BinOpKind, crate::ast::Constant, crate::ast::Expr, crate::ast::FixedArraySize, crate::ast::Function, crate::ast::GlobalStmt...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/bin_op_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.504)
- **Top Global Matches:** file_cluster_6: 9.504, file_cluster_4: 11.385, file_cluster_9: 17.496
- **Magnitude:** 345.56 | **LOC:** 1078 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.0%), Guard Balance (formerly Safety Score) (43.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (15.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vars_and_unsigned_integer_literals_mixed` **(I/O & Config Routines)** (Impact: 24.9)
    * *Intent:* // Unsigned integer literals
  * `vars_and_signed_integer_literals_mixed_in_var_decl` **(I/O & Config Routines)** (Impact: 22.1)
    * *Intent:* // Signed integer literals
  * `vars_and_signed_integer_literals_mixed` **(Defensive Guards)** (Impact: 21.5)
    * *Intent:* // Signed integer literals
  * `unsigned_literals_only_in_var_decl` **(I/O & Config Routines)** (Impact: 19.6)
  * `unsigned_literals_only` **(I/O & Config Routines)** (Impact: 19.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 37 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 54`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Test Assertions `test: 147`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/helpers.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.609)
- **Top Global Matches:** file_cluster_6: 8.609, file_cluster_8: 10.32, file_cluster_4: 16.211
- **Magnitude:** 339.18 | **LOC:** 427 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 72.2%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 5.085; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_top_level_op_any` **(Defensive Guards)** (Impact: 54.7)
  * `split_char_top_level` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* /// Split "char"-separated args at top-level only. /// - respects nested (), [], {} /// - respects "...
  * `parse_format_string` **(Defensive Guards)** (Impact: 21.5)
  * `count_braces_outside_strings` **(Compute Cores)** (Impact: 20.2)
    * *Intent:* /// Count '{' and '}' that are outside string literals. /// Handles both single-quoted and double-qu...
  * `strip_inline_comment` **(Compute Cores)** (Impact: 20.1)
    * *Intent:* /// Remove an inline `#` comment from `s`, but only when the `#` is outside /// single- or double-qu...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 43 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.085
  * `Betweenness (structural):` 0.004837 | `Closeness (structural):` 0.156689
  * `Imports (Out-Degree: 2):` crate::consts, super::*
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/if_stmt_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.892)
- **Top Global Matches:** file_cluster_6: 10.892, file_cluster_8: 11.779, file_cluster_4: 17.711
- **Magnitude:** 301.2 | **LOC:** 878 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.5%), Guard Balance (formerly Safety Score) (28.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (18.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `if_statements_with_elif_vars_and_literals` **(Defensive Guards)** (Impact: 35.5)
  * `if_statements_vars_and_literals` **(Defensive Guards)** (Impact: 21.9)
  * `if_statements_with_else_elif` **(Defensive Guards)** (Impact: 18.4)
  * `if_statements_with_elif_literals` **(Defensive Guards)** (Impact: 18.3)
  * `if_statements_with_elif_vars` **(Defensive Guards)** (Impact: 18.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 78 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 78`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 78`, Test Assertions `test: 167`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/parse_expr.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.51)
- **Top Global Matches:** file_cluster_1: 4.51, file_cluster_3: 48.128, file_cluster_8: 69.999
- **Magnitude:** 234.46 | **LOC:** 544 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 6.291; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.6%), Mutation Surface (formerly State Flux) (70.3%), Guard Balance (formerly Safety Score) (50.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_expr` **(Many-Argument Workhorses)** (Impact: 196.1)
    * *Intent:* /// Expression parser: /// - handles binary operations (left-associative), /// - handles unary opera...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.291
  * `Betweenness (structural):` 0.006267 | `Closeness (structural):` 0.175123
  * `Imports (Out-Degree: 3):` crate::ast::*, super::HolyError, super::helpers
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/var_decl_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.625)
- **Top Global Matches:** file_cluster_13: 6.625, file_cluster_2: 8.332, file_cluster_15: 8.404
- **Magnitude:** 215.32 | **LOC:** 609 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.0%), Guard Balance (formerly Safety Score) (37.5%), Mutation Surface (formerly State Flux) (19.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `variable_redeclaration_without_value_allowed` **(Annotated & Test Methods)** (Impact: 9.4)
    * *Intent:* // Same as above.
  * `variable_redeclaration_with_value_allowed` **(Annotated & Test Methods)** (Impact: 9.3)
    * *Intent:* // Not allowed in semantics phase, but, this is **syntactically** correct
  * `var_decl_array` **(Annotated & Test Methods)** (Impact: 8.2)
  * `var_decl_nested_array` **(Annotated & Test Methods)** (Impact: 8.2)
  * `var_decl_deeply_nested_array` **(Annotated & Test Methods)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 22 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 38`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 22`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Test Assertions `test: 95`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/semantic/constants.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.778)
- **Top Global Matches:** file_cluster_8: 8.778, file_cluster_6: 10.622, file_cluster_4: 18.538
- **Magnitude:** 215.02 | **LOC:** 692 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 2.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eval_const_expr_and_fold_it_hazmat` **(Many-Argument Workhorses)** (Impact: 127.6)
    * *Intent:* /// Evaluate a constant expression and fold it into a literal /// /// IMPORTANT NOTE: Do NOT call th...
  * `eval_const_expr_and_fold_it` **(Generic / Templated Code)** (Impact: 13.4)
    * *Intent:* /// Evaluate a constant expression and fold it into a literal /// /// This is a safe wrapper around ...
  * `truncate_to_uint_type_hazmat` **(Type Conversions)** (Impact: 4.6)
    * *Intent:* /// Takes a `target` which is an uint128, and a type to try to coerce it to. /// The reason this fun...
  * `truncate_to_int_type_hazmat` **(Type Conversions)** (Impact: 4.5)
    * *Intent:* /// Takes a `target` which is an int128, and a type to try to coerce it to. /// The reason this func...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 21
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 22`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.533
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.132862
  * `Imports (Out-Degree: 4):` crate::ast::BinOpKind, crate::ast::Constant, crate::ast::IntLiteralValue, crate::ast::UnaryOpKind, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/infinite_stmt_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.394)
- **Top Global Matches:** file_cluster_13: 6.394, file_cluster_2: 7.812, file_cluster_15: 7.984
- **Magnitude:** 198.7 | **LOC:** 703 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (59.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.9%), Guard Balance (formerly Safety Score) (42.5%), Mutation Surface (formerly State Flux) (22.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `after_var_decl_with_value` **(Annotated & Test Methods)** (Impact: 9.3)
  * `below_var_decl_with_value` **(Annotated & Test Methods)** (Impact: 9.2)
  * `with_var_decl_with_value` **(Annotated & Test Methods)** (Impact: 9.2)
  * `below_var_decl_without_value` **(Annotated & Test Methods)** (Impact: 8.1)
  * `after_var_decl_without_value` **(Annotated & Test Methods)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 17 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 70`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/semantic/blackbox_tests/locking_unlocking_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.825)
- **Top Global Matches:** file_cluster_7: 6.825, file_cluster_12: 7.985, file_cluster_5: 8.987
- **Magnitude:** 185.1 | **LOC:** 875 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 3.051; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (62.8%), Guard Balance (formerly Safety Score) (57.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.6%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multi_assign_locked_vars_errors` **(I/O & Config Routines)** (Impact: 8.8)
  * `unlock_func_arg_in_while_loop_errors` **(Annotated & Test Methods)** (Impact: 4.2)
  * `lock_func_arg_in_while_loop_errors` **(Annotated & Test Methods)** (Impact: 4.2)
  * `lock_literal_errors` **(Annotated & Test Methods)** (Impact: 3.9)
  * `unlock_literal_errors` **(Annotated & Test Methods)** (Impact: 3.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 303`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 117`, Locks & Synchronization `sync_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.051
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.163057
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/int_literal_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.773)
- **Top Global Matches:** file_cluster_13: 7.773, file_cluster_15: 9.459, file_cluster_2: 9.766
- **Magnitude:** 176.92 | **LOC:** 455 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (16.6%), Complexity Load (formerly Cognitive Load) (14.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `integer_literal_int16_boundary` **(Defensive Guards)** (Impact: 11.4)
  * `integer_literal_int8_boundary` **(Defensive Guards)** (Impact: 11.3)
  * `integer_literal_int32_boundary` **(Defensive Guards)** (Impact: 11.3)
  * `integer_literal_int64_boundary` **(Defensive Guards)** (Impact: 11.3)
  * `integer_literal_int128_boundary` **(Defensive Guards)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 33 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 33`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Test Assertions `test: 127`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/function_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_7: 6.772, file_cluster_12: 8.8, file_cluster_5: 9.161
- **Magnitude:** 167.02 | **LOC:** 467 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.0%), Guard Balance (formerly Safety Score) (49.4%), Mutation Surface (formerly State Flux) (40.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `function_single_return_invalid_type_errors` **(Annotated & Test Methods)** (Impact: 11.6)
  * `function_multiple_return_one_type_invalid_type_errors` **(Annotated & Test Methods)** (Impact: 9.6)
  * `function_multiple_return_invalid_type_errors` **(Annotated & Test Methods)** (Impact: 9.5)
  * `function_nested_array_return_type` **(Annotated & Test Methods)** (Impact: 5.3)
  * `function_unterminated_errors` **(I/O & Config Routines)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 112`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/array_slicing_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.64)
- **Top Global Matches:** file_cluster_13: 8.64, file_cluster_12: 8.753, file_cluster_9: 9.232
- **Magnitude:** 163.34 | **LOC:** 455 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (59.7%), Guard Balance (formerly Safety Score) (40.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (15.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `array_slice_both_bounds_in_const` **(Annotated & Test Methods)** (Impact: 9.2)
  * `array_slice_open_start_in_const` **(Annotated & Test Methods)** (Impact: 9.2)
  * `array_slice_open_end_in_const` **(Annotated & Test Methods)** (Impact: 9.2)
  * `array_slice_both_bounds_in_var_decl` **(Defensive Guards)** (Impact: 9.0)
  * `array_slice_open_start_in_var_decl` **(Defensive Guards)** (Impact: 9.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 18 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 18`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 46`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/semantic/branch_analysis_tests/return_branch_analysis_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.108)
- **Top Global Matches:** file_cluster_7: 6.108, file_cluster_12: 7.963, file_cluster_5: 8.211
- **Magnitude:** 159.86 | **LOC:** 914 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.587; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.9%), Connectivity (formerly Api Exposure) (58.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.4%), Mutation Surface (formerly State Flux) (14.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `infinite_statement_while_statement_nested_branch_break` **(I/O & Config Routines)** (Impact: 5.8)
    * *Intent:* // Nested while loops inside infinite loops breaks shouldn't be counted as breaks upstream
  * `infinite_statement_for_statement_nested_branch_break` **(Annotated & Test Methods)** (Impact: 5.8)
    * *Intent:* // Nested for loops inside infinite loops breaks shouldn't be counted as breaks upstream
  * `infinite_statement_nested_branch_break` **(Annotated & Test Methods)** (Impact: 4.2)
    * *Intent:* // Nested infinite loops inside infinite loops breaks shouldn't be counted as breaks upstream
  * `if_statement_elif_branch_inside_infinite_stmt_break_errors` **(Annotated & Test Methods)** (Impact: 3.5)
  * `infinite_statement_inside_if_stmt_break_errors` **(Annotated & Test Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 74`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.10105
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/ast/types_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.187)
- **Top Global Matches:** file_cluster_13: 6.187, file_cluster_10: 7.785, file_cluster_2: 8.163
- **Magnitude:** 157.7 | **LOC:** 412 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 2.789; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (53.6%), Guard Balance (formerly Safety Score) (45.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default_value_all_valid_variants` **(Annotated & Test Methods)** (Impact: 7.3)
    * *Intent:* // Type::get_default_value
  * `no_type_is_both_integer_and_float` **(Annotated & Test Methods)** (Impact: 7.2)
    * *Intent:* // A type cannot be both integer AND float, ever.
  * `no_type_is_both_integer_and_array` **(Annotated & Test Methods)** (Impact: 7.2)
    * *Intent:* // No type can be both an integer and an array. Ever. //
  * `no_type_is_both_float_and_array` **(Annotated & Test Methods)** (Impact: 7.2)
    * *Intent:* // No type can be both a float and an array. Ever. //
  * `fixed_array_to_dynamic_array_type_full_pass` **(Annotated & Test Methods)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 86`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.789
  * `Betweenness (structural):` 0.000449 | `Closeness (structural):` 0.232508
  * `Imports (Out-Degree: 2):` crate::tests_consts::ALL_TYPES_NO_ARR, crate::tests_consts::ALL_TYPES_NO_ARR_NO_FLOAT, self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/semantic/blackbox_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.466)
- **Top Global Matches:** file_cluster_0: 7.466, file_cluster_11: 7.572, file_cluster_15: 8.0
- **Magnitude:** 149.94 | **LOC:** 668 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 76.1%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **66**; blast radius 76.454; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (95.5%), Connectivity (formerly Api Exposure) (61.8%), Guard Balance (formerly Safety Score) (50.8%), Mutation Surface (formerly State Flux) (15.2%)
- **Documentation Coverage:** 91.5493% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_non_boolean_conditions` **(I/O & Config Routines)** (Impact: 8.3)
  * `get_many_boolean_conditions` **(I/O & Config Routines)** (Impact: 7.7)
  * `get_many_boolean_conditions_no_dyn_arr` **(I/O & Config Routines)** (Impact: 7.7)
  * `void_func` **(Generic / Templated Code)** (Impact: 4.7)
    * *Intent:* /// Build a void function (no return type) with the given body.
  * `contains_array_literal` **(State Mutators)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 45`
* *Risk/State:* State Mutation `state_mutation: 5`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 76.454
  * `Betweenness (structural):` 0.157435 | `Closeness (structural):` 0.286981
  * `Imports (Out-Degree: 35):` array_tests, bin_op_tests, break_stmt_tests, const_tests, continue_stmt_tests, copy_tests, dyn_array_access_tests, dyn_array_slicing_tests...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `src/semantic/branch_analysis.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.844)
- **Top Global Matches:** file_cluster_1: 4.844, file_cluster_3: 48.129, file_cluster_8: 69.982
- **Magnitude:** 148.76 | **LOC:** 316 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 76.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 3.605; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.8%), Guard Balance (formerly Safety Score) (58.9%), Mutation Surface (formerly State Flux) (45.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `return_branch_analysis` **(Many-Argument Workhorses)** (Impact: 80.6)
  * `dead_code_analysis` **(Many-Argument Workhorses)** (Impact: 49.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.605
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.136658
  * `Imports (Out-Degree: 1):` super::*
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/semantic/branch_analysis_tests/dead_code_analysis_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.807)
- **Top Global Matches:** file_cluster_5: 6.807, file_cluster_12: 7.693, file_cluster_7: 7.893
- **Magnitude:** 146.78 | **LOC:** 746 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.587; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (58.5%), Guard Balance (formerly Safety Score) (49.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.3%), Mutation Surface (formerly State Flux) (12.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `for_statement_branch_multiple_return_errors` **(Annotated & Test Methods)** (Impact: 4.7)
  * `if_statement_main_branch_multiple_return_errors` **(Annotated & Test Methods)** (Impact: 4.7)
  * `if_statement_else_branch_multiple_return_errors` **(Annotated & Test Methods)** (Impact: 4.7)
  * `if_statement_elif_branch_multiple_return_errors` **(Annotated & Test Methods)** (Impact: 4.7)
  * `while_statement_branch_multiple_return_errors` **(Annotated & Test Methods)** (Impact: 4.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 79`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.587
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.10105
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/parser/blackbox_tests/const_decl_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.931)
- **Top Global Matches:** file_cluster_13: 6.931, file_cluster_12: 8.423, file_cluster_2: 8.693
- **Magnitude:** 146.26 | **LOC:** 432 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (50.8%), Guard Balance (formerly Safety Score) (37.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (15.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `const_decl_in_if_else_branch` **(Annotated & Test Methods)** (Impact: 8.2)
  * `const_decl_in_if_main_branch` **(Annotated & Test Methods)** (Impact: 8.1)
  * `const_decl_in_if_elif_branch` **(Annotated & Test Methods)** (Impact: 8.1)
  * `const_decl_in_infinite_loop` **(Annotated & Test Methods)** (Impact: 8.0)
  * `const_decl_in_while_loop` **(Annotated & Test Methods)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 68`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.007
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.164092
  * `Imports (Out-Degree: 1):` self::*, super::*
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/semantic/blackbox_tests.rs` (RUST) | Magnitude: 149.94 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 370), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Calls & Signatures With Arguments (args: 46), Function Declarations (func_start: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/parser/blackbox_tests/array_access_tests.rs` (RUST) | Magnitude: 55.48 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Branches & Conditionals (branch: 35), Test Assertions (test: 18)
- `src/semantic/blackbox_tests/fixed_array_slicing_tests.rs` (RUST) | Magnitude: 30.76 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Variable Declarations (core_var_decl: 36), snake_case Names (design_snake_case: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/ast.rs` (RUST) | Magnitude: 24.56 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Public / Exported Surface (api: 9), Documentation Blocks (doc: 9), Decorators, Annotations & Attributes (decorators: 6)
- `src/parser/blackbox_tests/array_slicing_tests.rs` (RUST) | Magnitude: 163.34 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 350), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Branches & Conditionals (branch: 95), Variable Declarations (core_var_decl: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/parser/parse_expr_tests/array_slicing_tests.rs` (RUST) | Magnitude: 41.34 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Branches & Conditionals (branch: 19), Test Assertions (test: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/semantic.rs` -> **chadsec1** (80.5% isolated ownership) | Magnitude: 506.04
- `src/semantic/blackbox_tests/const_tests.rs` -> **ChadSec** (100.0% isolated ownership) | Magnitude: 446.72
- `src/parser/blackbox_tests/while_stmt_tests.rs` -> **ChadSec** (100.0% isolated ownership) | Magnitude: 430.6
- `src/semantic/blackbox_tests/ownership_tests.rs` -> **ChadSec** (100.0% isolated ownership) | Magnitude: 391.26
- `src/transpiler.rs` -> **ChadSec** (100.0% isolated ownership) | Magnitude: 351.56

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/parser.rs` -> **Severity: 12.928** (Bridge: 0.1319 * Flux: 97.9862%)
- `src/parser/parse_expr_tests.rs` -> **Severity: 10.541** (Bridge: 0.1145 * Flux: 92.0451%)
- `src/semantic.rs` -> **Severity: 5.26** (Bridge: 0.0747 * Flux: 70.3996%)
- `src/semantic/blackbox_tests.rs` -> **Severity: 2.399** (Bridge: 0.1574 * Flux: 15.2401%)
- `src/parser/helpers.rs` -> **Severity: 0.484** (Bridge: 0.0048 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/ast/types.rs` -> **Severity: 23.771** (Embedded: 0.3945 * Error Risk: 60.2551%)
- `src/ast/int_literal_value.rs` -> **Severity: 18.731** (Embedded: 0.3263 * Error Risk: 57.3963%)
- `src/semantic/blackbox_tests.rs` -> **Severity: 14.582** (Embedded: 0.287 * Error Risk: 50.8123%)
- `src/parser.rs` -> **Severity: 14.036** (Embedded: 0.2342 * Error Risk: 59.9449%)
- `src/parser/blackbox_tests.rs` -> **Severity: 12.101** (Embedded: 0.2573 * Error Risk: 47.0341%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/parser/blackbox_tests.rs` -> **Severity: 9193.336** (Blast Radius: 118.2 * Doc Risk: 77.7778%)
- `src/ast/types.rs` -> **Severity: 8417.118** (Blast Radius: 95.394 * Doc Risk: 88.2353%)
- `src/semantic/blackbox_tests.rs` -> **Severity: 6999.31** (Blast Radius: 76.454 * Doc Risk: 91.5493%)
- `src/parser/parse_expr_tests.rs` -> **Severity: 6326.8** (Blast Radius: 63.268 * Doc Risk: 100.0%)
- `src/ast/int_literal_value.rs` -> **Severity: 3114.12** (Blast Radius: 51.902 * Doc Risk: 60.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 11930 call pairs -- scoped 30.3%, unique 0.0%, ambiguous 5.1%, external 64.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 11930 | 30.3% | 0.0% | 5.1% | 64.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 99 source files by call graph, 0 headers by include count, 8 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/semantic.rs` | 31 | 394 | 398 |
| `src/semantic/blackbox_tests.rs` | 29 | 391 | 30 |
| `src/parser/blackbox_tests.rs` | 26 (+1 possible) | 259 | 172 |
| `src/ast/types.rs` | 15 | 51 | 47 |
| `src/ast/int_literal_value.rs` | 10 | 59 | 6 |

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
