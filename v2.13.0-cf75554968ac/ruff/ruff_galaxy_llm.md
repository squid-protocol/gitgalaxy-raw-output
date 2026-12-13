# ARCHITECTURAL_BRIEF: ruff
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2420 analyzed artifact(s), 283800 LOC.
- **Load-bearing artifact:** `ruff-0.15.9/crates/ruff_python_ast/src/lib.rs` -- 841 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules/mod.rs` -- pulls in 220 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/mod.rs` at magnitude 1376.58 (structural weight, not risk).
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
| Total Artifacts | 4054 |
| Analyzed Artifacts (Scanned) | 2420 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1634 |
| Total LOC | 283800 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 59.7% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.416 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2666 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 55.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.3736 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 19 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 1480 | 261275 | 61.2% |
| PYTHON | 837 | 21865 | 34.6% |
| JSON | 64 | 644 | 2.6% |
| XML | 23 | 16 | 1.0% |
| MARKDOWN | 13 | 0 | 0.5% |
| PLAINTEXT | 3 | 0 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 2420 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 25%, State Mutators Files 20%, Declarative / Non-Code 15%, Large Core Modules (3) 11%, Generic / Templated Code Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2397 | 99.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 22 | 0.9% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1634*

**Composition by Extension & Reason:**
- `.snap`: 1163x Excluded (Unsupported Extension: '.snap')
- `.expect`: 208x Excluded (Unsupported Extension: '.expect')
- `.py`: 108x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Saturation: Line 29 exceeds 500 chars), 1x Excluded (Saturation: Line 15 exceeds 500 chars)
- `.toml`: 58x Excluded (Unsupported Extension: '.toml')
- `.json`: 54x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.ipynb`: 23x Excluded (Unsupported Extension: '.ipynb')
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.rs`: 1x Excluded (Machine-Generated Source Code Signature: 1596 LOC), 1x Excluded (Machine-Generated Source Code Signature: 10878 LOC), 1x Excluded (Machine-Generated Source Code Signature: 3101 LOC)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.dot`: 1x Excluded (Unsupported Extension: '.dot')
- `.svg`: 1x Excluded (Machine-Generated Source Code Signature: 469 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 6.7 | 4.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 94.8 | 21.4 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.1 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 16.8 | 14.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 11.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 53.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.9 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 48.1 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 732 | 219 | 0 | `ruff-0.15.9/crates/ruff_python_parser/src/parser/statement.rs` |
| cleanup | 166 | 53 | 0 | `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/black/cases/pep_646.py` |
| guards | 9663 | 1407 | 9 | `ruff-0.15.9/crates/ruff_python_codegen/src/generator.rs` |
| danger | 2632 | 443 | 2 | `ruff-0.15.9/crates/ty_module_resolver/src/resolve.rs` |
| concurrency | 798 | 195 | 0 | `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/black/cases/remove_await_parens.py` |
| connectivity | 13994 | 1736 | 13 | `ruff-0.15.9/crates/ruff_python_ast/src/nodes.rs` |
| io | 322 | 76 | 0 | `ruff-0.15.9/crates/ruff_db/src/system/os.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 13 | 12 | 0 | `ruff-0.15.9/python/ruff/__main__.py` |
| time | 31 | 12 | 0 | `ruff-0.15.9/crates/ruff/src/cache.rs` |
| serialization | 31 | 10 | 0 | `ruff-0.15.9/crates/ruff_workspace/src/pyproject.rs` |
| regex | 60 | 39 | 0 | `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/black/cases/pattern_matching_generic.py` |
| events | 233 | 57 | 0 | `ruff-0.15.9/crates/ty_module_resolver/src/resolve.rs` |
| tests | 4057 | 308 | 1 | `ruff-0.15.9/crates/ruff_linter/src/rules/pyflakes/mod.rs` |
| docs | 59962 | 1325 | 53 | `ruff-0.15.9/crates/ruff_formatter/src/builders.rs` |
| debt | 1464 | 334 | 1 | `ruff-0.15.9/crates/ruff_python_ast/src/nodes.rs` |
| mutation | 26879 | 1539 | 26 | `ruff-0.15.9/crates/ruff_workspace/src/options.rs` |
| dead_code | 2088 | 359 | 1 | `ruff-0.15.9/crates/ruff_linter/src/rules/pyflakes/mod.rs` |
| credential | 1 | 1 | 0 | `ruff-0.15.9/crates/ruff_linter/src/rules/refurb/rules/hardcoded_string_charset.rs` |
| threat | 17 | 5 | 0 | `ruff-0.15.9/crates/ruff_python_parser/src/string.rs` |
| ml_ai | 89 | 46 | 0 | `ruff-0.15.9/crates/ruff_server/resources/test/fixtures/pandas_html.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `ruff-0.15.9/crates/ruff_db/src/system/os.rs` (Hits: 26)
- `ruff-0.15.9/crates/ruff/tests/integration_test.rs` (Hits: 18)
- `ruff-0.15.9/crates/ruff/src/cache.rs` (Hits: 17)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`ruff-0.15.9/crates/ruff_python_ast/src/lib.rs`) — 841 inbound connections
2. **lib.rs** (`ruff-0.15.9/crates/ruff_macros/src/lib.rs`) — 755 inbound connections
3. **traits.rs** (`ruff-0.15.9/crates/ruff_text_size/src/traits.rs`) — 736 inbound connections
4. **mod.rs** (`ruff-0.15.9/crates/ruff_linter/src/checkers/ast/mod.rs`) — 725 inbound connections
5. **violation.rs** (`ruff-0.15.9/crates/ruff_linter/src/violation.rs`) — 722 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **mod.rs** (`ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules/mod.rs`) — 220 outbound dependencies
2. **mod.rs** (`ruff-0.15.9/crates/ruff_linter/src/rules/ruff/rules/mod.rs`) — 147 outbound dependencies
3. **mod.rs** (`ruff-0.15.9/crates/ruff_linter/src/checkers/ast/mod.rs`) — 135 outbound dependencies
4. **configuration.rs** (`ruff-0.15.9/crates/ruff_workspace/src/configuration.rs`) — 119 outbound dependencies
5. **mod.rs** (`ruff-0.15.9/crates/ruff_linter/src/rules/flake8_pyi/rules/mod.rs`) — 99 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `expression` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/analyze/expression.rs`) -> Impact: **969.2** | LOC: 1925
  * *Intent:* /// Run lint rules over an [`Expr`] syntax node.
- `statement` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/analyze/statement.rs`) -> Impact: **768.3** | LOC: 1649
  * *Intent:* /// Run lint rules over a [`Stmt`] syntax node.
- `format_line` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_annotate_snippets/src/renderer/display_list.rs`) -> Impact: **294.1** | LOC: 481
  * *Intent:* // Adapted from https://github.com/rust-lang/rust/blob/d371d17496f2ce3a56da76aa083f4ef157572c20/compiler/rustc_errors/src/emitter.rs#L706-L1211
- `visit_expr` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/mod.rs`) -> Impact: **217.4** | LOC: 607
- `fmt` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_python_formatter/src/statement/suite.rs`) -> Impact: **209.5** | LOC: 350
- `visit_stmt` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/mod.rs`) -> Impact: **195.9** | LOC: 697
- `check_noqa` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_linter/src/checkers/noqa.rs`) -> Impact: **192.7** | LOC: 254
  * *Intent:* /// RUF100
