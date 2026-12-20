# ARCHITECTURAL_BRIEF: rust-analyzer
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/rust-lang/rust-analyzer.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1428 analyzed artifact(s), 448213 LOC.
- **Load-bearing artifact:** `crates/syntax/src/ast.rs` -- 371 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `crates/hir/src/lib.rs` -- pulls in 285 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `crates/hir/src/lib.rs` at magnitude 3336.16 (structural weight, not risk).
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
| Total Artifacts | 2262 |
| Analyzed Artifacts (Scanned) | 1428 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 834 |
| Total LOC | 448213 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 63.1% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4968 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1422 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 46.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.383 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 21 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 1239 | 440085 | 86.8% |
| PLAINTEXT | 103 | 0 | 7.2% |
| TYPESCRIPT | 27 | 6076 | 1.9% |
| MARKDOWN | 21 | 0 | 1.5% |
| YAML | 11 | 837 | 0.8% |
| HTML | 11 | 516 | 0.8% |
| JSON | 10 | 465 | 0.7% |
| XML | 2 | 0 | 0.1% |
| DOCKERFILE | 1 | 5 | 0.1% |
| JAVASCRIPT | 1 | 120 | 0.1% |
| SHELL | 1 | 20 | 0.1% |
| PYTHON | 1 | 89 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1428 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 30%, Large Core Modules (3) 15%, Large Core Modules 14%, Generic / Templated Code Files 9%, State Mutators Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1304 | 91.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 124 | 8.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 834*

**Composition by Extension & Reason:**
- `.rast`: 507x Excluded (Unsupported Extension: '.rast')
- `.rs`: 193x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Machine-Generated Source Code Signature: 3862 LOC), 1x Excluded (Machine-Generated Source Code Signature: 19605 LOC)
- `.toml`: 48x Unsupported Format (.toml), 4x Excluded (Unsupported Extension: '.toml'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 27x Excluded (ignored directory: docs)
- `.html`: 4x Excluded (Saturation: Line 53 exceeds 500 chars), 2x Excluded (Saturation: Line 54 exceeds 500 chars), 2x Excluded (Saturation: Line 44 exceeds 500 chars)
- `no_extension`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable), 1x Excluded (Embedded Array/Matrix Payload: 8237 commas in 561 LOC)
- `.json`: 3x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 6421 LOC), 1x Excluded (Massive Static Asset Blob: 12817 LOC)
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.ungram`: 2x Excluded (Unsupported Extension: '.ungram')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.1 | 7.0 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.7 | 30.5 | 48.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 15.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 25.7 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 29.1 | 28.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 3.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 13.4 | 0.9 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 11.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 77.7 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1259 | 259 | 2 | `crates/hir-def/src/expr_store/lower/format_args.rs` |
| cleanup | 187 | 75 | 0 | `crates/ide-db/src/text_edit.rs` |
| guards | 9725 | 840 | 18 | `crates/syntax/src/ast/syntax_factory/constructors.rs` |
| danger | 6249 | 518 | 11 | `crates/ide/src/hover/tests.rs` |
| concurrency | 974 | 132 | 0 | `editors/code/src/commands.ts` |
| connectivity | 19359 | 947 | 35 | `crates/hir/src/lib.rs` |
| io | 174 | 68 | 0 | `editors/code/src/bootstrap.ts` |
| crypto | 0 | 0 | 0 | - |
| ipc | 7 | 7 | 0 | `.github/actions/github-release/Dockerfile` |
| time | 39 | 23 | 0 | `lib/lsp-server/src/lib.rs` |
| serialization | 54 | 22 | 0 | `lib/smol_str/tests/test.rs` |
| regex | 58 | 12 | 0 | `editors/code/src/config.ts` |
| events | 655 | 117 | 0 | `crates/hir-ty/src/method_resolution/probe.rs` |
| tests | 9306 | 594 | 18 | `crates/parser/test_data/generated/runner.rs` |
| docs | 15243 | 723 | 29 | `crates/rust-analyzer/src/config.rs` |
| debt | 1858 | 428 | 3 | `crates/hir/src/lib.rs` |
| mutation | 45356 | 1012 | 83 | `crates/ide-assists/src/handlers/extract_function.rs` |
| dead_code | 1926 | 414 | 3 | `crates/parser/src/grammar/expressions/atom.rs` |
| credential | 2 | 1 | 0 | `.github/workflows/release.yaml` |
| threat | 12 | 5 | 0 | `crates/ide/src/hover/tests.rs` |
| ml_ai | 111 | 32 | 0 | `crates/hir-ty/src/mir/eval.rs` |
| ui | 8 | 2 | 0 | `editors/code/src/commands.ts` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `editors/code/src/bootstrap.ts` (Hits: 11)
- `crates/rust-analyzer/tests/slow-tests/support.rs` (Hits: 7)
- `xtask/src/dist.rs` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **ast.rs** (`crates/syntax/src/ast.rs`) — 371 inbound connections
2. **autoderef.rs** (`crates/hir-ty/src/autoderef.rs`) — 219 inbound connections
3. **lib.rs** (`crates/ide-db/src/lib.rs`) — 208 inbound connections
4. **lib.rs** (`crates/syntax/src/lib.rs`) — 205 inbound connections
5. **lib.rs** (`crates/parser/src/lib.rs`) — 183 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`crates/hir/src/lib.rs`) — 285 outbound dependencies
2. **lib.rs** (`crates/ide/src/lib.rs`) — 199 outbound dependencies
3. **interner.rs** (`crates/hir-ty/src/next_solver/interner.rs`) — 160 outbound dependencies
4. **lib.rs** (`crates/ide-assists/src/lib.rs`) — 152 outbound dependencies
5. **lower.rs** (`crates/hir-ty/src/lower.rs`) — 145 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `exec_intrinsic` **(Many-Argument Workhorses)** (@ `crates/hir-ty/src/mir/eval/shim.rs`) -> Impact: **618.1** | LOC: 783
- `classify_name_ref` **(Many-Argument Workhorses)** (@ `crates/ide-completion/src/context/analysis.rs`) -> Impact: **474.3** | LOC: 814
- `lower_expr_to_place_without_adjust` **(Many-Argument Workhorses)** (@ `crates/hir-ty/src/mir/lower.rs`) -> Impact: **413.0** | LOC: 925
- `hir_fmt` **(Many-Argument Workhorses)** (@ `crates/hir-ty/src/display.rs`) -> Impact: **319.4** | LOC: 533
- `eval_rvalue` **(Many-Argument Workhorses)** (@ `crates/hir-ty/src/mir/eval.rs`) -> Impact: **279.0** | LOC: 500
- `infer_expr_inner` **(Many-Argument Workhorses)** (@ `crates/hir-ty/src/infer/expr.rs`) -> Impact: **221.0** | LOC: 753
- `run_inference` **(Many-Argument Workhorses)** (@ `crates/rust-analyzer/src/cli/analysis_stats.rs`) -> Impact: **193.8** | LOC: 368
- `pattern_match_inner` **(Many-Argument Workhorses)** (@ `crates/hir-ty/src/mir/lower/pattern_matching.rs`) -> Impact: **191.7** | LOC: 395
- `match_loop_inner` **(Many-Argument Workhorses)** (@ `crates/mbe/src/expander/matcher.rs`) -> Impact: **175.7** | LOC: 258
  * *Intent:* /// comments of this function. /// /// # Parameters /// /// - `src`: the current token of the parser. /// - `stack`: the "parent" frames of the token ...
- `exec_extern_c` **(Many-Argument Workhorses)** (@ `crates/hir-ty/src/mir/eval/shim.rs`) -> Impact: **172.2** | LOC: 163

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `crates/ide-assists/src/handlers` | 134 | 19918.16 | 7.43% | 9.1% |
| `crates/ide/src` | 43 | 9476.76 | 7.72% | 8.19% |
| `crates/hir/src` | 11 | 7894.24 | 10.47% | 27.94% |
| `crates/hir-ty/src` | 29 | 7150.54 | 8.7% | 17.71% |
| `crates/hir-def/src` | 20 | 6003.48 | 9.34% | 16.66% |
| `editors/code/src` | 19 | 4119.86 | 50.08% | 24.24% |
| `crates/hir-ty/src/mir` | 5 | 3773.58 | 16.8% | 7.3% |
| `crates/ide-db/src` | 23 | 3766.08 | 8.67% | 14.42% |
| `crates/hir-ty/src/next_solver` | 21 | 3744.18 | 7.16% | 29.03% |
| `crates/rust-analyzer/src` | 19 | 3533.14 | 9.65% | 8.7% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `crates/parser/test_data/parser/ok/0031_extern.rs` -> **100.0%** Exposure
- `crates/paths/src/lib.rs` -> **100.0%** Exposure
- `crates/syntax/src/ast/generated/tokens.rs` -> **100.0%** Exposure
- `crates/parser/test_data/parser/ok/0051_parameter_attrs.rs` -> **99.999%** Exposure
- `crates/syntax/test_data/parser/fuzz-failures/0000.rs` -> **99.9931%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `crates/ide-assists/src/utils/gen_trait_fn_body.rs` -> **100.0%** Exposure
- `crates/ide-assists/src/utils/ref_field_expr.rs` -> **100.0%** Exposure
- `crates/syntax-bridge/src/prettify_macro_expansion.rs` -> **100.0%** Exposure
- `lib/smol_str/src/gdb_smolstr_printer.py` -> **100.0%** Exposure
- `crates/ide-db/src/syntax_helpers/format_string_exprs.rs` -> **99.9999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `crates/hir/src/lib.rs` -> **0** Orphaned Functions | **87** Duplicates
- `crates/hir-ty/src/next_solver/infer/mod.rs` -> **63** Orphaned Functions | **0** Duplicates
- `crates/syntax/src/ast/generated/tokens.rs` -> **0** Orphaned Functions | **60** Duplicates
- `crates/test-utils/src/minicore.rs` -> **37** Orphaned Functions | **18** Duplicates
- `crates/ide-assists/src/handlers/extract_struct_from_enum_variant.rs` -> **35** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `19407` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `crates/hir/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 10.457)
- **Top Global Matches:** file_cluster_0: 10.457, file_cluster_15: 12.426, file_cluster_12: 12.648
- **Magnitude:** 3336.16 | **LOC:** 7283 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 48.0%
- **Blast Radius:** changing it is visible to **146** in-repo importer(s); it depends on **285**; blast radius 5.548; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (90.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.5%)
- **Documentation Coverage:** 86.1671% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diagnostics` **(Many-Argument Workhorses)** (Impact: 140.1)
    * *Intent:* /// Fills `acc` with the module's diagnostics.
  * `diagnostics` **(Many-Argument Workhorses)** (Impact: 138.4)
  * `fn_ptr_type` **(Generic / Templated Code)** (Impact: 22.7)
  * `iterate_method_candidates_split_inherent` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* /// Allows you to treat inherent and non-inherent methods differently. /// /// Note that inherent me...
  * `contains_reference` **(Generic / Templated Code)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 64 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 639`, Structural Keywords (return/def/void/export) `structural_boundaries: 1091`, Calls & Signatures With Arguments `args: 819`, Function Declarations `func_start: 589`, Class / Struct Declarations `class_start: 90`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 101`, FIXME / HACK Markers `fragile_debt: 33`, Duplicated Logic `duplicate_logic: 87`
* *Architecture:* Public / Exported Surface `api: 592`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 181`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.548
  * `Betweenness (structural):` 0.036256 | `Closeness (structural):` 0.234
  * `Imports (Out-Degree: 101):` attrs, db, diagnostics, display, from_id, has_source, semantics, source_analyzer...
  * `Imported By (In-Degree: 146):` (Excluded from Brief to save tokens)