- `definition` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_annotations/rules/definition.rs`) -> Impact: **173.3** | LOC: 346
  * *Intent:* /// Generate flake8-annotation checks for a given `Definition`. /// ANN001, ANN401
- `fmt` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_formatter/src/format_element/document.rs`) -> Impact: **170.7** | LOC: 400
- `check_line` **(Many-Argument Workhorses)** (@ `ruff-0.15.9/crates/ruff_linter/src/rules/pycodestyle/rules/blank_lines.rs`) -> Impact: **164.6** | LOC: 250

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `ruff-0.15.9/crates/ruff_python_ast/src` | 26 | 4376.22 | 7.11% | 16.46% |
| `ruff-0.15.9/crates/ruff_linter/src/rules/ruff/rules` | 75 | 4306.08 | 5.7% | 3.44% |
| `ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules` | 111 | 4207.12 | 4.99% | 3.01% |
| `ruff-0.15.9/crates/ruff_linter/src` | 24 | 3230.56 | 5.71% | 14.55% |
| `ruff-0.15.9/crates/ruff_linter/src/rules/pyupgrade/rules` | 43 | 3024.88 | 6.78% | 1.83% |
| `ruff-0.15.9/crates/ruff_python_parser/src` | 9 | 2645.1 | 7.87% | 17.7% |
| `ruff-0.15.9/crates/ty_module_resolver/src` | 12 | 2353.6 | 5.17% | 12.54% |
| `ruff-0.15.9/crates/ruff_python_parser/src/parser` | 9 | 2339.3 | 4.29% | 8.52% |
| `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/analyze` | 19 | 2294.34 | 8.41% | 0.47% |
| `ruff-0.15.9/crates/ruff_workspace/src` | 6 | 2281.42 | 7.33% | 11.55% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_fixme/rules/todos.rs` -> **100.0%** Exposure
- `ruff-0.15.9/crates/ruff_linter/src/violation.rs` -> **100.0%** Exposure
- `ruff-0.15.9/crates/ruff_python_ast/src/str_prefix.rs` -> **100.0%** Exposure
- `ruff-0.15.9/crates/ruff_python_parser/resources/inline/err/invalid_annotation_function.py` -> **100.0%** Exposure
- `ruff-0.15.9/crates/ruff_python_parser/resources/invalid/re_lex_logical_token.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ruff-0.15.9/crates/ruff_linter/src/rules/isort/format.rs` -> **100.0%** Exposure
- `ruff-0.15.9/crates/ruff_linter/src/settings/rule_table.rs` -> **100.0%** Exposure
- `ruff-0.15.9/crates/ruff_python_formatter/src/expression/expr_number_literal.rs` -> **100.0%** Exposure
- `ruff-0.15.9/crates/ruff_python_ast/generate.py` -> **100.0%** Exposure
- `ruff-0.15.9/crates/ruff_python_formatter/generate.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pyflakes/mod.rs` -> **238** Orphaned Functions | **0** Duplicates
- `ruff-0.15.9/crates/ruff/tests/integration_test.rs` -> **95** Orphaned Functions | **0** Duplicates
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/ruff/docstring_code_examples.py` -> **85** Orphaned Functions | **6** Duplicates
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/ruff/newlines.py` -> **21** Orphaned Functions | **41** Duplicates
- `ruff-0.15.9/crates/ruff_python_ast/src/nodes.rs` -> **0** Orphaned Functions | **61** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `4` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `18748` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.48)
- **Top Global Matches:** file_cluster_0: 8.48, file_cluster_16: 8.721, file_cluster_4: 9.322
- **Magnitude:** 1376.58 | **LOC:** 3764 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **725** in-repo importer(s); it depends on **135**; blast radius 7.24; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.8%), Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 29.5082% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_expr` **(Many-Argument Workhorses)** (Impact: 217.4)
  * `visit_stmt` **(Many-Argument Workhorses)** (Impact: 195.9)
  * `handle_node_store` **(Many-Argument Workhorses)** (Impact: 45.8)
  * `add_binding` **(Many-Argument Workhorses)** (Impact: 38.7)
    * *Intent:* /// Add a [`Binding`] to the current scope, bound to the given name.
  * `report_semantic_error` **(Many-Argument Workhorses)** (Impact: 31.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 57 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 240
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 339`, Structural Keywords (return/def/void/export) `structural_boundaries: 395`, Calls & Signatures With Arguments `args: 181`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 126`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 67`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 391`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.24
  * `Betweenness (structural):` 0.189315 | `Closeness (structural):` 0.236571
  * `Imports (Out-Degree: 87):` analyze, annotation, deferred, crate::Edit, crate::Locator, crate::Violation, crate::checkers::ast::annotation::AnnotationContext, crate::docstrings...
  * `Imported By (In-Degree: 725):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_parser/src/lexer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.207)
- **Top Global Matches:** file_cluster_4: 9.207, file_cluster_15: 9.274, file_cluster_12: 9.3
- **Magnitude:** 1269.56 | **LOC:** 3203 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **40**; blast radius 0.187; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (63.9%), Guard Balance (formerly Safety Score) (52.0%)
- **Documentation Coverage:** 86.5031% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consume_ascii_character` **(Many-Argument Workhorses)** (Impact: 139.1)
    * *Intent:* // Dispatch based on the given character.
  * `lex_interpolated_string_middle_or_end` **(Compute Cores)** (Impact: 64.0)
    * *Intent:* /// Lex an f-string or t-string middle or end token.
  * `lex_ipython_escape_command` **(Many-Argument Workhorses)** (Impact: 51.0)
    * *Intent:* /// Lex a single IPython escape command.
  * `lex_string` **(Many-Argument Workhorses)** (Impact: 44.2)
    * *Intent:* /// Lex a string literal.
  * `lex_decimal_number` **(Many-Argument Workhorses)** (Impact: 36.2)
    * *Intent:* /// Lex a normal number, that is, no octal, hex or binary number.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 275`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 194`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 116`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 134`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 147`, Test Assertions `test: 159`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.187
  * `Betweenness (structural):` 0.000716 | `Closeness (structural):` 0.157213
  * `Imports (Out-Degree: 17):` cursor, indentation, interpolated_string, InterpolatedStringErrorType::SingleRbrace, InterpolatedStringErrorType::UnterminatedString, InterpolatedStringErrorType::UnterminatedTripleQuotedString, crate::Mode, crate::error::InterpolatedStringErrorType...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_ast/src/nodes.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.74)
- **Top Global Matches:** file_cluster_0: 7.74, file_cluster_13: 10.609, file_cluster_15: 10.704
- **Magnitude:** 1163.72 | **LOC:** 3855 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **339** in-repo importer(s); it depends on **46**; blast radius 17.675; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.8%), Connectivity (formerly Api Exposure) (86.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 51.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prefix` **(Compute Cores)** (Impact: 20.8)
  * `prefix` **(Compute Cores)** (Impact: 10.8)
  * `next` **(Defensive Guards)** (Impact: 9.3)
  * `next` **(Defensive Guards)** (Impact: 9.3)
  * `next` **(Defensive Guards)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 236`, Structural Keywords (return/def/void/export) `structural_boundaries: 445`, Calls & Signatures With Arguments `args: 339`, Function Declarations `func_start: 301`, Class / Struct Declarations `class_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 61`
* *Architecture:* Public / Exported Surface `api: 336`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 657`, Test Assertions `test: 50`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.675
  * `Betweenness (structural):` 0.008203 | `Closeness (structural):` 0.267389
  * `Imports (Out-Degree: 12):` bitflags::bitflags, crate::AtomicNodeIndex, crate::Expr, crate::ExprRef, crate::InterpolatedStringElement, crate::LiteralExpressionRef, crate::Mod, crate::OperatorPrecedence...
  * `Imported By (In-Degree: 339):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_annotate_snippets/src/renderer/display_list.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.622)
- **Top Global Matches:** file_cluster_4: 7.622, file_cluster_0: 10.99, file_cluster_16: 12.03
- **Magnitude:** 1026.04 | **LOC:** 1955 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 0.219; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format_line` **(Many-Argument Workhorses)** (Impact: 294.1)
    * *Intent:* // Adapted from https://github.com/rust-lang/rust/blob/d371d17496f2ce3a56da76aa083f4ef157572c20/comp...
  * `format_body` **(Many-Argument Workhorses)** (Impact: 126.6)
  * `format_annotation` **(Many-Argument Workhorses)** (Impact: 55.6)
  * `format_header` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `format_raw_line` **(Many-Argument Workhorses)** (Impact: 29.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 53 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 92`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 77`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.219
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.107469
  * `Imports (Out-Degree: 5):` crate::Id, crate::renderer::DEFAULT_TERM_WIDTH, crate::renderer::Margin, crate::renderer::Style, crate::renderer::styled_buffer::StyledBuffer, crate::renderer::stylesheet::Stylesheet, crate::snippet, std::borrow::Cow...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/analyze/expression.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.442)
- **Top Global Matches:** file_cluster_1: 5.442, file_cluster_3: 48.241, file_cluster_8: 70.087
- **Magnitude:** 1008.3 | **LOC:** 1950 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **51**; blast radius 0.162; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.7%), Connectivity (formerly Api Exposure) (6.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expression` **(Many-Argument Workhorses)** (Impact: 969.2)
    * *Intent:* /// Run lint rules over an [`Expr`] syntax node.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 450`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.162
  * `Betweenness (structural):` 0.035381 | `Closeness (structural):` 0.166704
  * `Imports (Out-Degree: 48):` crate::checkers::ast::Checker, crate::preview::is_future_required_preview_generics_enabled, crate::preview::is_up006_future_annotations_fix_enabled, crate::registry::Rule, crate::rules::airflow, crate::rules::flake8_2020, crate::rules::flake8_async, crate::rules::flake8_bandit...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_semantic/src/model.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.526)
- **Top Global Matches:** file_cluster_0: 7.526, file_cluster_15: 8.996, file_cluster_12: 9.335
- **Magnitude:** 975.26 | **LOC:** 2856 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **462** in-repo importer(s); it depends on **50**; blast radius 5.244; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.4%), Mutation Surface (formerly State Flux) (63.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 5.6537% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simulate_runtime_load_at_location_in_scope` **(Many-Argument Workhorses)** (Impact: 68.8)
    * *Intent:* /// analysis, however for speculative lookups this is not the case, /// since we're aiming to change...
  * `resolve_load` **(Many-Argument Workhorses)** (Impact: 57.9)
    * *Intent:* /// Resolve a `load` reference to an [`ast::ExprName`].
  * `resolve_qualified_name` **(Many-Argument Workhorses)** (Impact: 45.6)
    * *Intent:* /// Resolves the [`Expr`] to a fully-qualified symbol-name, if `value` resolves to an imported /// o...
  * `resolve_qualified_import_name` **(Many-Argument Workhorses)** (Impact: 37.4)
    * *Intent:* /// Given a `module` and `member`, return the fully-qualified name of the binding in the current ///...
  * `lookup_symbol_in_scope` **(Many-Argument Workhorses)** (Impact: 33.6)
    * *Intent:* /// Lookup a symbol in a certain scope /// /// This is a carbon copy of [`Self::resolve_load`], but ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 144`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 97`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 157`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 809`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.244
  * `Betweenness (structural):` 0.008971 | `Closeness (structural):` 0.20548
  * `Imports (Out-Degree: 18):` all, bitflags::bitflags, crate::Imported, crate::analyze::visibility, crate::binding::Binding, crate::binding::BindingFlags, crate::binding::BindingId, crate::binding::BindingKind...
  * `Imported By (In-Degree: 462):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_formatter/src/printer/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.927)
- **Top Global Matches:** file_cluster_4: 7.927, file_cluster_12: 9.139, file_cluster_0: 9.265
- **Magnitude:** 873.28 | **LOC:** 2097 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **60**; blast radius 0.385; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `print_element` **(Many-Argument Workhorses)** (Impact: 120.1)
    * *Intent:* /// Prints a single element and push the following elements to queue
  * `fits_element` **(Many-Argument Workhorses)** (Impact: 76.9)
    * *Intent:* /// Tests if the passed element fits on the current line or not.
  * `print_fill_entries` **(Many-Argument Workhorses)** (Impact: 74.0)
    * *Intent:* /// the *item*s if the *item* or the *item* and the expanded *separator* don't fit on the line. /// ...
  * `fits_text` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `print_best_fitting` **(Many-Argument Workhorses)** (Impact: 25.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 235
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 105`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 97`, Test Assertions `test: 35`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.385
  * `Betweenness (structural):` 0.000932 | `Closeness (structural):` 0.109231
  * `Imports (Out-Degree: 18):` call_stack, line_suffixes, printer_options, queue, stack, Tag::*, crate::ActualStart, crate::Document...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_parser/src/parser/statement.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.632)
- **Top Global Matches:** file_cluster_4: 5.632, file_cluster_12: 8.698, file_cluster_15: 9.741
- **Magnitude:** 856.28 | **LOC:** 4115 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **35**; blast radius 0.126; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (40.8%)
- **Documentation Coverage:** 6.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_parameters` **(Many-Argument Workhorses)** (Impact: 69.0)
    * *Intent:* /// Parses a parameter list for the given function kind. /// /// See: <https://docs.python.org/3/ref...
  * `parse_type_param` **(Compute Cores)** (Impact: 40.3)
    * *Intent:* /// Parses a type parameter. /// /// See: <https://docs.python.org/3/reference/compound_stmts.html#g...
  * `parse_from_import_statement` **(Many-Argument Workhorses)** (Impact: 33.5)
    * *Intent:* /// Parses a `from` import statement. /// /// # Panics /// /// If the parser isn't positioned at a `...
  * `parse_simple_statement` **(Compute Cores)** (Impact: 29.9)
    * *Intent:* /// Parses a simple statement. /// /// See: <https://docs.python.org/3/reference/simple_stmts.html>
  * `try_parse_parenthesized_with_items` **(Compute Cores)** (Impact: 29.4)
    * *Intent:* /// first with item. The challenge here is that until the parser sees the matching `)` token, /// it...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 31 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 361`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 43`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 463`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.126
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.123044
  * `Imports (Out-Degree: 18):` compact_str::CompactString, crate::Mode, crate::ParseErrorType, crate::UnsupportedSyntaxErrorKind, crate::error::StarTupleKind, crate::parser::FunctionKind, crate::parser::Parser, crate::parser::RecoveryContext...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ty_site_packages/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.864)