### `crates/hir-ty/src/mir/eval.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.09)
- **Top Global Matches:** file_cluster_4: 8.09, file_cluster_6: 9.909, file_cluster_0: 14.001
- **Magnitude:** 1968.76 | **LOC:** 3193 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **127**; blast radius 0.529; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (78.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.9%), Guard Balance (formerly Safety Score) (53.8%)
- **Documentation Coverage:** 95.3271% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eval_rvalue` **(Many-Argument Workhorses)** (Impact: 279.0)
  * `rec` **(Many-Argument Workhorses)** (Impact: 103.3)
  * `create_memory_map` **(Many-Argument Workhorses)** (Impact: 91.3)
  * `interpret_mir` **(Many-Argument Workhorses)** (Impact: 80.2)
  * `patch_addresses` **(Many-Argument Workhorses)** (Impact: 80.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 88 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *State Mutation (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 539`, Structural Keywords (return/def/void/export) `structural_boundaries: 637`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 106`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 12`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 22`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.529
  * `Betweenness (structural):` 0.024104 | `Closeness (structural):` 0.192045
  * `Imports (Out-Degree: 46):` shim, tests, Address::*, IntervalOrOwned::*, base_db::Crate, base_db::target::TargetLoadError, crate::CallableDefId, crate::ComplexMemoryMap...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `crates/hir-ty/src/display.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.657)
- **Top Global Matches:** file_cluster_4: 7.657, file_cluster_6: 11.737, file_cluster_0: 11.786
- **Magnitude:** 1620.82 | **LOC:** 2489 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 54.5%
- **Blast Radius:** changing it is visible to **74** in-repo importer(s); it depends on **114**; blast radius 1.45; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.8%), Connectivity (formerly Api Exposure) (59.4%), Mutation Surface (formerly State Flux) (54.5%)
- **Documentation Coverage:** 80.4124% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hir_fmt` **(Many-Argument Workhorses)** (Impact: 319.4)
  * `write_bounds_like_dyn_trait` **(Many-Argument Workhorses)** (Impact: 157.2)
  * `render_const_scalar_inner` **(Many-Argument Workhorses)** (Impact: 148.4)
  * `hir_fmt` **(Many-Argument Workhorses)** (Impact: 132.1)
  * `hir_fmt` **(Many-Argument Workhorses)** (Impact: 127.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 570`, Structural Keywords (return/def/void/export) `structural_boundaries: 401`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 52`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 13`