- **Top Global Matches:** file_cluster_5: 6.864, file_cluster_12: 7.379, file_cluster_7: 9.619
- **Magnitude:** 852.22 | **LOC:** 3338 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **29**; blast radius 0.133; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (68.4%), Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 55.2239% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `site_packages_directories_from_sys_prefix` **(Many-Argument Workhorses)** (Impact: 40.4)
    * *Intent:* /// Attempt to retrieve the `site-packages` directories /// associated with a given Python installat...
  * `real_stdlib_directory_from_sys_prefix` **(Many-Argument Workhorses)** (Impact: 39.9)
    * *Intent:* /// Attempt to retrieve the real stdlib directory /// associated with a given Python installation. /...
  * `display_error` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `new` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `from_executable_home_path_real` **(Many-Argument Workhorses)** (Impact: 32.9)
    * *Intent:* /// Like `from_executable_home_path` but attempts to resolve through symlink facades /// to find a s...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 19 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 476`, Calls & Signatures With Arguments `args: 182`, Function Declarations `func_start: 113`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 82`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 33`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 261`, Test Assertions `test: 105`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.133
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.002074
  * `Imports (Out-Degree: 16):` version, camino::Utf8Component, indexmap::IndexSet, ruff_annotate_snippets::Level, ruff_annotate_snippets::Renderer, ruff_annotate_snippets::Snippet, ruff_db::system::System, ruff_db::system::SystemPath...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_workspace/src/configuration.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.122)
- **Top Global Matches:** file_cluster_4: 8.122, file_cluster_0: 11.883, file_cluster_12: 12.073
- **Magnitude:** 843.78 | **LOC:** 2245 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **119**; blast radius 0.237; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.1%), Connectivity (formerly Api Exposure) (70.9%), Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 86.8852% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `as_rule_table` **(Many-Argument Workhorses)** (Impact: 116.8)
  * `warn_about_deprecated_top_level_lint_options` **(Many-Argument Workhorses)** (Impact: 94.1)
  * `into_settings` **(Defensive Guards)** (Impact: 62.4)
  * `from_options` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* /// Convert the [`Options`] read from the given [`Path`] into a [`Configuration`]. /// If `None` is ...
  * `conflicting_import_settings` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* /// Detect conflicts between I002 (missing-required-import) and ICN001 (unconventional-import-alias)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 221
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 81`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 126`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 18`, Test Assertions `test: 36`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.237
  * `Betweenness (structural):` 0.00129 | `Closeness (structural):` 0.092224
  * `Imports (Out-Degree: 27):` anyhow::Context, anyhow::Result, anyhow::anyhow, crate::configuration::LintConfiguration, crate::configuration::RuleSelection, crate::options::AnalyzeOptions, crate::options::Flake8AnnotationsOptions, crate::options::Flake8BanditOptions...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_ast/generate.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.26)
- **Top Global Matches:** file_cluster_4: 7.26, file_cluster_6: 11.156, file_cluster_12: 11.224
- **Magnitude:** 820.62 | **LOC:** 1106 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.6%)
- **Documentation Coverage:** 70.7317% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_owned_enum` **(Many-Argument Workhorses)** (Impact: 35.0)
    * *Intent:* # ------------------------------------------------------------------------------ # Owned enum """ Cr...
  * `write_anynoderef` **(Many-Argument Workhorses)** (Impact: 32.6)
    * *Intent:* # ------------------------------------------------------------------------------ # AnyNodeRef """ Cr...
  * `__init__` **(Compute Cores)** (Impact: 31.1)
  * `write_source_order` **(Many-Argument Workhorses)** (Impact: 30.9)
    * *Intent:* # ------------------------------------------------------------------------------ # Source order visi...
  * `write_root_anynoderef` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* # ------------------------------------------------------------------------------ # AnyRootNodeRef ""...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 161 instances
* *State Mutation (weighted view):* 516
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 194`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 24`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, dataclasses, pathlib, re, subprocess, tomllib, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/analyze/statement.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.109)
- **Top Global Matches:** file_cluster_3: 6.109, file_cluster_8: 20.445, file_cluster_6: 33.409
- **Magnitude:** 817.4 | **LOC:** 1668 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **42**; blast radius 0.162; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%), Complexity Load (formerly Cognitive Load) (12.9%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `statement` **(Many-Argument Workhorses)** (Impact: 768.3)
    * *Intent:* /// Run lint rules over a [`Stmt`] syntax node.
  * `bad_version_info_comparison` **(Many-Argument Workhorses)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 393`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.162
  * `Betweenness (structural):` 0.024455 | `Closeness (structural):` 0.166704
  * `Imports (Out-Degree: 40):` crate::checkers::ast::Checker, crate::preview::is_standalone_mock_non_existent_enabled, crate::registry::Rule, crate::rules::airflow, crate::rules::fastapi, crate::rules::flake8_async, crate::rules::flake8_bandit, crate::rules::flake8_boolean_trap...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_parser/src/parser/expression.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.693)
- **Top Global Matches:** file_cluster_4: 6.693, file_cluster_12: 7.167, file_cluster_16: 7.861
- **Magnitude:** 785.12 | **LOC:** 3096 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **49**; blast radius 0.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.6%)
- **Documentation Coverage:** 13.7615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_interpolated_element` **(Many-Argument Workhorses)** (Impact: 53.0)
    * *Intent:* /// Parses an f/t-string expression element. /// /// # Panics /// /// If the parser isn't positioned...
  * `handle_implicitly_concatenated_strings` **(Many-Argument Workhorses)** (Impact: 45.4)
    * *Intent:* /// Handles implicitly concatenated strings. /// /// # Panics /// /// If the length of `strings` is ...
  * `parse_binary_expression_or_higher_recursive` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `parse_lhs_expression` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* /// Parses the left-hand side of an expression. /// /// This includes prefix expressions such as una...
  * `parse_arguments` **(Compute Cores)** (Impact: 29.7)
    * *Intent:* /// Parses an argument list. /// /// # Panics /// /// If the parser isn't positioned at a `(` token....
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 12
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 198`, Structural Keywords (return/def/void/export) `structural_boundaries: 332`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 361`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.149
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.123064
  * `Imports (Out-Degree: 18):` bitflags::bitflags, crate::InterpolatedStringErrorType, crate::Mode, crate::ParseErrorType, crate::UnsupportedSyntaxError, crate::UnsupportedSyntaxErrorKind, crate::error::FStringKind, crate::error::StarTupleKind...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ty_module_resolver/src/resolve.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.521)