* *Architecture:* Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 47`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.45
  * `Betweenness (structural):` 0.007244 | `Closeness (structural):` 0.211323
  * `Imports (Out-Degree: 47):` TyKind, base_db::Crate, base_db::FxIndexMap, crate::CallableDefId, crate::FnAbi, crate::ImplTraitId, crate::InferenceResult, crate::MemoryMap...
  * `Imported By (In-Degree: 74):` (Excluded from Brief to save tokens)

### `crates/rust-analyzer/src/handlers/request.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.12)
- **Top Global Matches:** file_cluster_4: 6.12, file_cluster_6: 9.748, file_cluster_16: 12.056
- **Magnitude:** 1435.28 | **LOC:** 2712 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **112**; blast radius 0.182; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (69.5%), Guard Balance (formerly Safety Score) (51.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.6%)
- **Documentation Coverage:** 99.3289% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_rustfmt` **(Many-Argument Workhorses)** (Impact: 83.8)
  * `handle_runnables` **(Many-Argument Workhorses)** (Impact: 50.4)
  * `handle_will_rename_files` **(Compute Cores)** (Impact: 50.0)
  * `handle_completion_resolve` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `handle_code_action` **(Many-Argument Workhorses)** (Impact: 37.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 442`, Structural Keywords (return/def/void/export) `structural_boundaries: 663`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 84`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 76`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 65`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 13`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.182
  * `Betweenness (structural):` 9.7e-05 | `Closeness (structural):` 0.008331
  * `Imports (Out-Degree: 41):` anyhow::Context, base64::Engine, base64::prelude::BASE64_STANDARD, crate::config::ClientCommandsConfig, crate::config::Config, crate::config::HoverActionsConfig, crate::config::RustfmtConfig, crate::config::WorkspaceSymbolConfig...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/hir/src/semantics.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.235)
- **Top Global Matches:** file_cluster_0: 8.235, file_cluster_15: 10.511, file_cluster_10: 10.585
- **Magnitude:** 1387.9 | **LOC:** 2786 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 29.4%
- **Blast Radius:** changing it is visible to **103** in-repo importer(s); it depends on **140**; blast radius 2.172; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.6%), Guard Balance (formerly Safety Score) (50.2%)
- **Documentation Coverage:** 75.8427% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `descend_into_macros_impl` **(Many-Argument Workhorses)** (Impact: 103.9)
  * `locals_used` **(Many-Argument Workhorses)** (Impact: 41.0)
  * `analyze_impl` **(Many-Argument Workhorses)** (Impact: 31.8)
  * `is_inside_unsafe` **(Compute Cores)** (Impact: 31.8)
    * *Intent:* /// Returns `true` if the `node` is inside an `unsafe` context.
  * `descend_node_into_attributes` **(Defensive Guards)** (Impact: 25.7)
    * *Intent:* /// Maps a node down by mapping its first and last token down.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 36 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 294`, Structural Keywords (return/def/void/export) `structural_boundaries: 520`, Calls & Signatures With Arguments `args: 373`, Function Declarations `func_start: 196`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 49`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 23`
* *Architecture:* Public / Exported Surface `api: 178`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 102`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.172
  * `Betweenness (structural):` 0.011474 | `Closeness (structural):` 0.224775
  * `Imports (Out-Degree: 60):` child_by_source, source_to_def, base_db::FxIndexSet, crate::Adjust, crate::Adjustment, crate::Adt, crate::AnyFunctionId, crate::AutoBorrow...
  * `Imported By (In-Degree: 103):` (Excluded from Brief to save tokens)

### `crates/ide-assists/src/handlers/extract_function.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.385)
- **Top Global Matches:** file_cluster_0: 8.385, file_cluster_13: 8.694, file_cluster_15: 9.038
- **Magnitude:** 1325.7 | **LOC:** 6541 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 70.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **61**; blast radius 0.315; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.4%), Connectivity (formerly Api Exposure) (64.4%), Guard Balance (formerly Safety Score) (48.6%), Mutation Surface (formerly State Flux) (15.0%)
- **Documentation Coverage:** 95.2632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `analyze_container` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `extract_function` **(Many-Argument Workhorses)** (Impact: 55.7)
    * *Intent:* // -> // ``` // fn main() { // let n = 1; // fun_name(n); // let g = 3; // } // // fn $0fun_name(n: ...
  * `make_call` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `make_body` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `fix_param_usages` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* /// change all usages to account for added `&`/`&mut` for some params
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 254`, Structural Keywords (return/def/void/export) `structural_boundaries: 443`, Calls & Signatures With Arguments `args: 685`, Function Declarations `func_start: 589`, Class / Struct Declarations `class_start: 100`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 35`, Commented-Out Code `dead_code: 11`, FIXME / HACK Markers `fragile_debt: 10`
* *Architecture:* Public / Exported Surface `api: 148`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 68`, Test Assertions `test: 148`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.315
  * `Betweenness (structural):` 0.003864 | `Closeness (structural):` 0.176842
  * `Imports (Out-Degree: 36):` ast::make, core::ops::ControlFlow, crate::AssistId, crate::assist_context::AssistContext, crate::assist_context::Assists, crate::assist_context::TreeMutator, crate::tests::check_assist, crate::tests::check_assist_not_applicable...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `crates/hir-ty/src/mir/eval/shim.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.198)
- **Top Global Matches:** file_cluster_3: 8.198, file_cluster_8: 28.611, file_cluster_6: 41.711
- **Magnitude:** 1280.94 | **LOC:** 1525 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **43**; blast radius 0.224; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.4%), Guard Balance (formerly Safety Score) (51.6%), Debt Markers (formerly Tech Debt) (27.3%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exec_intrinsic` **(Many-Argument Workhorses)** (Impact: 618.1)
  * `exec_extern_c` **(Many-Argument Workhorses)** (Impact: 172.2)
  * `exec_atomic_intrinsic` **(Many-Argument Workhorses)** (Impact: 138.7)
  * `detect_and_exec_special_function` **(Many-Argument Workhorses)** (Impact: 52.1)
  * `exec_alloc_fn` **(Many-Argument Workhorses)** (Impact: 51.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 381`, Structural Keywords (return/def/void/export) `structural_boundaries: 456`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 12`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 14`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.224
  * `Betweenness (structural):` 0.000472 | `Closeness (structural):` 0.146619
  * `Imports (Out-Degree: 19):` simd, EvalLangItem::*, crate::InferenceResult, crate::display::DisplayTarget, crate::drop::DropGlue, crate::drop::has_drop_glue, crate::mir::eval::Address, crate::mir::eval::AdtId...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/hir-ty/src/mir/lower.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.028)
- **Top Global Matches:** file_cluster_4: 7.028, file_cluster_6: 11.65, file_cluster_0: 11.846
- **Magnitude:** 1172.32 | **LOC:** 2341 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 46.2%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **133**; blast radius 0.419; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.1%), Mutation Surface (formerly State Flux) (69.9%), Guard Balance (formerly Safety Score) (51.6%)
- **Documentation Coverage:** 87.3239% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lower_expr_to_place_without_adjust` **(Many-Argument Workhorses)** (Impact: 413.0)
  * `lower_block_to_place` **(Many-Argument Workhorses)** (Impact: 51.5)
  * `lower_params_and_bindings` **(Many-Argument Workhorses)** (Impact: 48.4)
  * `pretty_print` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `mir_body_for_closure_query` **(Many-Argument Workhorses)** (Impact: 40.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 49 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 454`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 80`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 10`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 21`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.419
  * `Betweenness (structural):` 0.001705 | `Closeness (structural):` 0.202714
  * `Imports (Out-Degree: 44):` as_place, pattern_matching, tests, base_db::Crate, crate::Adjust, crate::Adjustment, crate::AutoBorrow, crate::CallableDefId...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `crates/hir/src/source_analyzer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.972)