- **Top Global Matches:** file_cluster_5: 7.521, file_cluster_7: 9.94, file_cluster_12: 9.964
- **Magnitude:** 772.7 | **LOC:** 2953 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **43**; blast radius 0.329; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.8%), Connectivity (formerly Api Exposure) (53.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 70.3704% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_name_impl` **(Many-Argument Workhorses)** (Impact: 57.1)
  * `from_settings` **(Many-Argument Workhorses)** (Impact: 55.0)
    * *Intent:* /// Validate and normalize the raw settings given by the user /// into settings we can use for modul...
  * `absolute_desperate_search_paths` **(Compute Cores)** (Impact: 32.4)
    * *Intent:* /// Get the search-paths for desperate resolution of absolute imports in this file. /// /// Currentl...
  * `check_pkgutil_extend_path` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* /// Check for `__path__ = pkgutil.extend_path(__path__, __name__)` or /// `__path__ = __import__("pk...
  * `file_to_module_impl` **(Many-Argument Workhorses)** (Impact: 31.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 456`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 176`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 35`, TODO / Stub Markers `planned_debt: 19`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 65`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 237`, Test Assertions `test: 146`, Immutability (const/readonly/final) `immutability_locks: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.329
  * `Betweenness (structural):` 0.001266 | `Closeness (structural):` 0.005194
  * `Imports (Out-Degree: 23):` anyhow::Context, crate::SearchPathSettings, crate::SearchPathSettingsError, crate::db::Db, crate::db::tests::TestDb, crate::module::Module, crate::module::ModuleKind, crate::module_name::ModuleName...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_linter/src/noqa.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.86)
- **Top Global Matches:** file_cluster_0: 7.86, file_cluster_13: 8.398, file_cluster_16: 8.499
- **Magnitude:** 763.16 | **LOC:** 3024 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **44**; blast radius 0.48; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%)
- **Documentation Coverage:** 83.105% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_noqa_comments` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `extract` **(Many-Argument Workhorses)** (Impact: 26.0)
    * *Intent:* /// Extract the [`FileNoqaDirectives`] for a given Python source file, enumerating any rules /// tha...
  * `lex_file_exemption` **(Compute Cores)** (Impact: 22.7)
  * `lex_code` **(Compute Cores)** (Impact: 18.4)
  * `build_noqa_edits_by_line` **(Many-Argument Workhorses)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 21 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 145`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 35`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 110`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 74`, Test Assertions `test: 84`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.001983 | `Closeness (structural):` 0.185787
  * `Imports (Out-Degree: 22):` anyhow::Result, crate::Edit, crate::Locator, crate::Violation, crate::fs::relativize_path, crate::generate_noqa_edits, crate::noqa::Directive, crate::noqa::LexicalError...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_workspace/src/options.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.72)
- **Top Global Matches:** file_cluster_0: 7.72, file_cluster_13: 9.285, file_cluster_15: 9.998
- **Magnitude:** 726.0 | **LOC:** 4435 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **79**; blast radius 1.132; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (89.2%), Mutation Surface (formerly State Flux) (59.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_into_settings` **(Defensive Guards)** (Impact: 49.6)
  * `try_into_settings` **(Defensive Guards)** (Impact: 10.7)
  * `try_into_settings` **(Defensive Guards)** (Impact: 9.7)
  * `overlapping_root` **(Generic / Templated Code)** (Impact: 9.1)
  * `deserialize` **(Generic / Templated Code)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 187`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 288`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Documentation Blocks `doc: 1377`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.132
  * `Betweenness (structural):` 0.011941 | `Closeness (structural):` 0.096855
  * `Imports (Out-Degree: 44):` anyhow::Result, anyhow::anyhow, crate::options::Flake8SelfOptions, crate::options::Flake8TidyImportsOptions, crate::settings::LineEnding, regex::Regex, ruff_formatter::IndentStyle, ruff_graph::Direction...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_ast/src/helpers.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.508)
- **Top Global Matches:** file_cluster_4: 8.508, file_cluster_0: 9.23, file_cluster_10: 9.82
- **Magnitude:** 714.16 | **LOC:** 1928 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **138** in-repo importer(s); it depends on **49**; blast radius 3.822; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (94.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%)
- **Documentation Coverage:** 33.0357% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `any_over_stmt` **(Many-Argument Workhorses)** (Impact: 73.4)
  * `from_expr` **(Many-Argument Workhorses)** (Impact: 69.3)
    * *Intent:* /// Return the truthiness of an expression.
  * `any_over_expr` **(Many-Argument Workhorses)** (Impact: 45.0)
    * *Intent:* /// Call `func` over every `Expr` in `expr`, returning `true` if any expression /// returns `true`..
  * `is_unpacking_assignment` **(Compute Cores)** (Impact: 25.4)
    * *Intent:* /// Check if a node represents an unpacking assignment.
  * `contains_effect` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* /// Return `true` if the `Expr` contains an expression that appears to include a /// side-effect (li...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 214`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 154`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.822
  * `Betweenness (structural):` 0.001078 | `Closeness (structural):` 0.241331
  * `Imports (Out-Degree: 15):` crate, crate::AnyNodeRef, crate::Arguments, crate::AtomicNodeIndex, crate::CmpOp, crate::DictItem, crate::ExceptHandler, crate::Expr...
  * `Imported By (In-Degree: 138):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff/tests/cli/lint.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.625)
- **Top Global Matches:** file_cluster_2: 6.625, file_cluster_13: 6.802, file_cluster_15: 7.047
- **Magnitude:** 657.34 | **LOC:** 4440 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.328; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (67.3%), Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.2%)
- **Documentation Coverage:** 64.9038% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_a005_module_structure` **(Compute Cores)** (Impact: 16.4)
    * *Intent:* /// │ └── __init__.py /// ├── foobar /// │ ├── __init__.py /// │ ├── abc /// │ │ └── __init__.py ///...
  * `supported_file_extensions` **(I/O & Config Routines)** (Impact: 11.9)
    * *Intent:* /// Test that the same rule fires across all supported extensions, but not on unsupported files
  * `supported_file_extensions_preview_enabled` **(I/O & Config Routines)** (Impact: 11.9)
    * *Intent:* /// Test that the same rule fires across all supported extensions, but not on unsupported files
  * `exclude` **(I/O & Config Routines)** (Impact: 10.4)
  * `requires_python_extend_from_shared_config` **(I/O & Config Routines)** (Impact: 8.1)
    * *Intent:* /// ``` /// tmp /// ├── pyproject.toml <-- requires >=3.10 /// ├── ruff.toml <--- extends base /// ├...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 106`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 29`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 102`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 128`, Test Assertions `test: 102`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.328
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001148
  * `Imports (Out-Degree: 1):` anyhow::Result, crate::CliTest, insta_cmd::assert_cmd_snapshot, insta_cmd::get_cargo_bin, std::fs, std::process::Command, std::str
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_codegen/src/generator.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.391)
- **Top Global Matches:** file_cluster_4: 7.391, file_cluster_15: 7.53, file_cluster_12: 8.255
- **Magnitude:** 613.56 | **LOC:** 2153 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **47**; blast radius 0.279; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.9%), Connectivity (formerly Api Exposure) (35.8%)
- **Documentation Coverage:** 88.6076% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unparse_stmt` **(Many-Argument Workhorses)** (Impact: 113.0)
  * `unparse_expr` **(Many-Argument Workhorses)** (Impact: 106.7)
  * `unparse_pattern` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `unparse_interpolated_element` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `unparse_parameters` **(Defensive Guards)** (Impact: 13.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 22`, Test Assertions `test: 33`, Immutability (const/readonly/final) `immutability_locks: 46`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.279
  * `Betweenness (structural):` 0.001038 | `Closeness (structural):` 0.168202
  * `Imports (Out-Degree: 11):` crate::stylist::Indentation, ruff_python_ast, ruff_python_ast::Alias, ruff_python_ast::AnyStringFlags, ruff_python_ast::ArgOrKeyword, ruff_python_ast::BoolOp, ruff_python_ast::BytesLiteralFlags, ruff_python_ast::CmpOp...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_db/src/diagnostic/render.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.766)
- **Top Global Matches:** file_cluster_0: 6.766, file_cluster_16: 8.166, file_cluster_12: 8.555
- **Magnitude:** 608.62 | **LOC:** 3123 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **57**; blast radius 2.274; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (37.3%)
- **Documentation Coverage:** 44.2029% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `replace_unprintable` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* /// Given some source code and annotation ranges, this routine replaces /// unprintable characters w...
  * `to_renderable` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* /// Create a diagnostic amenable for rendering. /// /// `context` refers to the number of lines both...
  * `fmt` **(Compute Cores)** (Impact: 23.0)
  * `context_after` **(Many-Argument Workhorses)** (Impact: 19.3)
    * *Intent:* /// Returns the line number accounting for the given `len` /// number of following context lines. //...
  * `context_before` **(Many-Argument Workhorses)** (Impact: 19.2)
    * *Intent:* /// Returns the line number accounting for the given `len` /// number of preceding context lines. //...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 330`, Calls & Signatures With Arguments `args: 263`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 44`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 334`, Test Assertions `test: 22`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.274
  * `Betweenness (structural):` 0.006331 | `Closeness (structural):` 0.156476
  * `Imports (Out-Degree: 27):` azure, concise, full, github, gitlab, json, json_lines, junit...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_formatter/src/comments/placement.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.756)