- **Top Global Matches:** file_cluster_4: 8.972, file_cluster_0: 10.099, file_cluster_16: 10.406
- **Magnitude:** 1160.0 | **LOC:** 2014 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 58.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **113**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.0%), Guard Balance (formerly Safety Score) (48.2%), Connectivity (formerly Api Exposure) (30.5%)
- **Documentation Coverage:** 97.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_path` **(Many-Argument Workhorses)** (Impact: 154.9)
  * `resolve_hir_path_` **(Many-Argument Workhorses)** (Impact: 70.7)
  * `resolve_offset_of_field` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `resolve_record_field` **(Stateful Encapsulated Methods)** (Impact: 36.2)
  * `resolve_hir_path_qualifier` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* /// Resolves a path where we know it is a qualifier of another path. /// /// For example, if we have...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 350`, Structural Keywords (return/def/void/export) `structural_boundaries: 394`, Calls & Signatures With Arguments `args: 183`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 12`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 23`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.000326 | `Closeness (structural):` 0.179983
  * `Imports (Out-Degree: 49):` crate::Adt, crate::AnyFunctionId, crate::AssocItem, crate::BindingMode, crate::BuiltinAttr, crate::BuiltinType, crate::Callable, crate::Const...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/hir-def/src/expr_store/lower.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.607)
- **Top Global Matches:** file_cluster_4: 8.607, file_cluster_0: 9.505, file_cluster_15: 9.554
- **Magnitude:** 1132.98 | **LOC:** 2961 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 53.8%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **123**; blast radius 0.913; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.1%), Mutation Surface (formerly State Flux) (65.5%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe_collect_expr` **(Many-Argument Workhorses)** (Impact: 112.2)
    * *Intent:* /// Returns `None` if and only if the expression is `#[cfg]`d out.
  * `collect_pat` **(Many-Argument Workhorses)** (Impact: 70.2)
  * `lower_body` **(Many-Argument Workhorses)** (Impact: 54.1)
  * `maybe_collect_expr_as_pat` **(Many-Argument Workhorses)** (Impact: 51.7)
  * `lower_type_ref` **(Many-Argument Workhorses)** (Impact: 28.1)
    * *Intent:* /// Converts an `ast::TypeRef` to a `hir::TypeRef`.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 43 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 248`, Structural Keywords (return/def/void/export) `structural_boundaries: 732`, Calls & Signatures With Arguments `args: 274`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 114`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 14`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 60`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.913
  * `Betweenness (structural):` 0.001732 | `Closeness (structural):` 0.177014
  * `Imports (Out-Degree: 41):` asm, format_args, generics, path, base_db::FxIndexSet, cfg::CfgOptions, crate::AdtId, crate::BlockId...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `crates/ide-completion/src/context/analysis.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.073)
- **Top Global Matches:** file_cluster_6: 8.073, file_cluster_4: 10.352, file_cluster_9: 17.25
- **Magnitude:** 1099.64 | **LOC:** 2116 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 78.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **64**; blast radius 0.284; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.0%), Guard Balance (formerly Safety Score) (48.6%), Mutation Surface (formerly State Flux) (29.6%)
- **Documentation Coverage:** 60.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `classify_name_ref` **(Many-Argument Workhorses)** (Impact: 474.3)
  * `expected_type_and_name` **(Many-Argument Workhorses)** (Impact: 113.8)
    * *Intent:* /// Calculate the expected type and name of the cursor position.
  * `expand` **(Many-Argument Workhorses)** (Impact: 100.5)
  * `analyze` **(Many-Argument Workhorses)** (Impact: 80.6)
    * *Intent:* /// Fill the completion context, this is what does semantic reasoning about the surrounding context ...
  * `pattern_context_for` **(Many-Argument Workhorses)** (Impact: 34.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 315`, Structural Keywords (return/def/void/export) `structural_boundaries: 418`, Calls & Signatures With Arguments `args: 225`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 36`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.284
  * `Betweenness (structural):` 9.7e-05 | `Closeness (structural):` 0.079692
  * `Imports (Out-Degree: 24):` crate::completions::postfix::is_in_condition, crate::context::AttrCtx, crate::context::BreakableKind, crate::context::COMPLETION_MARKER, crate::context::CompletionAnalysis, crate::context::DotAccess, crate::context::DotAccessExprCtx, crate::context::DotAccessKind...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/hir-ty/src/lower.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.69)
- **Top Global Matches:** file_cluster_0: 7.69, file_cluster_16: 9.117, file_cluster_4: 10.007
- **Magnitude:** 1037.94 | **LOC:** 2681 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 51.9%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **145**; blast radius 1.653; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.3%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (67.7%), Guard Balance (formerly Safety Score) (53.0%)
- **Documentation Coverage:** 87.027% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_type_param_assoc_type_shorthand` **(Many-Argument Workhorses)** (Impact: 76.3)
    * *Intent:* /// Predicates for `param_id` of the form `P: SomeTrait`. If /// `assoc_name` is provided, only retu...
  * `lower_dyn_trait` **(Many-Argument Workhorses)** (Impact: 60.2)
  * `generic_predicates` **(Many-Argument Workhorses)** (Impact: 46.4)
    * *Intent:* /// Resolve the where clause(s) of an item with generics, /// with a given filter
  * `query` **(Compute Cores)** (Impact: 25.9)
  * `supertraits_info` **(Compute Cores)** (Impact: 25.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 39 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 497`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 96`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 22`
* *Architecture:* Public / Exported Surface `api: 100`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 93`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.653
  * `Betweenness (structural):` 0.00261 | `Closeness (structural):` 0.220164
  * `Imports (Out-Degree: 35):` diagnostics, path, arrayvec::ArrayVec, crate::FnAbi, crate::ImplTraitId, crate::TyLoweringDiagnostic, crate::TyLoweringDiagnosticKind, crate::consteval::intern_const_ref...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `crates/rust-analyzer/src/lsp/to_proto.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.418)
- **Top Global Matches:** file_cluster_12: 7.418, file_cluster_16: 8.342, file_cluster_4: 8.928
- **Magnitude:** 1013.48 | **LOC:** 3091 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **95**; blast radius 0.232; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.6%), Mutation Surface (formerly State Flux) (44.6%), Connectivity (formerly Api Exposure) (34.5%)
- **Documentation Coverage:** 97.2028% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `completion_item` **(Many-Argument Workhorses)** (Impact: 139.0)
  * `code_lens` **(Many-Argument Workhorses)** (Impact: 54.1)
  * `merge_text_and_snippet_edits` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `semantic_tokens` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `inlay_hint` **(Many-Argument Workhorses)** (Impact: 31.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 396`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 76`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 11`, Test Assertions `test: 33`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.232
  * `Betweenness (structural):` 0.000591 | `Closeness (structural):` 0.012236
  * `Imports (Out-Degree: 44):` a, b, c, base64::Engine, base64::prelude::BASE64_STANDARD, crate::bar, crate::config::CallInfoConfig, crate::config::ClientCommandsConfig...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `crates/hir-ty/src/infer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.617)
- **Top Global Matches:** file_cluster_0: 7.617, file_cluster_16: 10.424, file_cluster_15: 10.501
- **Magnitude:** 985.04 | **LOC:** 2254 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **128**; blast radius 2.094; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.0%), Connectivity (formerly Api Exposure) (58.9%)
- **Documentation Coverage:** 86.4734% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_variant` **(Many-Argument Workhorses)** (Impact: 117.2)
  * `resolve_all` **(Compute Cores)** (Impact: 41.8)
    * *Intent:* // FIXME: This function should be private in module. It is currently only used in the consteval, sin...
  * `struct_tail_with_normalize` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* /// Returns the deeply last field of nested structures, or the same type if /// not a structure at a...
  * `infer_query_with_inspect` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `collect_fn` **(Many-Argument Workhorses)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 161`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 88`, FIXME / HACK Markers `fragile_debt: 30`
* *Architecture:* Public / Exported Surface `api: 130`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 230`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.094
  * `Betweenness (structural):` 0.010392 | `Closeness (structural):` 0.23974
  * `Imports (Out-Degree: 51):` autoderef, cast, closure, coerce, diagnostics, expr, fallback, mutability...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `crates/rust-analyzer/src/config.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.236)
- **Top Global Matches:** file_cluster_0: 7.236, file_cluster_15: 9.357, file_cluster_13: 9.539
- **Magnitude:** 973.24 | **LOC:** 4368 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 23.5%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **79**; blast radius 0.593; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.0%), Guard Balance (formerly Safety Score) (47.8%)
- **Documentation Coverage:** 95.4023% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `apply_change_with_sink` **(Many-Argument Workhorses)** (Impact: 47.0)
    * *Intent:* // FIXME @alibektas : Server's health uses error sink but in other places it is not used atm. /// Ch...
  * `inlay_hints` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `cargo` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `lens` **(Compute Cores)** (Impact: 17.9)
  * `completion` **(Many-Argument Workhorses)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 388`, Calls & Signatures With Arguments `args: 215`, Function Declarations `func_start: 149`, Class / Struct Declarations `class_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 184`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 677`, Test Assertions `test: 29`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.593
  * `Betweenness (structural):` 0.00285 | `Closeness (structural):` 0.01991
  * `Imports (Out-Degree: 39):` patch_old_style, _config_data, _default_str, _default_val, _impl_for_config_data, cfg::CfgAtom, cfg::CfgDiff, crate::diagnostics::DiagnosticsMapConfig...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `crates/hir-def/src/nameres/collector.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.024)
- **Top Global Matches:** file_cluster_4: 7.024, file_cluster_6: 7.649, file_cluster_15: 14.228
- **Magnitude:** 964.22 | **LOC:** 2839 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **131**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.1%), Guard Balance (formerly Safety Score) (50.8%)
- **Documentation Coverage:** 75.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `push_res_and_update_glob_vis` **(Many-Argument Workhorses)** (Impact: 89.8)
  * `collect` **(Many-Argument Workhorses)** (Impact: 75.5)
  * `resolve_macros` **(Many-Argument Workhorses)** (Impact: 71.2)
  * `record_resolved_import` **(Many-Argument Workhorses)** (Impact: 48.7)
  * `seed_with_top_level` **(Compute Cores)** (Impact: 42.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 55 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 227`, Structural Keywords (return/def/void/export) `structural_boundaries: 444`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 102`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 16`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 107`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.166817
  * `Imports (Out-Degree: 44):` base_db::BuiltDependency, base_db::Crate, base_db::CrateOrigin, base_db::LangCrateOrigin, cfg::CfgAtom, cfg::CfgExpr, cfg::CfgOptions, crate::AdtId...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/hir-def/src/attrs.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.535)
- **Top Global Matches:** file_cluster_0: 8.535, file_cluster_4: 8.733, file_cluster_15: 9.042
- **Magnitude:** 920.98 | **LOC:** 1695 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **67**; blast radius 1.316; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.4%), Guard Balance (formerly Safety Score) (53.9%)
- **Documentation Coverage:** 94.8454% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_repr_tt` **(Defensive Guards)** (Impact: 36.9)
  * `match_attr_flags` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `find_ast_range` **(Compute Cores)** (Impact: 27.0)
  * `derive_info` **(Defensive Guards)** (Impact: 26.6)
  * `derive_info` **(Defensive Guards)** (Impact: 24.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 384`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 113`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 48`, Test Assertions `test: 14`, Immutability (const/readonly/final) `immutability_locks: 51`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.316
  * `Betweenness (structural):` 0.004649 | `Closeness (structural):` 0.227768
  * `Imports (Out-Degree: 31):` base_db::Crate, cfg::CfgExpr, cfg::CfgOptions, crate::AdtId, crate::AstIdLoc, crate::AttrDefId, crate::FieldId, crate::FunctionId...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `crates/hir-ty/src/infer/expr.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.619)