- **Top Global Matches:** file_cluster_4: 8.756, file_cluster_0: 9.374, file_cluster_9: 10.033
- **Magnitude:** 605.42 | **LOC:** 2458 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **33**; blast radius 0.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.8%), Mutation Surface (formerly State Flux) (14.9%)
- **Documentation Coverage:** 4.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_enclosed_comment` **(Many-Argument Workhorses)** (Impact: 52.2)
    * *Intent:* /// Handle a comment that is enclosed by a node.
  * `handle_comprehension_comment` **(Many-Argument Workhorses)** (Impact: 39.2)
    * *Intent:* /// ```python /// [ /// a /// for # dangling on the comprehension /// b /// # dangling on the compre...
  * `handle_lambda_comment` **(Many-Argument Workhorses)** (Impact: 26.6)
    * *Intent:* /// ``` /// /// For non-parameterized lambdas, all comments before the body are considered dangling,...
  * `handle_own_line_comment_after_branch` **(Many-Argument Workhorses)** (Impact: 25.9)
    * *Intent:* /// Determine where to attach an own line comment after a branch depending on its indentation
  * `handle_trailing_binary_expression_left_or_operator_comment` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* /// Handles comments between the left side and the operator of a binary expression (trailing comment...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 195`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 8`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 552`, Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.136
  * `Betweenness (structural):` 0.000739 | `Closeness (structural):` 0.068219
  * `Imports (Out-Degree: 18):` ast::helpers::comment_indentation_after, crate::comments::placement::max_empty_lines, crate::comments::visitor::CommentPlacement, crate::comments::visitor::DecoratedComment, crate::expression::expr_slice::ExprSliceCommentSection, crate::expression::expr_slice::assign_comment_in_slice, crate::expression::parentheses::is_expression_parenthesized, crate::other::parameters::assign_argument_separator_comment_placement...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_formatter/src/string/docstring.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.65)
- **Top Global Matches:** file_cluster_4: 7.65, file_cluster_0: 10.757, file_cluster_12: 11.581
- **Magnitude:** 579.94 | **LOC:** 1903 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **29**; blast radius 0.146; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format` **(Many-Argument Workhorses)** (Impact: 41.5)
    * *Intent:* /// ``` /// Here line a is 3 columns negatively indented, so we pad all lines by an extra 3 spaces: ...
  * `print_one` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* /// Prints the single line given. /// /// This mostly just handles indentation and ensuring line bre...
  * `run_action_queue` **(Compute Cores)** (Impact: 33.0)
    * *Intent:* /// Process any actions in this printer's queue until the queue is empty.
  * `trim_start` **(Compute Cores)** (Impact: 32.6)
    * *Intent:* /// Trims the indent of `rhs` by `self`. /// /// Returns `None` if `self` is not a prefix of `rhs` o...
  * `add_code_line` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* /// Attempts to add the given line from a docstring to the reStructuredText /// code snippet being c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 255`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 57`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 523`, Test Assertions `test: 9`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.000155 | `Closeness (structural):` 0.067714
  * `Imports (Out-Degree: 19):` crate::DocstringCodeLineWidth, crate::FormatModuleError, crate::prelude::*, crate::string::StringQuotes, crate::string::docstring::Indentation, itertools::Itertools, regex::Regex, ruff_formatter::FormatOptions...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_parser/src/semantic_errors.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.25)
- **Top Global Matches:** file_cluster_4: 7.25, file_cluster_0: 9.134, file_cluster_15: 9.601
- **Magnitude:** 573.36 | **LOC:** 2381 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **22**; blast radius 0.439; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.0%), Mutation Surface (formerly State Flux) (44.9%)
- **Documentation Coverage:** 45.614% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_stmt` **(Many-Argument Workhorses)** (Impact: 75.8)
  * `visit_pattern` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `check_annotation` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `visit_expr` **(Many-Argument Workhorses)** (Impact: 31.6)
    * *Intent:* /// Check `expr` for semantic syntax errors and update the checker's internal state.
  * `debug_shadowing` **(Many-Argument Workhorses)** (Impact: 24.9)
    * *Intent:* /// Check for [`SemanticSyntaxErrorKind::WriteToDebug`] in `stmt`.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 156`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 485`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.439
  * `Betweenness (structural):` 0.000542 | `Closeness (structural):` 0.193417
  * `Imports (Out-Degree: 10):` ruff_python_ast, ruff_python_ast::Expr, ruff_python_ast::ExprContext, ruff_python_ast::IrrefutablePatternKind, ruff_python_ast::Pattern, ruff_python_ast::PythonVersion, ruff_python_ast::Stmt, ruff_python_ast::StmtExpr...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_python_formatter/src/string/normalize.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.24)
- **Top Global Matches:** file_cluster_4: 6.24, file_cluster_6: 10.941, file_cluster_16: 11.234
- **Magnitude:** 559.22 | **LOC:** 1155 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **28**; blast radius 0.263; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 54.386% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_string` **(Many-Argument Workhorses)** (Impact: 63.3)
  * `preferred_quote_style` **(Many-Argument Workhorses)** (Impact: 47.2)
    * *Intent:* /// Determines the preferred quote style for `string`. /// The formatter should use the preferred qu...
  * `normalize` **(Many-Argument Workhorses)** (Impact: 40.9)
    * *Intent:* /// Normalises `\u..`, `\U..`, `\x..` and `\N{..}` escape sequences to: /// /// * `\u`, `\U'` and `\...
  * `raw` **(Many-Argument Workhorses)** (Impact: 30.1)
    * *Intent:* /// Computes if a raw string uses the preferred quote. If it does, then it's not possible /// to cha...
  * `triple_quoted` **(Many-Argument Workhorses)** (Impact: 25.3)
    * *Intent:* /// For triple quoted strings, the preferred quote style can't be used if the string contains /// a ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 38`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 87`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.000325 | `Closeness (structural):` 0.067756
  * `Imports (Out-Degree: 13):` crate::QuoteStyle, crate::context::InterpolatedStringState, crate::prelude::*, crate::string::Quote, crate::string::StringQuotes, crate::string::TripleQuotes, crate::string::normalize_string, ruff_formatter::FormatContext...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `ruff-0.15.9/crates/ruff_linter/src/suppression.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.005)
- **Top Global Matches:** file_cluster_0: 8.005, file_cluster_4: 8.74, file_cluster_15: 9.095
- **Magnitude:** 514.74 | **LOC:** 1973 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **52**; blast radius 0.304; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (41.6%)
- **Documentation Coverage:** 91.4894% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_suppressions` **(Many-Argument Workhorses)** (Impact: 57.6)
  * `load_from_tokens` **(Many-Argument Workhorses)** (Impact: 39.7)
  * `delete_codes_or_comment` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `match_comments` **(Many-Argument Workhorses)** (Impact: 23.2)
  * `eat_codes` **(Compute Cores)** (Impact: 19.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 190`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 24`, Test Assertions `test: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.304
  * `Betweenness (structural):` 0.001784 | `Closeness (structural):` 0.150495
  * `Imports (Out-Degree: 25):` compact_str::CompactString, core::fmt, crate::Locator, crate::Violation, crate::checkers::ast::DiagnosticGuard, crate::checkers::ast::LintContext, crate::codes::Rule, crate::fix::edits::delete_comment...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `ruff-0.15.9/crates/ruff_linter/src/rules/ruff/rules/none_not_at_end_of_union.rs` (RUST) | Magnitude: 82.54 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Documentation Blocks (doc: 32), Branches & Conditionals (branch: 20)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pyflakes/rules/undefined_name.rs` (RUST) | Magnitude: 9.64 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 24), Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 4)
- `ruff-0.15.9/crates/ruff_linter/src/rules/ruff/rules/used_dummy_variable.rs` (RUST) | Magnitude: 50.08 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Documentation Blocks (doc: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 18)
- `ruff-0.15.9/crates/ruff_python_ast/src/visitor/transformer.rs` (RUST) | Magnitude: 340.24 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 772), Structural Keywords (return/def/void/export) (structural_boundaries: 133), Branches & Conditionals (branch: 84), Calls & Signatures With Arguments (args: 61)
- `ruff-0.15.9/crates/ruff_linter/src/rules/fastapi/rules/fastapi_unused_path_parameter.rs` (RUST) | Magnitude: 170.16 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 305), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Documentation Blocks (doc: 86), Branches & Conditionals (branch: 62)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_bandit/rules/unsafe_markup_use.rs` (RUST) | Magnitude: 39.08 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 67), Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 10)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_pyi/rules/string_or_bytes_too_long.rs` (RUST) | Magnitude: 32.24 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Documentation Blocks (doc: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 10)
- `ruff-0.15.9/crates/ruff_linter/src/rules/airflow/rules/variable_get_outside_task.rs` (RUST) | Magnitude: 39.7 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Documentation Blocks (doc: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 13)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_gettext/rules/format_in_gettext_func_call.rs` (RUST) | Magnitude: 23.02 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Documentation Blocks (doc: 41), Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 6)
- `ruff-0.15.9/crates/ruff_python_formatter/src/other/parameter_with_default.rs` (RUST) | Magnitude: 16.4 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `ruff-0.15.9/crates/ruff_python_parser/resources/inline/err/decorator_float_literal_py38.py` (PYTHON) | Magnitude: 2.14 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/ruff/stub_files/decorated_class_after_function.pyi` (PYTHON) | Magnitude: 0.0 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 2), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `ruff-0.15.9/crates/ruff_linter/src/settings/fix_safety_table.rs` (RUST) | Magnitude: 54.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 20), Branches & Conditionals (branch: 13)
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/black/cases/torture.py` (PYTHON) | Magnitude: 0.01 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Explicit Casts & Conversions (explicit_casts: 4), Calls & Signatures With Arguments (args: 2)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules/magic_value_comparison.rs` (RUST) | Magnitude: 36.24 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Documentation Blocks (doc: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 11)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules/empty_comment.rs` (RUST) | Magnitude: 43.38 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Documentation Blocks (doc: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 12)
- `ruff-0.15.9/crates/ruff_linter/src/lib.rs` (RUST) | Magnitude: 32.72 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 52), Public / Exported Surface (api: 29), Space Indentation (indent_spaces: 26), Imports & Includes (import: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules/invalid_all_format.rs` (RUST) | Magnitude: 8.66 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 23), Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 4)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules/invalid_all_object.rs` (RUST) | Magnitude: 8.66 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 23), Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 4)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_slots/rules/no_slots_in_str_subclass.rs` (RUST) | Magnitude: 20.7 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Documentation Blocks (doc: 33), Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 7)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules/iteration_over_set.rs` (RUST) | Magnitude: 24.64 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Documentation Blocks (doc: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 7)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pylint/rules/unnecessary_direct_lambda_call.rs` (RUST) | Magnitude: 9.18 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 7), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/ruff/trailing_comments.py` (PYTHON) | Magnitude: 0.04 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: State Mutation (state_mutation: 21), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21), Short Names (design_short_vars: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `ruff-0.15.9/crates/ruff_linter/src/rules/pycodestyle/rules/lambda_assignment.rs` (RUST) | Magnitude: 90.28 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Documentation Blocks (doc: 29), Variable Declarations (core_var_decl: 21)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_pyi/rules/str_or_repr_defined_in_stub.rs` (RUST) | Magnitude: 26.86 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Documentation Blocks (doc: 15), Branches & Conditionals (branch: 8)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_quotes/rules/unnecessary_escaped_quote.rs` (RUST) | Magnitude: 47.44 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Documentation Blocks (doc: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Branches & Conditionals (branch: 11)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_simplify/rules/ast_unary_op.rs` (RUST) | Magnitude: 79.8 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 179), Documentation Blocks (doc: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Branches & Conditionals (branch: 22)
- `ruff-0.15.9/crates/ruff_linter/src/rules/ruff/rules/unnecessary_key_check.rs` (RUST) | Magnitude: 37.56 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Documentation Blocks (doc: 23), Branches & Conditionals (branch: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `ruff-0.15.9/crates/ruff_linter/src/rules/pyupgrade/rules/replace_universal_newlines.rs` (RUST) | Magnitude: 22.4 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Documentation Blocks (doc: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 7)
- `ruff-0.15.9/crates/ruff_linter/src/rules/perflint/rules/incorrect_dict_iterator.rs` (RUST) | Magnitude: 38.12 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Documentation Blocks (doc: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 10)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_bandit/rules/hashlib_insecure_hash_functions.rs` (RUST) | Magnitude: 44.4 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Documentation Blocks (doc: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 14)
- `ruff-0.15.9/crates/ruff_python_parser/src/token_set.rs` (RUST) | Magnitude: 29.64 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pydocstyle/rules/newline_after_last_paragraph.rs` (RUST) | Magnitude: 25.98 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Documentation Blocks (doc: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_builtins/rules/mod.rs` (RUST) | Magnitude: 21.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6), Private Scope (private/static/_name) (encapsulation: 6)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_type_checking/rules/mod.rs` (RUST) | Magnitude: 21.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6), Private Scope (private/static/_name) (encapsulation: 6)
- `ruff-0.15.9/crates/ruff_linter/src/rules/perflint/rules/mod.rs` (RUST) | Magnitude: 21.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6), Private Scope (private/static/_name) (encapsulation: 6)
- `ruff-0.15.9/crates/ruff_python_semantic/src/analyze/mod.rs` (RUST) | Magnitude: 22.16 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8)
- `ruff-0.15.9/crates/ruff_linter/src/checkers/mod.rs` (RUST) | Magnitude: 20.64 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Private Scope (private/static/_name) (encapsulation: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/black/cases/preview_long_dict_values.py` (PYTHON) | Magnitude: 0.04 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27), State Mutation (state_mutation: 20)
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/black/cases/preview_hug_parens_with_braces_and_square_brackets.py` (PYTHON) | Magnitude: 0.02 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Branches & Conditionals (branch: 11), Comprehensions & Collection Pipelines (comprehensions: 7), State Mutation (state_mutation: 5)
- `ruff-0.15.9/crates/ruff_python_trivia/src/lib.rs` (RUST) | Magnitude: 22.26 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 7), Imports & Includes (import: 6)
- `ruff-0.15.9/crates/ruff/tests/cli/format.rs` (RUST) | Magnitude: 306.46 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1818), Variable Declarations (core_var_decl: 127), snake_case Names (design_snake_case: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 81)
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/ruff/stub_files/blank_line_after_nested_stub_class.pyi` (PYTHON) | Magnitude: 0.09 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 113), Space Indentation (indent_spaces: 99), Class / Struct Declarations (class_start: 70), Public / Exported Surface (api: 70)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `ruff-0.15.9/crates/ruff_python_trivia/src/tokenizer.rs` (RUST) | Magnitude: 314.22 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 669), Documentation Blocks (doc: 123), Branches & Conditionals (branch: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 72)
- `ruff-0.15.9/crates/ruff_python_parser/src/lexer.rs` (RUST) | Magnitude: 1269.56 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2314), Structural Keywords (return/def/void/export) (structural_boundaries: 315), Branches & Conditionals (branch: 275), Calls & Signatures With Arguments (args: 218)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_return/rules/function.rs` (RUST) | Magnitude: 268.04 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 442), Documentation Blocks (doc: 219), Structural Keywords (return/def/void/export) (structural_boundaries: 129), Branches & Conditionals (branch: 99)
- `ruff-0.15.9/crates/ruff_python_codegen/src/generator.rs` (RUST) | Magnitude: 613.56 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1974), Structural Keywords (return/def/void/export) (structural_boundaries: 228), Branches & Conditionals (branch: 154), Variable Declarations (core_var_decl: 111)
- `ruff-0.15.9/crates/ruff_linter/src/fix/edits.rs` (RUST) | Magnitude: 343.36 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 555), Structural Keywords (return/def/void/export) (structural_boundaries: 159), Branches & Conditionals (branch: 94), Variable Declarations (core_var_decl: 88)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `ruff-0.15.9/crates/ruff_python_parser/src/string.rs` (RUST) | Magnitude: 408.32 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 892), Structural Keywords (return/def/void/export) (structural_boundaries: 241), Variable Declarations (core_var_decl: 188), snake_case Names (design_snake_case: 181)
- `ruff-0.15.9/crates/ruff_server/src/server/schedule/thread.rs` (RUST) | Magnitude: 33.58 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Documentation Blocks (doc: 16), Generics & Type Parameters (generics: 15)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pycodestyle/rules/logical_lines/whitespace_before_parameters.rs` (RUST) | Magnitude: 28.5 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Documentation Blocks (doc: 20), Variable Declarations (core_var_decl: 13)
- `ruff-0.15.9/crates/ruff_formatter/src/macros.rs` (RUST) | Magnitude: 18.96 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Documentation Blocks (doc: 285), Space Indentation (indent_spaces: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 12)
- `ruff-0.15.9/crates/ruff_index/src/vec.rs` (RUST) | Magnitude: 72.26 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Generics & Type Parameters (generics: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Calls & Signatures With Arguments (args: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `ruff-0.15.9/crates/ruff_annotate_snippets/tests/examples.rs` (RUST) | Magnitude: 8.06 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `ruff-0.15.9/crates/ruff_python_formatter/resources/test/fixtures/black/cases/pep_654.py` (PYTHON) | Magnitude: 0.02 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Defensive Checks (assert/try/guards) (safety: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Error Exits (raise/throw/abort) (panics_and_aborts: 9)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_async/mod.rs` (RUST) | Magnitude: 9.72 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Decorators, Annotations & Attributes (decorators: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `ruff-0.15.9/crates/ruff_server/src/server/api/requests/format.rs` (RUST) | Magnitude: 69.34 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 17)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pyflakes/rules/unused_annotation.rs` (RUST) | Magnitude: 16.44 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 22), Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 5)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pep8_naming/rules/lowercase_imported_as_non_lowercase.rs` (RUST) | Magnitude: 22.66 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 28), Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 7)
- `ruff-0.15.9/crates/ruff_linter/src/rules/refurb/rules/isinstance_type_none.rs` (RUST) | Magnitude: 69.9 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Documentation Blocks (doc: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 12)
- `ruff-0.15.9/crates/ruff_linter/src/rules/pandas_vet/rules/attr.rs` (RUST) | Magnitude: 17.52 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Documentation Blocks (doc: 27), Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/mod.rs` -> **Severity: 13.973** (Bridge: 0.1893 * Flux: 73.8065%)
- `ruff-0.15.9/crates/ruff_linter/src/rules/flake8_simplify/rules/collapsible_if.rs` -> **Severity: 0.95** (Bridge: 0.0419 * Flux: 22.6604%)
- `ruff-0.15.9/crates/ruff_workspace/src/options.rs` -> **Severity: 0.713** (Bridge: 0.0119 * Flux: 59.7105%)
- `ruff-0.15.9/crates/ruff_python_semantic/src/model.rs` -> **Severity: 0.571** (Bridge: 0.009 * Flux: 63.6803%)
- `ruff-0.15.9/crates/ruff_linter/src/settings/mod.rs` -> **Severity: 0.502** (Bridge: 0.0369 * Flux: 13.6145%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `ruff-0.15.9/crates/ruff_text_size/src/traits.rs` -> **Severity: 17.737** (Embedded: 0.3433 * Error Risk: 51.666%)
- `ruff-0.15.9/crates/ruff_python_trivia/src/comment_ranges.rs` -> **Severity: 13.902** (Embedded: 0.2173 * Error Risk: 63.9739%)
- `ruff-0.15.9/crates/ruff_python_ast/src/relocate.rs` -> **Severity: 13.698** (Embedded: 0.2196 * Error Risk: 62.3625%)
- `ruff-0.15.9/crates/ruff_macros/src/derive_message_formats.rs` -> **Severity: 13.097** (Embedded: 0.249 * Error Risk: 52.6063%)
- `ruff-0.15.9/crates/ruff_python_ast/src/name.rs` -> **Severity: 12.986** (Embedded: 0.2528 * Error Risk: 51.3727%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `ruff-0.15.9/crates/ruff_text_size/src/traits.rs` -> **Severity: 6121.85** (Blast Radius: 122.437 * Doc Risk: 50.0%)
- `ruff-0.15.9/crates/ruff_text_size/src/size.rs` -> **Severity: 5232.423** (Blast Radius: 122.09 * Doc Risk: 42.8571%)
- `ruff-0.15.9/crates/ruff_python_ast/src/lib.rs` -> **Severity: 3285.171** (Blast Radius: 48.014 * Doc Risk: 68.4211%)
- `ruff-0.15.9/crates/ruff_text_size/src/range.rs` -> **Severity: 1735.409** (Blast Radius: 66.354 * Doc Risk: 26.1538%)
- `ruff-0.15.9/crates/ruff_python_ast/src/nodes.rs` -> **Severity: 915.379** (Blast Radius: 17.675 * Doc Risk: 51.7895%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 66608 call pairs -- scoped 40.3%, unique 0.0%, ambiguous 23.6%, external 36.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 64994 | 41.1% | 0.0% | 23.9% | 34.9% |
| python | 1608 | 5.8% | 0.0% | 9.9% | 84.3% |
| embedded_python | 6 | 16.7% | 0.0% | 16.7% | 66.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1696 source files by call graph, 0 headers by include count, 724 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `ruff-0.15.9/crates/ruff_linter/src/checkers/ast/mod.rs` | 591 (+135 possible) | 798 | 268 |
| `ruff-0.15.9/crates/ruff_python_semantic/src/model.rs` | 459 (+5 possible) | 760 | 885 |
| `ruff-0.15.9/crates/ruff_python_formatter/src/string/docstring.rs` | 374 (+2 possible) | 684 | 1117 |
| `ruff-0.15.9/crates/ruff_diagnostics/src/fix.rs` | 358 | 430 | 167 |
| `ruff-0.15.9/crates/ruff_diagnostics/src/edit.rs` | 308 (+16 possible) | 404 | 247 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| anyhow | 167 | 215 | 0 |
| rustc_hash | 106 | 137 | 0 |
| itertools | 81 | 90 | 0 |
| test_case | 63 | 63 | 0 |
| lsp_types | 33 | 80 | 0 |
| regex | 29 | 32 | 0 |
| log | 21 | 28 | 0 |
| insta | 18 | 19 | 0 |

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