- **Top Global Matches:** file_cluster_4: 6.619, file_cluster_6: 10.448, file_cluster_16: 12.2
- **Magnitude:** 898.38 | **LOC:** 2246 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 64.3%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **88**; blast radius 0.236; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.0%), Mutation Surface (formerly State Flux) (59.4%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 79.0698% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `infer_expr_inner` **(Many-Argument Workhorses)** (Impact: 221.0)
  * `check_call_arguments` **(Many-Argument Workhorses)** (Impact: 81.7)
    * *Intent:* /// Generic function that factors out common logic from function calls, /// method calls and overloa...
  * `infer_block` **(Many-Argument Workhorses)** (Impact: 61.7)
  * `infer_method_call` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `infer_call` **(Many-Argument Workhorses)** (Impact: 27.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 216`, Structural Keywords (return/def/void/export) `structural_boundaries: 362`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 67`, Commented-Out Code `dead_code: 12`, FIXME / HACK Markers `fragile_debt: 20`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Documentation Blocks `doc: 22`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.236
  * `Betweenness (structural):` 9.3e-05 | `Closeness (structural):` 0.173205
  * `Imports (Out-Degree: 35):` crate::Adjust, crate::Adjustment, crate::CallableDefId, crate::DeclContext, crate::DeclOrigin, crate::Rawness, crate::autoderef::InferenceContextAutoderef, crate::consteval...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `crates/hir-ty/src/next_solver/interner.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.892)
- **Top Global Matches:** file_cluster_0: 6.892, file_cluster_5: 9.457, file_cluster_12: 9.808
- **Magnitude:** 890.08 | **LOC:** 2709 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 78.6%
- **Blast Radius:** changing it is visible to **151** in-repo importer(s); it depends on **160**; blast radius 14.897; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (81.1%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.0%), Connectivity (formerly Api Exposure) (70.1%)
- **Documentation Coverage:** 96.7262% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Callbacks & Closures)** (Impact: 25.1)
  * `for_each_relevant_impl` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `unsizing_params_for_adt` **(Defensive Guards)** (Impact: 19.5)
  * `relate` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `attach` **(Generic / Templated Code)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 17 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 25
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 446`, Calls & Signatures With Arguments `args: 286`, Function Declarations `func_start: 198`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 26`, State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 22`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 160`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 27`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.897
  * `Betweenness (structural):` 0.028227 | `Closeness (structural):` 0.298596
  * `Imports (Out-Degree: 39):` IntTy::*, UintTy::*, base_db::Crate, base_db::Nonce, crate::FnAbi, crate::db::HirDatabase, crate::db::InternedCoroutine, crate::db::InternedCoroutineId...
  * `Imported By (In-Degree: 151):` (Excluded from Brief to save tokens)

### `crates/ide/src/hover/tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.428)
- **Top Global Matches:** file_cluster_12: 9.428, file_cluster_7: 9.708, file_cluster_5: 10.862
- **Magnitude:** 882.86 | **LOC:** 11407 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 0.175; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (55.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.6%), Mutation Surface (formerly State Flux) (8.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_actions` **(Defensive Guards)** (Impact: 8.1)
  * `check_hover_range_actions` **(Defensive Guards)** (Impact: 8.0)
  * `check_hover_fields_limit` **(Generic / Templated Code)** (Impact: 3.2)
  * `check_hover_enum_variants_limit` **(Generic / Templated Code)** (Impact: 3.2)
  * `check_assoc_count` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 677`, Function Declarations `func_start: 660`, Class / Struct Declarations `class_start: 356`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 478`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 254`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 157`, Test Assertions `test: 256`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.175
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.08599
  * `Imports (Out-Degree: 10):` Option::Some, b::B, c::C, core::fmt::Debug, core::ops::Deref, crate::HoverConfig, crate::HoverDocFormat, crate::MemoryLayoutHoverConfig...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `editors/code/src/commands.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.996)
- **Top Global Matches:** file_cluster_10: 6.996, file_cluster_15: 7.29, file_cluster_16: 7.764
- **Magnitude:** 880.94 | **LOC:** 1553 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.247; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (86.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (71.8%)
- **Documentation Coverage:** 99.2647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `viewFileUsingTextDocumentContentProvider` **(Stateful Encapsulated Methods)** (Impact: 20.6)
  * `asWorkspaceSnippetEdit` **(Many-Argument Workhorses)** (Impact: 18.0)
  * `node_t` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `revealParentChain` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* * &emsp;|-src\ * &emsp;|- ... * - std * 2. reveal every children of src: * core * alloc\ * &emsp;|-b...
  * `elementToString` **(Defensive Guards)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 264
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 397`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 70`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 54`, Async & Concurrency `concurrency: 159`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.247
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.00333
  * `Imports (Out-Degree: 9):` client, ctx, debug, dependencies_provider, lsp_ext, run, snippets, syntax_tree_provider...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/rust-analyzer/src/cli/analysis_stats.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.021)
- **Top Global Matches:** file_cluster_6: 7.021, file_cluster_4: 10.392, file_cluster_8: 16.117
- **Magnitude:** 877.74 | **LOC:** 1651 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **80**; blast radius 0.188; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.0%), Guard Balance (formerly Safety Score) (52.8%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_inference` **(Many-Argument Workhorses)** (Impact: 193.8)
  * `run_term_search` **(Many-Argument Workhorses)** (Impact: 117.2)
    * *Intent:* /// Invariant: `file_ids` must be sorted and deduped before passing into here
  * `run_body_lowering` **(Many-Argument Workhorses)** (Impact: 103.4)
  * `run` **(Many-Argument Workhorses)** (Impact: 98.7)
  * `run_mir_lowering` **(Many-Argument Workhorses)** (Impact: 39.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 218`, Structural Keywords (return/def/void/export) `structural_boundaries: 374`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 65`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 4`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.188
  * `Betweenness (structural):` 9.2e-05 | `Closeness (structural):` 0.00925
  * `Imports (Out-Degree: 47):` cfg::CfgAtom, cfg::CfgDiff, crate::cli::Verbosity, crate::cli::flags, crate::cli::flags::OutputFormat, crate::cli::full_name_of_item, crate::cli::print_memory_usage, crate::cli::progress_report::ProgressReport...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/syntax/src/ast/syntax_factory/constructors.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.344)
- **Top Global Matches:** file_cluster_5: 7.344, file_cluster_7: 8.625, file_cluster_12: 9.308
- **Magnitude:** 875.68 | **LOC:** 2107 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 94.4%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **21**; blast radius 1.16; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Guard Balance (formerly Safety Score) (76.6%), Connectivity (formerly Api Exposure) (72.1%), Mutation Surface (formerly State Flux) (8.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fn_` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `impl_trait` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `ty_alias` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `item_enum` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `impl_` **(Many-Argument Workhorses)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 16 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 717`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 128`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 160`, Process Exit, Eval & Shell Execution `high_risk_execution: 18`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 126`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 147`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.16
  * `Betweenness (structural):` 0.001657 | `Closeness (structural):` 0.176728
  * `Imports (Out-Degree: 10):` crate::AstNode, crate::NodeOrToken, crate::SyntaxKind, crate::SyntaxNode, crate::SyntaxToken, crate::ast, crate::ast::HasArgList, crate::ast::HasAttrs...
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `crates/syntax/src/ast/make.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.105)
- **Top Global Matches:** file_cluster_12: 8.105, file_cluster_5: 8.246, file_cluster_0: 8.816
- **Magnitude:** 868.48 | **LOC:** 1564 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **29**; blast radius 1.492; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.7%), Guard Balance (formerly Safety Score) (49.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (29.2%)
- **Documentation Coverage:** 96.4578% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fn_` **(Many-Argument Workhorses)** (Impact: 49.0)
  * `impl_trait` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `item_static` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `hacky_block_expr` **(Defensive Guards)** (Impact: 15.2)
    * *Intent:* /// Ideally this function wouldn't exist since it involves manual indenting. /// It differs from `ma...
  * `impl_` **(Defensive Guards)** (Impact: 14.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 307`, Function Declarations `func_start: 195`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 13`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 176`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 29`, Test Assertions `test: 9`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.492
  * `Betweenness (structural):` 0.000757 | `Closeness (structural):` 0.229776
  * `Imports (Out-Degree: 13):` *, quote, crate, crate::AstNode, crate::Parse, crate::SourceFile, crate::SyntaxKind, crate::SyntaxKind::*...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `crates/ide/src/hover/render.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.863)
- **Top Global Matches:** file_cluster_6: 7.863, file_cluster_4: 9.816, file_cluster_9: 16.543
- **Magnitude:** 858.28 | **LOC:** 1432 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **64**; blast radius 0.175; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.6%)
- **Documentation Coverage:** 93.0233% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `definition` **(Many-Argument Workhorses)** (Impact: 148.0)
  * `render_memory_layout` **(Many-Argument Workhorses)** (Impact: 73.6)
  * `try_expr` **(Many-Argument Workhorses)** (Impact: 70.8)
  * `literal` **(Many-Argument Workhorses)** (Impact: 49.9)
  * `closure_ty` **(Many-Argument Workhorses)** (Impact: 27.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 299`, Calls & Signatures With Arguments `args: 125`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 57`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 6`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.175
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.08599
  * `Imports (Out-Degree: 30):` crate::HoverAction, crate::HoverConfig, crate::HoverResult, crate::Markup, crate::MemoryLayoutHoverConfig, crate::MemoryLayoutHoverRenderKind, crate::doc_links::remove_links, crate::doc_links::rewrite_links...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `crates/hir-ty/src/utils.rs` (RUST) | Magnitude: 80.28 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 19), Variable Declarations (core_var_decl: 13)
- `crates/ide-db/src/syntax_helpers/suggest_name.rs` (RUST) | Magnitude: 366.44 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 691), Calls & Signatures With Arguments (args: 183), Function Declarations (func_start: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 121)
- `crates/ide-assists/src/handlers/generate_documentation_template.rs` (RUST) | Magnitude: 411.42 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 796), Documentation Blocks (doc: 216), Calls & Signatures With Arguments (args: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 107)
- `crates/hir-expand/src/builtin/quote.rs` (RUST) | Magnitude: 62.88 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 229), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Calls & Signatures With Arguments (args: 23), Variable Declarations (core_var_decl: 22)
- `crates/ide-completion/src/item.rs` (RUST) | Magnitude: 300.74 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 511), Structural Keywords (return/def/void/export) (structural_boundaries: 124), Documentation Blocks (doc: 124), Public / Exported Surface (api: 69)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `crates/rust-analyzer/src/cli/run_tests.rs` (RUST) | Magnitude: 34.06 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 17)
- `crates/profile/src/stop_watch.rs` (RUST) | Magnitude: 50.48 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `crates/ide/src/child_modules.rs` (RUST) | Magnitude: 19.56 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 12), Comprehensions & Collection Pipelines (comprehensions: 8)
- `crates/ide-assists/src/handlers/convert_comment_from_or_to_doc.rs` (RUST) | Magnitude: 96.2 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 540), Calls & Signatures With Arguments (args: 66), Documentation Blocks (doc: 64), Function Declarations (func_start: 44)
- `crates/ide-assists/src/handlers/convert_comment_block.rs` (RUST) | Magnitude: 69.12 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 230), Calls & Signatures With Arguments (args: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Function Declarations (func_start: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `crates/project-model/src/tests.rs` (RUST) | Magnitude: 80.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 36), snake_case Names (design_snake_case: 33)
- `crates/parser/src/grammar/items/use_item.rs` (RUST) | Magnitude: 35.22 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Commented-Out Code (dead_code: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 9)
- `crates/test-fixture/src/lib.rs` (RUST) | Magnitude: 352.94 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 861), Structural Keywords (return/def/void/export) (structural_boundaries: 240), Variable Declarations (core_var_decl: 123), snake_case Names (design_snake_case: 119)
- `crates/hir-ty/src/tests/opaque_types.rs` (RUST) | Magnitude: 21.08 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Calls & Signatures With Arguments (args: 25), Function Declarations (func_start: 24), Class / Struct Declarations (class_start: 22)
- `crates/hir-def/src/nameres/tests/incremental.rs` (RUST) | Magnitude: 48.9 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 404), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Calls & Signatures With Arguments (args: 34), Function Declarations (func_start: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `crates/ide-assists/src/handlers/replace_method_eager_lazy.rs` (RUST) | Magnitude: 141.2 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 280), Calls & Signatures With Arguments (args: 71), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 59)
- `crates/ide-assists/src/handlers/generate_blanket_trait_impl.rs` (RUST) | Magnitude: 203.72 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 998), Calls & Signatures With Arguments (args: 228), Function Declarations (func_start: 198), Class / Struct Declarations (class_start: 53)
- `crates/syntax/test_data/parser/validation/0037_visibility_in_traits.rs` (RUST) | Magnitude: 5.32 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2)
- `crates/ide-assists/src/handlers/convert_named_struct_to_tuple_struct.rs` (RUST) | Magnitude: 234.5 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 780), Calls & Signatures With Arguments (args: 147), Function Declarations (func_start: 132), Class / Struct Declarations (class_start: 78)
- `crates/project-model/src/toolchain_info/target_data.rs` (RUST) | Magnitude: 27.96 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `crates/proc-macro-srv/proc-macro-test/build.rs` (RUST) | Magnitude: 25.86 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `crates/rust-analyzer/src/diagnostics/flycheck_to_proto.rs` (RUST) | Magnitude: 264.82 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1686), Structural Keywords (return/def/void/export) (structural_boundaries: 97), Variable Declarations (core_var_decl: 71), snake_case Names (design_snake_case: 65)
- `editors/code/src/bootstrap.ts` (TYPESCRIPT) | Magnitude: 237.58 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 228), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Async & Concurrency (concurrency: 50), Branches & Conditionals (branch: 40)
- `crates/hir-ty/src/layout/target.rs` (RUST) | Magnitude: 18.48 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 5), Branches & Conditionals (branch: 4)
- `crates/ide-assists/src/handlers/generate_single_field_struct_from.rs` (RUST) | Magnitude: 95.6 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 892), Calls & Signatures With Arguments (args: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Function Declarations (func_start: 50)
- `crates/parser/test_data/parser/inline/ok/as_precedence.rs` (RUST) | Magnitude: 1.12 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Pointers & Addressing (pointers: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `crates/ide-assists/src/handlers/expand_rest_pattern.rs` (RUST) | Magnitude: 139.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 443), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Calls & Signatures With Arguments (args: 60), Function Declarations (func_start: 51)
- `crates/stdx/src/thread/intent.rs` (RUST) | Magnitude: 44.4 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 107), Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `crates/parser/test_data/parser/inline/err/generic_arg_list_recover_expr.rs` (RUST) | Magnitude: 11.04 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 2)
- `crates/parser/test_data/parser/inline/ok/array_attrs.rs` (RUST) | Magnitude: 10.52 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Test Assertions (test: 1), Global State (globals: 1), Immutability (const/readonly/final) (immutability_locks: 1)
- `crates/parser/test_data/parser/inline/ok/assoc_item_list.rs` (RUST) | Magnitude: 2.72 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `crates/parser/test_data/parser/inline/err/anonymous_static.rs` (RUST) | Magnitude: 10.52 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 1), Variable Declarations (core_var_decl: 1), snake_case Names (design_snake_case: 1)
- `crates/parser/test_data/parser/inline/err/generic_static.rs` (RUST) | Magnitude: 10.52 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 1), Variable Declarations (core_var_decl: 1), snake_case Names (design_snake_case: 1)
- `crates/parser/test_data/parser/inline/ok/anonymous_const.rs` (RUST) | Magnitude: 10.52 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 1), Variable Declarations (core_var_decl: 1), snake_case Names (design_snake_case: 1)
- `crates/hir-ty/src/lower/diagnostics.rs` (RUST) | Magnitude: 24.42 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Documentation Blocks (doc: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8)
- `crates/parser/test_data/parser/err/0051_let_else_right_curly_brace_match.rs` (RUST) | Magnitude: 3.56 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Branches & Conditionals (branch: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `crates/proc-macro-api/src/pool.rs` (RUST) | Magnitude: 38.22 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 13), Branches & Conditionals (branch: 9)
- `crates/profile/src/lib.rs` (RUST) | Magnitude: 14.0 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Documentation Blocks (doc: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Decorators, Annotations & Attributes (decorators: 7)
- `crates/rust-analyzer/src/lsp/from_proto.rs` (RUST) | Magnitude: 87.06 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Branches & Conditionals (branch: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 20)
- `crates/rust-analyzer/src/cli/lsif.rs` (RUST) | Magnitude: 98.64 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 294), Structural Keywords (return/def/void/export) (structural_boundaries: 91), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 44)
- `crates/ide-assists/src/handlers/flip_comma.rs` (RUST) | Magnitude: 46.56 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 20), Calls & Signatures With Arguments (args: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `crates/hir-def/src/macro_expansion_tests/mbe/metavar_expr.rs` (RUST) | Magnitude: 39.78 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 229), Calls & Signatures With Arguments (args: 39), Function Declarations (func_start: 39), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 14)
- `crates/proc-macro-srv/proc-macro-test/imp/src/lib.rs` (RUST) | Magnitude: 55.86 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `xtask/src/codegen/parser_inline_tests.rs` (RUST) | Magnitude: 99.28 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 31)
- `crates/syntax-bridge/src/tests.rs` (RUST) | Magnitude: 15.68 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `crates/hir/src/lib.rs` -> Churn: **90.23%** | Cog Load: 8.5912% | Debt: 98.1421%
- `crates/proc-macro-srv/src/lib.rs` -> Churn: **75.47%** | Cog Load: 6.6627% | Debt: 68.1542%
- `crates/hir-ty/src/next_solver/interner.rs` -> Churn: **75.0%** | Cog Load: 9.9083% | Debt: 81.1193%
- `crates/hir-ty/src/infer.rs` -> Churn: **71.03%** | Cog Load: 12.1022% | Debt: 52.2653%
- `crates/hir-def/src/resolver.rs` -> Churn: **66.41%** | Cog Load: 7.3688% | Debt: 86.6402%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `editors/code/src/commands.ts` -> **jackh726** (100.0% isolated ownership) | Magnitude: 880.94
- `crates/syntax/src/ast/syntax_factory/constructors.rs` -> **bit-aloo** (94.4% isolated ownership) | Magnitude: 875.68
- `crates/syntax/src/ast/make.rs` -> **A4-Tacks** (100.0% isolated ownership) | Magnitude: 868.48
- `crates/ide/src/rename.rs` -> **Lukas Wirth** (100.0% isolated ownership) | Magnitude: 810.6
- `crates/ide/src/syntax_highlighting/highlight.rs` -> **Lukas Wirth** (100.0% isolated ownership) | Magnitude: 602.86

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `crates/ide/src/syntax_highlighting.rs` -> **Severity: 3.607** (Bridge: 0.0371 * Flux: 97.1715%)
- `crates/hir-ty/src/autoderef.rs` -> **Severity: 2.335** (Bridge: 0.0322 * Flux: 72.4138%)
- `crates/hir-ty/src/mir/eval.rs` -> **Severity: 1.896** (Bridge: 0.0241 * Flux: 78.6416%)
- `crates/test-fixture/src/lib.rs` -> **Severity: 1.682** (Bridge: 0.0387 * Flux: 43.465%)
- `crates/ide/src/syntax_highlighting/inject.rs` -> **Severity: 1.503** (Bridge: 0.0169 * Flux: 89.1852%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `crates/syntax/src/ast.rs` -> **Severity: 26.219** (Embedded: 0.3277 * Error Risk: 80.0%)
- `crates/hir-ty/src/autoderef.rs` -> **Severity: 17.3** (Embedded: 0.3258 * Error Risk: 53.1005%)
- `crates/hir-ty/src/next_solver/interner.rs` -> **Severity: 16.683** (Embedded: 0.2986 * Error Risk: 55.8708%)
- `crates/test-utils/src/minicore.rs` -> **Severity: 15.081** (Embedded: 0.3056 * Error Risk: 49.3501%)
- `crates/test-utils/src/lib.rs` -> **Severity: 14.934** (Embedded: 0.2443 * Error Risk: 61.1188%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `crates/syntax/src/ast.rs` -> **Severity: 2231.01** (Blast Radius: 24.789 * Doc Risk: 90.0%)
- `lib/text-size/src/traits.rs` -> **Severity: 1983.675** (Blast Radius: 26.449 * Doc Risk: 75.0%)
- `crates/hir-def/src/lib.rs` -> **Severity: 1982.13** (Blast Radius: 23.627 * Doc Risk: 83.8926%)
- `lib/text-size/src/size.rs` -> **Severity: 1865.64** (Blast Radius: 31.094 * Doc Risk: 60.0%)
- `crates/test-utils/src/minicore.rs` -> **Severity: 1769.738** (Blast Radius: 17.854 * Doc Risk: 99.1228%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 194 literal sites + 9 sites through wrappers = 203
- **`panics_and_aborts`:** 533 literal sites + 24 sites through wrappers = 557

- `bar` (function, panics_and_aborts, primitive): 22 call sites in 5 files -- `crates/parser/test_data/parser/ok/0042_ufcs_call_list.rs`
- `error` (function, debug_prints, primitive): 4 call sites in 1 files -- `editors/code/tests/unit/index.ts`
- `ok` (function, debug_prints, primitive): 3 call sites in 1 files -- `editors/code/tests/unit/index.ts`
- `read_text` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `crates/syntax/src/tests.rs`
- `canttouchthis` (function, debug_prints, primitive): 1 call sites in 1 files -- `crates/parser/test_data/parser/ok/0035_weird_exprs.rs`
- `evil_lincoln` (function, debug_prints, primitive): 1 call sites in 1 files -- `crates/parser/test_data/parser/ok/0035_weird_exprs.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 97219 call pairs -- scoped 42.5%, unique 0.0%, ambiguous 28.6%, external 28.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 96004 | 42.6% | 0.0% | 28.9% | 28.5% |
| typescript | 1150 | 30.9% | 0.0% | 4.7% | 64.4% |
| javascript | 32 | 12.5% | 0.0% | 18.8% | 68.8% |
| python | 30 | 20.0% | 0.0% | 0.0% | 80.0% |
| shell | 3 | 33.3% | 0.0% | 0.0% | 66.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1130 source files by call graph, 0 headers by include count, 298 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `crates/test-utils/src/minicore.rs` | 702 (+8 possible) | 3504 | 3239 |
| `crates/hir-def/src/per_ns.rs` | 229 (+5 possible) | 422 | 513 |
| `crates/hir/src/lib.rs` | 152 (+125 possible) | 350 | 376 |
| `crates/hir/src/semantics.rs` | 147 (+44 possible) | 256 | 365 |
| `crates/ide-assists/src/tests.rs` | 133 | 2489 | 28 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| itertools | 146 | 153 | 0 |
| expect_test | 120 | 163 | 0 |
| rustc_hash | 119 | 158 | 0 |
| either | 101 | 102 | 0 |
| rustc_type_ir | 93 | 699 | 0 |
| triomphe | 60 | 66 | 0 |
| foo | 52 | 152 | 0 |
| smallvec | 36 | 46 | 0 |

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
