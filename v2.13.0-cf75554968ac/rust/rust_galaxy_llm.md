# ARCHITECTURAL_BRIEF: rust
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/rust-lang/rust.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 37250 analyzed artifact(s), 2506324 LOC.
- **Load-bearing artifact:** `library/std/src/lib.rs` -- 2227 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/tools/clippy/clippy_lints/src/lib.rs` -- pulls in 381 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/ui/expr/if/expr-stack-overflow.rs` at magnitude 15452.42 (structural weight, not risk).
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
| Total Artifacts | 58763 |
| Analyzed Artifacts (Scanned) | 37250 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 21513 |
| Total LOC | 2506324 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 63.4% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.632 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1515 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 11.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 565 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 34812 | 2433729 | 93.5% |
| MARKDOWN | 1378 | 0 | 3.7% |
| PLAINTEXT | 220 | 0 | 0.6% |
| SHELL | 140 | 14730 | 0.4% |
| JAVASCRIPT | 129 | 13717 | 0.3% |
| C | 110 | 8845 | 0.3% |
| HTML | 106 | 1591 | 0.3% |
| DOCKERFILE | 91 | 2825 | 0.2% |
| YAML | 68 | 5001 | 0.2% |
| JSON | 38 | 1385 | 0.1% |
| PYTHON | 33 | 6512 | 0.1% |
| TYPESCRIPT | 29 | 6437 | 0.1% |
| XML | 28 | 0 | 0.1% |
| CPP | 19 | 3856 | 0.1% |
| CSS | 11 | 4316 | 0.0% |
| MAKEFILE | 10 | 266 | 0.0% |
| BATCH | 9 | 39 | 0.0% |
| ASSEMBLY | 6 | 270 | 0.0% |
| POWERSHELL | 4 | 2080 | 0.0% |
| M4 | 3 | 30 | 0.0% |
| NIX | 3 | 118 | 0.0% |
| YACC | 1 | 5 | 0.0% |
| PERL | 1 | 1 | 0.0% |
| LIVECODE | 1 | 571 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 37246 |
| utf-8 | bom | 4 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 33%, State Mutators Files 26%, Generic / Templated Code Files 12%, Declarative / Non-Code 7%, Large Core Modules 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 35646 | 95.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1600 | 4.3% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 21513*

**Composition by Extension & Reason:**
- `.stderr`: 12852x Excluded (Unsupported Extension: '.stderr'), 2004x Unsupported Format (.stderr), 2x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.rs`: 989x Excluded (ignored directory: target), 271x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 202x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.fixed`: 1313x Unsupported Format (.fixed)
- `.diff`: 847x Excluded (Unsupported Extension: '.diff'), 5x Excluded (ignored directory: coverage), 2x Unsupported Format (.diff)
- `.toml`: 543x Unsupported Format (.toml), 21x Excluded (Unsupported Extension: '.toml'), 17x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rast`: 505x Unsupported Format (.rast), 2x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.stdout`: 298x Excluded (Unsupported Extension: '.stdout'), 46x Unsupported Format (.stdout), 13x Excluded (ignored directory: coverage)
- `.mir`: 357x Unsupported Format (.mir)
- `.goml`: 142x Excluded (Unsupported Extension: '.goml')
- `no_extension`: 66x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 54x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 3180 LOC)
- `.coverage`: 99x Excluded (ignored directory: coverage), 1x Excluded (Unsupported Extension: '.coverage')
- `.cov-map`: 100x Excluded (ignored directory: coverage)
- `.lock`: 31x Unsupported Format (.lock), 14x Excluded (Unsupported Extension: '.lock'), 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.snap`: 49x Unsupported Format (.snap)
- `.md`: 38x Excluded (ignored directory: docs), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 1226 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 3.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.6 | 14.5 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 4.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 74.6 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 84.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 21678 | 4214 | 1 | `src/tools/clippy/clippy_lints/src/lib.rs` |
| cleanup | 2035 | 820 | 0 | `tests/ui/borrowck/borrowck-field-sensitivity-rpass.rs` |
| guards | 72544 | 10256 | 4 | `library/std/src/sys/pal/windows/c/windows_sys.rs` |
| danger | 38257 | 6213 | 2 | `src/tools/rust-analyzer/crates/ide/src/hover/tests.rs` |
| concurrency | 16211 | 2930 | 0 | `src/librustdoc/html/static/js/search.js` |
| connectivity | 142811 | 16812 | 6 | `library/stdarch/crates/core_arch/src/x86/avx512f.rs` |
| io | 4504 | 1063 | 0 | `library/std/src/fs/tests.rs` |
| crypto | 3 | 3 | 0 | `src/bootstrap/bootstrap.py` |
| ipc | 319 | 239 | 0 | `src/bootstrap/bootstrap.py` |
| time | 1124 | 231 | 0 | `library/coretests/tests/time.rs` |
| serialization | 210 | 102 | 0 | `src/tools/rustdoc-js/tester.js` |
| regex | 361 | 138 | 0 | `src/tools/clippy/tests/ui/regex.rs` |
| events | 5320 | 879 | 0 | `compiler/rustc_trait_selection/src/traits/select/mod.rs` |
| tests | 56241 | 6214 | 2 | `library/alloc/src/collections/btree/map/tests.rs` |
| docs | 331394 | 7018 | 4 | `library/stdarch/crates/core_arch/src/x86/avx512f.rs` |
| debt | 26615 | 6954 | 1 | `library/std_detect/tests/cpu-detection.rs` |
| mutation | 325283 | 19975 | 14 | `library/stdarch/crates/core_arch/src/x86/avx512f.rs` |
| dead_code | 45955 | 24710 | 2 | `library/stdarch/crates/stdarch-gen-loongarch/lasxintrin.h` |
| credential | 107 | 44 | 0 | `tests/codegen-llvm/sanitizer/cfi/emit-type-metadata-id-itanium-cxx-abi-trait-types.rs` |
| threat | 339 | 50 | 0 | `tests/ui/diagnostic-width/non-1-width-unicode-multiline-label.rs` |
| ml_ai | 9658 | 1319 | 0 | `library/stdarch/crates/core_arch/src/x86/avx512f.rs` |
| ui | 337 | 44 | 0 | `src/librustdoc/html/static/css/rustdoc.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `library/std/src/fs/tests.rs` (Hits: 239)
- `library/std/src/net/tcp/tests.rs` (Hits: 75)
- `library/std/src/os/unix/net/tests.rs` (Hits: 53)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`library/std/src/lib.rs`) — 2227 inbound connections
2. **mod.rs** (`library/core/src/ops/mod.rs`) — 1122 inbound connections
3. **string.rs** (`library/alloc/src/string.rs`) — 1103 inbound connections
4. **mod.rs** (`library/core/src/mem/mod.rs`) — 1090 inbound connections
5. **mod.rs** (`compiler/rustc_middle/src/ty/mod.rs`) — 979 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`src/tools/clippy/clippy_lints/src/lib.rs`) — 381 outbound dependencies
2. **lib.rs** (`src/tools/rust-analyzer/crates/hir/src/lib.rs`) — 285 outbound dependencies
3. **mod.rs** (`compiler/rustc_middle/src/ty/mod.rs`) — 278 outbound dependencies
4. **SUMMARY.md** (`src/doc/rustc-dev-guide/src/SUMMARY.md`) — 229 outbound dependencies
5. **lib.rs** (`src/tools/clippy/clippy_utils/src/lib.rs`) — 212 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `banana` **(Many-Argument Workhorses)** (@ `tests/ui/expr/if/expr-stack-overflow.rs`) -> Impact: **15244.1** | LOC: 10415
  * *Intent:* //! regression test for <https://github.com/rust-lang/rust/issues/74564> //@ build-pass // ignore-tidy-filelength
- `initSearch` **(Many-Argument Workhorses)** (@ `src/librustdoc/html/static/js/search.js`) -> Impact: **2305.8** | LOC: 5515
  * *Intent:* /** */
- `emulate_foreign_item_inner` **(Many-Argument Workhorses)** (@ `src/tools/miri/src/shims/unix/foreign_items.rs`) -> Impact: **1225.5** | LOC: 1190
- `execQuery` **(Many-Argument Workhorses)** (@ `src/librustdoc/html/static/js/search.js`) -> Impact: **1130.7** | LOC: 2614
  * *Intent:* /** * Executes the parsed query and builds a {ResultsTable}. * * - The parsed user query * */
- `_x` **(Many-Argument Workhorses)** (@ `src/etc/completions/x.sh`) -> Impact: **1058.4** | LOC: 4282
- `eval_simd_intrinsic` **(Many-Argument Workhorses)** (@ `compiler/rustc_const_eval/src/interpret/intrinsics/simd.rs`) -> Impact: **836.0** | LOC: 792
  * *Intent:* /// Returns `true` if emulation happened. /// Here we implement the intrinsics that are common to all CTFE instances; individual machines can add thei...
- `emulate_foreign_item_inner` **(Many-Argument Workhorses)** (@ `src/tools/miri/src/shims/windows/foreign_items.rs`) -> Impact: **804.0** | LOC: 1187
- `loadDatabase` **(Many-Argument Workhorses)** (@ `src/librustdoc/html/static/js/stringdex.js`) -> Impact: **678.5** | LOC: 2595
  * *Intent:* /** */
- `exec_intrinsic` **(Many-Argument Workhorses)** (@ `src/tools/rust-analyzer/crates/hir-ty/src/mir/eval/shim.rs`) -> Impact: **618.1** | LOC: 783
- `emulate_foreign_item_inner` **(Many-Argument Workhorses)** (@ `src/tools/miri/src/shims/foreign_items.rs`) -> Impact: **577.8** | LOC: 631

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `library/stdarch/crates/core_arch/src/x86` | 49 | 39911.82 | 2.42% | 2.27% |
| `tests/ui/expr/if` | 24 | 15694.08 | 4.47% | 0.0% |
| `src/librustdoc/html/static/js` | 11 | 13893.52 | 28.37% | 32.57% |
| `compiler/rustc_mir_transform/src` | 78 | 12410.34 | 10.88% | 64.08% |
| `compiler/rustc_parse/src/parser` | 16 | 10961.34 | 10.2% | 8.94% |
| `compiler/rustc_hir_typeck/src` | 27 | 10537.94 | 7.39% | 20.67% |
| `compiler/rustc_resolve/src` | 12 | 10258.12 | 10.52% | 18.49% |
| `compiler/rustc_middle/src/ty` | 38 | 8402.58 | 6.28% | 38.6% |
| `compiler/rustc_lint/src` | 53 | 8232.54 | 6.82% | 14.93% |
| `compiler/rustc_borrowck/src/diagnostics` | 13 | 6583.38 | 9.62% | 23.26% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/tools/clippy/.github/ISSUE_TEMPLATE/false_negative.yml` -> **100.0%** Exposure
- `compiler/rustc_codegen_ssa/src/back/linker.rs` -> **100.0%** Exposure
- `compiler/rustc_middle/src/query/into_query_key.rs` -> **100.0%** Exposure
- `compiler/rustc_middle/src/query/keys.rs` -> **100.0%** Exposure
- `compiler/rustc_mir_transform/src/post_analysis_normalize.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `compiler/rustc_ast/src/util/comments.rs` -> **100.0%** Exposure
- `compiler/rustc_codegen_cranelift/scripts/rustc-clif.rs` -> **100.0%** Exposure
- `compiler/rustc_codegen_cranelift/scripts/rustdoc-clif.rs` -> **100.0%** Exposure
- `compiler/rustc_codegen_gcc/build_system/src/fuzz/reduce.rs` -> **100.0%** Exposure
- `compiler/rustc_session/src/config/cfg.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `library/stdarch/crates/stdarch-gen-loongarch/lasxintrin.h` -> **555** Orphaned Functions | **0** Duplicates
- `compiler/rustc_codegen_ssa/src/back/linker.rs` -> **0** Orphaned Functions | **114** Duplicates
- `compiler/rustc_llvm/llvm-wrapper/RustWrapper.cpp` -> **105** Orphaned Functions | **0** Duplicates
- `tests/ui/delegation/generics/mapping/trait-to-trait-pass.rs` -> **1** Orphaned Functions | **98** Duplicates
- `tests/ui/lint/improper-ctypes/lint-enum.rs` -> **88** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/ci/citool/tests/jobs.rs` -> **100.0%** Exposure
- `src/ci/citool/tests/test-jobs.yml` -> **99.9973%** Exposure
- `src/ci/github-actions/jobs.yml` -> **98.5331%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `46` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `111882` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/ui/expr/if/expr-stack-overflow.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 9.92)
- **Top Global Matches:** file_cluster_1: 9.92, file_cluster_3: 48.987, file_cluster_8: 70.632
- **Magnitude:** 15452.42 | **LOC:** 10421 | **CtrlFlow:** 99.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (13.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `banana` **(Many-Argument Workhorses)** (Impact: 15244.1)
    * *Intent:* //! regression test for <https://github.com/rust-lang/rust/issues/74564> //@ build-pass // ignore-ti...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10410`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `library/stdarch/crates/core_arch/src/x86/avx512f.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.91)
- **Top Global Matches:** file_cluster_13: 7.91, file_cluster_15: 9.464, file_cluster_16: 10.163
- **Magnitude:** 15312.44 | **LOC:** 62633 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (92.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.8%), Debt Markers (formerly Tech Debt) (7.7%)
- **Documentation Coverage:** 47.672% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mm512_set_epi8` **(Many-Argument Workhorses)** (Impact: 12.1)
    * *Intent:* /// Set packed 8-bit integers in dst with the supplied values. /// /// [Intel's documentation](https...
  * `_mm512_set_epi16` **(Many-Argument Workhorses)** (Impact: 8.0)
    * *Intent:* /// Set packed 16-bit integers in dst with the supplied values. /// /// [Intel's documentation](http...
  * `_mm512_alignr_epi32` **(Many-Argument Workhorses)** (Impact: 7.3)
    * *Intent:* /// Concatenate a and b into a 128-byte immediate result, shift the result right by imm8 32-bit elem...
  * `_mm512_mask_slli_epi32` **(Many-Argument Workhorses)** (Impact: 7.0)
    * *Intent:* /// Shift packed 32-bit integers in a left by imm8 while shifting in zeros, and store the results in...
  * `_mm256_mask_slli_epi32` **(Many-Argument Workhorses)** (Impact: 7.0)
    * *Intent:* /// Shift packed 32-bit integers in a left by imm8 while shifting in zeros, and store the results in...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 9673`, Calls & Signatures With Arguments `args: 4406`, Function Declarations `func_start: 4401`, Class / Struct Declarations `class_start: 50`
* *Risk/State:* State Mutation `state_mutation: 82`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 18`
* *Architecture:* Public / Exported Surface `api: 4323`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 10212`, Test Assertions `test: 260`, Immutability (const/readonly/final) `immutability_locks: 1206`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 8):` core::hint::unreachable_unchecked, crate::arch::asm, crate::core_arch::assert_eq_const, crate::core_arch::simd::*, crate::core_arch::x86::*, crate::hint::black_box, crate::intrinsics::fmaf32, crate::intrinsics::fmaf64...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/librustdoc/html/static/js/search.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.857)
- **Top Global Matches:** file_cluster_8: 8.857, file_cluster_6: 11.286, file_cluster_4: 19.182
- **Magnitude:** 8179.5 | **LOC:** 5573 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.5%)
- **Documentation Coverage:** 16.4353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initSearch` **(Many-Argument Workhorses)** (Impact: 2305.8)
    * *Intent:* /** */
  * `execQuery` **(Many-Argument Workhorses)** (Impact: 1130.7)
    * *Intent:* /** * Executes the parsed query and builds a {ResultsTable}. * * - The parsed user query * */
  * `innerRunTypeQuery` **(Many-Argument Workhorses)** (Impact: 260.4)
  * `formatDisplayTypeSignature` **(Many-Argument Workhorses)** (Impact: 211.6)
    * *Intent:* /** * Add extra data to result objects, and filter items that have been * marked for removal. * * Th...
  * `unifyFunctionTypes` **(Many-Argument Workhorses)** (Impact: 179.5)
    * *Intent:* * - Map query generics to function generics (never modified). * - Called for each `mgens` solution. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 52 instances
* *Amplified Cascading Flux:* 420 instances
* *Async & Concurrency (weighted view):* 466
* *State Mutation (weighted view):* 1351
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 766`, Structural Keywords (return/def/void/export) `structural_boundaries: 644`, Calls & Signatures With Arguments `args: 200`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 511`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 206`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 164`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `library/stdarch/crates/core_arch/src/x86/avx512fp16.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.031)
- **Top Global Matches:** file_cluster_13: 7.031, file_cluster_15: 9.185, file_cluster_0: 9.502
- **Magnitude:** 6333.2 | **LOC:** 27594 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.011; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (89.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (46.8%), Debt Markers (formerly Tech Debt) (7.7%)
- **Documentation Coverage:** 68.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mm512_set_ph` **(Many-Argument Workhorses)** (Impact: 7.9)
    * *Intent:* /// Set packed half-precision (16-bit) floating-point elements in dst with the supplied values. /// ...
  * `_mm512_setr_ph` **(Many-Argument Workhorses)** (Impact: 7.9)
    * *Intent:* /// Set packed half-precision (16-bit) floating-point elements in dst with the supplied values in re...
  * `_mm_mask_fmadd_round_sh` **(Many-Argument Workhorses)** (Impact: 5.6)
    * *Intent:* /// Multiply the lower half-precision (16-bit) floating-point elements in a and b, and add the inter...
  * `_mm_mask3_fmadd_round_sh` **(Many-Argument Workhorses)** (Impact: 5.6)
    * *Intent:* /// Multiply the lower half-precision (16-bit) floating-point elements in a and b, and add the inter...
  * `_mm_maskz_fmadd_round_sh` **(Many-Argument Workhorses)** (Impact: 5.6)
    * *Intent:* /// Multiply the lower half-precision (16-bit) floating-point elements in a and b, and add the inter...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 4048`, Calls & Signatures With Arguments `args: 1992`, Function Declarations `func_start: 1992`
* *Risk/State:* State Mutation `state_mutation: 35`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1843`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 6405`, Test Assertions `test: 60`, Immutability (const/readonly/final) `immutability_locks: 349`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` crate::arch::asm, crate::core_arch::assert_eq_const, crate::core_arch::simd::*, crate::core_arch::x86::*, crate::intrinsics::fmaf16, crate::intrinsics::simd::*, crate::ptr, crate::ptr::addr_of...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `library/stdarch/crates/core_arch/src/x86/avx512bw.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 12.806)
- **Top Global Matches:** file_cluster_13: 12.806, file_cluster_15: 13.779, file_cluster_16: 14.03
- **Magnitude:** 5461.1 | **LOC:** 22275 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (90.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.1%)
- **Documentation Coverage:** 66.9864% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mm512_alignr_epi8` **(Type Conversions)** (Impact: 17.4)
    * *Intent:* /// Concatenate pairs of 16-byte blocks in a and b into a 32-byte temporary result, shift the result...
  * `_mm512_bslli_epi128` **(I/O & Config Routines)** (Impact: 10.2)
    * *Intent:* /// Shift 128-bit lanes in a left by imm8 bytes while shifting in zeros, and store the results in ds...
  * `_mm512_bsrli_epi128` **(I/O & Config Routines)** (Impact: 10.2)
    * *Intent:* /// Shift 128-bit lanes in a right by imm8 bytes while shifting in zeros, and store the results in d...
  * `mask` **(Type Conversions)** (Impact: 7.3)
  * `mask` **(Type Conversions)** (Impact: 7.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 4231`, Calls & Signatures With Arguments `args: 1718`, Function Declarations `func_start: 1676`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1652`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 2524`, Test Assertions `test: 331`, Immutability (const/readonly/final) `immutability_locks: 126`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 7):` crate::core_arch::assert_eq_const, crate::core_arch::simd::*, crate::core_arch::x86::*, crate::hint::black_box, crate::intrinsics::simd::*, crate::mem, crate::ptr, stdarch_test::assert_instr...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `library/stdarch/crates/core_arch/src/mips/msa.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.721)
- **Top Global Matches:** file_cluster_13: 5.721, file_cluster_2: 8.482, file_cluster_17: 8.966
- **Magnitude:** 4302.4 | **LOC:** 18398 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (80.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.2%), Debt Markers (formerly Tech Debt) (8.9%)
- **Documentation Coverage:** 74.5238% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_msa_binsl_b` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_msa_binsr_b` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_msa_bmnz_v` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_msa_bmz_v` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_msa_bsel_v` **(Annotated & Test Methods)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1487`, Calls & Signatures With Arguments `args: 1573`, Function Declarations `func_start: 1573`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Commented-Out Code `dead_code: 21`, FIXME / HACK Markers `fragile_debt: 15`
* *Architecture:* Public / Exported Surface `api: 1056`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3559`, Test Assertions `test: 527`, Immutability (const/readonly/final) `immutability_locks: 140`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` crate::core_arch::mips::msa::*, crate::core_arch::simd::*, crate::mem, stdarch_test::assert_instr, stdarch_test::simd_test
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/librustdoc/html/static/js/stringdex.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.454)
- **Top Global Matches:** file_cluster_4: 6.454, file_cluster_15: 11.319, file_cluster_6: 11.646
- **Magnitude:** 3971.96 | **LOC:** 4412 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.036; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (83.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.5%)
- **Documentation Coverage:** 14.0806% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadDatabase` **(Many-Argument Workhorses)** (Impact: 678.5)
    * *Intent:* /** */
  * `makeSearchTreeFromBase64` **(Many-Argument Workhorses)** (Impact: 212.8)
    * *Intent:* /** */
  * `makeBranchesFromBinaryData` **(Many-Argument Workhorses)** (Impact: 117.3)
    * *Intent:* /** * "might_have_prefix_branches": SearchTreeBranches<SearchTree>, * "branches": SearchTreeBranches...
  * `constructor` **(Many-Argument Workhorses)** (Impact: 82.7)
    * *Intent:* /** */
  * `intersection` **(Compute Cores)** (Impact: 54.8)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 518 instances
* *Async & Concurrency (weighted view):* 155
* *State Mutation (weighted view):* 1840
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 557`, Structural Keywords (return/def/void/export) `structural_boundaries: 424`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 804`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 197`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.036
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/etc/completions/x.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.197)
- **Top Global Matches:** file_cluster_1: 6.197, file_cluster_3: 48.283, file_cluster_8: 70.101
- **Magnitude:** 3507.3 | **LOC:** 4289 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.8%), Complexity Load (formerly Cognitive Load) (71.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_x` **(Many-Argument Workhorses)** (Impact: 1058.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 657 instances
* *Async & Concurrency (weighted view):* 132
* *State Mutation (weighted view):* 2226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 576`, Structural Keywords (return/def/void/export) `structural_boundaries: 2892`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 912`
* *Architecture:* Async & Concurrency `concurrency: 22`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `library/stdarch/crates/core_arch/src/x86_64/avx512f.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.916)
- **Top Global Matches:** file_cluster_13: 6.916, file_cluster_15: 8.918, file_cluster_2: 8.934
- **Magnitude:** 3369.44 | **LOC:** 13199 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (91.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.2%), Mutation Surface (formerly State Flux) (9.6%)
- **Documentation Coverage:** 98.7572% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_mm512_mask_i64gather_epi32` **(Type Conversions)** (Impact: 2.8)
  * `test_mm512_i32scatter_pd` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_mm512_mask_i32scatter_pd` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_mm512_i64scatter_pd` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_mm512_mask_i64scatter_pd` **(Annotated & Test Methods)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 5294`, Calls & Signatures With Arguments `args: 1234`, Function Declarations `func_start: 1228`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 1216`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 168`, Test Assertions `test: 220`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 6):` crate::core_arch::assert_eq_const, crate::core_arch::simd::*, crate::core_arch::x86::*, crate::core_arch::x86_64::*, crate::hint::black_box, crate::mem::transmute, stdarch_test::assert_instr, stdarch_test::simd_test
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `compiler/rustc_trait_selection/src/error_reporting/traits/suggestions.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.321)
- **Top Global Matches:** file_cluster_8: 9.321, file_cluster_3: 17.533, file_cluster_6: 20.497
- **Magnitude:** 3332.5 | **LOC:** 6062 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **93**; blast radius 0.013; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.1%), Mutation Surface (formerly State Flux) (52.2%), Guard Balance (formerly Safety Score) (49.7%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `note_obligation_cause_code` **(Many-Argument Workhorses)** (Impact: 485.4)
  * `note_function_argument_obligation` **(Many-Argument Workhorses)** (Impact: 185.2)
  * `suggest_dereferences` **(Many-Argument Workhorses)** (Impact: 140.8)
    * *Intent:* /// Provide a suggestion to dereference arguments to functions and binary operators, if that /// wou...
  * `suggest_add_reference_to_arg` **(Many-Argument Workhorses)** (Impact: 138.5)
  * `point_at_assoc_type_restriction` **(Many-Argument Workhorses)** (Impact: 99.7)
    * *Intent:* /// On `impl` evaluation cycles, look for `Self::AssocTy` restrictions in `where` clauses, explain /...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 98 instances
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 699`, Structural Keywords (return/def/void/export) `structural_boundaries: 1214`, Calls & Signatures With Arguments `args: 256`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 128`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 22`
* *Architecture:* Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 181`, Documentation Blocks `doc: 96`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.013
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 75):` crate::error_reporting::TypeErrCtxt, crate::errors, crate::infer::InferCtxtExt, crate::traits::ImplDerivedCause, crate::traits::NormalizeExt, crate::traits::ObligationCtxt, crate::traits::query::evaluate_obligation::InferCtxtExt, itertools::EitherOrBoth...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `library/std/src/sys/pal/windows/c/windows_sys.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 9.189)
- **Top Global Matches:** file_cluster_13: 9.189, file_cluster_17: 9.356, file_cluster_15: 9.84
- **Magnitude:** 3107.86 | **LOC:** 3664 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 0.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (70.0%), Complexity Load (formerly Cognitive Load) (5.5%)
- **Documentation Coverage:** 94.4% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_u128` **(Type Conversions)** (Impact: 1.8)
  * `default` **(State Mutators)** (Impact: 1.1)
  * `default` **(State Mutators)** (Impact: 1.1)
  * `default` **(State Mutators)** (Impact: 1.1)
  * `default` **(State Mutators)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 314`, Calls & Signatures With Arguments `args: 190`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 74`
* *Risk/State:* Duplicated Logic `duplicate_logic: 49`
* *Architecture:* Public / Exported Surface `api: 2979`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2396`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `compiler/rustc_hir_typeck/src/method/suggest.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.226)
- **Top Global Matches:** file_cluster_8: 7.226, file_cluster_6: 16.642, file_cluster_3: 21.277
- **Magnitude:** 3036.5 | **LOC:** 4893 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **85**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (54.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.7%), Guard Balance (formerly Safety Score) (50.2%)
- **Documentation Coverage:** 73.1343% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `suggest_traits_to_import` **(Many-Argument Workhorses)** (Impact: 433.5)
  * `handle_unsatisfied_predicates` **(Many-Argument Workhorses)** (Impact: 328.6)
  * `report_method_error` **(Many-Argument Workhorses)** (Impact: 106.8)
  * `report_failed_method_call_on_numerical_infer_var` **(Many-Argument Workhorses)** (Impact: 103.8)
  * `note_candidates_on_method_error` **(Many-Argument Workhorses)** (Impact: 102.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 82 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 280
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 588`, Structural Keywords (return/def/void/export) `structural_boundaries: 895`, Calls & Signatures With Arguments `args: 252`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 116`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 13`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 139`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 76):` core::ops::ControlFlow, crate::Expectation, crate::FnCtxt, crate::errors, crate::errors::CandidateTraitNote, crate::errors::NoAssociatedItem, crate::method::probe::UnsatisfiedPredicates, hir::Expr...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `library/stdarch/crates/core_arch/src/x86/avx512dq.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.205)
- **Top Global Matches:** file_cluster_13: 7.205, file_cluster_0: 9.367, file_cluster_15: 9.539
- **Magnitude:** 2615.7 | **LOC:** 11178 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.011; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (81.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (46.5%), Complexity Load (formerly Cognitive Load) (2.6%)
- **Documentation Coverage:** 68.2578% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mm512_inserti32x8` **(Annotated & Test Methods)** (Impact: 4.9)
    * *Intent:* /// Copy a to dst, then insert 256 bits (composed of 8 packed 32-bit integers) from b into dst at th...
  * `_mm512_insertf32x8` **(Annotated & Test Methods)** (Impact: 4.8)
    * *Intent:* // Insert /// Copy a to dst, then insert 256 bits (composed of 8 packed single-precision (32-bit) fl...
  * `_mm512_inserti64x2` **(Annotated & Test Methods)** (Impact: 4.4)
    * *Intent:* /// Copy a to dst, then insert 128 bits (composed of 2 packed 64-bit integers) from b into dst at th...
  * `_mm512_insertf64x2` **(Annotated & Test Methods)** (Impact: 4.3)
    * *Intent:* /// Copy a to dst, then insert 128 bits (composed of 2 packed double-precision (64-bit) floating-poi...
  * `_mm256_inserti64x2` **(Annotated & Test Methods)** (Impact: 4.3)
    * *Intent:* /// Copy a to dst, then insert 128 bits (composed of 2 packed 64-bit integers) from b into dst at th...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 1660`, Calls & Signatures With Arguments `args: 858`, Function Declarations `func_start: 858`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 798`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 2515`, Test Assertions `test: 55`, Immutability (const/readonly/final) `immutability_locks: 201`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` crate::core_arch::assert_eq_const, crate::core_arch::simd::*, crate::core_arch::x86::*, crate::intrinsics::simd::*, crate::mem::transmute, self::*, stdarch_test::simd_test
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `compiler/rustc_borrowck/src/diagnostics/conflict_errors.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.389)
- **Top Global Matches:** file_cluster_8: 9.389, file_cluster_3: 17.161, file_cluster_6: 20.727
- **Magnitude:** 2608.1 | **LOC:** 4741 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **105**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (56.9%), Guard Balance (formerly Safety Score) (49.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.9%)
- **Documentation Coverage:** 77.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `suggest_ref_or_clone` **(Many-Argument Workhorses)** (Impact: 189.7)
  * `suggest_cloning` **(Many-Argument Workhorses)** (Impact: 124.5)
  * `report_use_of_moved_or_uninitialized` **(Many-Argument Workhorses)** (Impact: 117.0)
  * `suggest_slice_method_if_applicable` **(Many-Argument Workhorses)** (Impact: 101.6)
  * `explain_iterator_advancement_in_for_loop_if_applicable` **(Many-Argument Workhorses)** (Impact: 95.3)
    * *Intent:* /// Suggest using `while let` for call `next` on an iterator in a for loop. /// /// For example: ///...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 558`, Structural Keywords (return/def/void/export) `structural_boundaries: 988`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 112`, Commented-Out Code `dead_code: 19`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 16`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 146`, Documentation Blocks `doc: 110`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 73):` crate::InitializationRequiringAction, crate::MirBorrowckCtxt, crate::WriteKind, crate::borrow_set::BorrowData, crate::borrow_set::TwoPhaseActivation, crate::borrowck_errors, crate::diagnostics::CapturedMessageOpt, crate::diagnostics::call_kind...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `library/stdarch/crates/core_arch/src/hexagon/v128.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.166)
- **Top Global Matches:** file_cluster_13: 7.166, file_cluster_0: 8.51, file_cluster_2: 9.347
- **Magnitude:** 2533.44 | **LOC:** 7490 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.015; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.8%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `q6_vgather_aqrmvh` **(Generic / Templated Code)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vtmp.h=vgather(Rt32,Mu2,Vv32.h).h` /// /// This is a compound operation composed of mu...
  * `q6_vgather_aqrmww` **(Generic / Templated Code)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vtmp.h=vgather(Rt32,Mu2,Vvv32.w).h` /// /// This is a compound operation composed of m...
  * `q6_vgather_aqrmvw` **(Generic / Templated Code)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vtmp.w=vgather(Rt32,Mu2,Vv32.w).w` /// /// This is a compound operation composed of mu...
  * `q6_vscatter_qrmvhv` **(State Mutators)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vscatter(Rt32,Mu2,Vv32.h).h=Vw32` /// /// This is a compound operation composed of mul...
  * `q6_vscatter_qrmwwv` **(State Mutators)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vscatter(Rt32,Mu2,Vvv32.w).h=Vw32` /// /// This is a compound operation composed of mu...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 952`, Function Declarations `func_start: 952`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 479`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2036`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` crate::intrinsics::simd::simd_add, crate::intrinsics::simd::simd_and, crate::intrinsics::simd::simd_or, crate::intrinsics::simd::simd_sub, crate::intrinsics::simd::simd_xor, stdarch_test::assert_instr
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `library/stdarch/crates/core_arch/src/hexagon/v64.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.166)
- **Top Global Matches:** file_cluster_13: 7.166, file_cluster_0: 8.51, file_cluster_2: 9.347
- **Magnitude:** 2533.44 | **LOC:** 7490 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.015; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.8%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `q6_vgather_aqrmvh` **(Generic / Templated Code)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vtmp.h=vgather(Rt32,Mu2,Vv32.h).h` /// /// This is a compound operation composed of mu...
  * `q6_vgather_aqrmww` **(Generic / Templated Code)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vtmp.h=vgather(Rt32,Mu2,Vvv32.w).h` /// /// This is a compound operation composed of m...
  * `q6_vgather_aqrmvw` **(Generic / Templated Code)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vtmp.w=vgather(Rt32,Mu2,Vv32.w).w` /// /// This is a compound operation composed of mu...
  * `q6_vscatter_qrmvhv` **(State Mutators)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vscatter(Rt32,Mu2,Vv32.h).h=Vw32` /// /// This is a compound operation composed of mul...
  * `q6_vscatter_qrmwwv` **(State Mutators)** (Impact: 3.3)
    * *Intent:* /// `if (Qs4) vscatter(Rt32,Mu2,Vvv32.w).h=Vw32` /// /// This is a compound operation composed of mu...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 952`, Function Declarations `func_start: 952`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 479`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2036`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` crate::intrinsics::simd::simd_add, crate::intrinsics::simd::simd_and, crate::intrinsics::simd::simd_or, crate::intrinsics::simd::simd_sub, crate::intrinsics::simd::simd_xor, stdarch_test::assert_instr
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `compiler/rustc_resolve/src/late/diagnostics.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.862)
- **Top Global Matches:** file_cluster_8: 8.862, file_cluster_6: 9.474, file_cluster_4: 17.473
- **Magnitude:** 2425.74 | **LOC:** 4585 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **92**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.1%), Guard Balance (formerly Safety Score) (49.2%), Mutation Surface (formerly State Flux) (40.7%)
- **Documentation Coverage:** 70.8861% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `smart_resolve_context_dependent_help` **(Many-Argument Workhorses)** (Impact: 242.2)
    * *Intent:* /// Provides context-dependent help for errors reported by the `smart_resolve_path_fragment` /// fun...
  * `add_missing_lifetime_specifiers_label` **(Many-Argument Workhorses)** (Impact: 209.7)
  * `try_lookup_name_relaxed` **(Many-Argument Workhorses)** (Impact: 144.1)
  * `suggest_assoc_type_from_bounds` **(Many-Argument Workhorses)** (Impact: 121.4)
    * *Intent:* /// This does best-effort work to generate suggestions for associated types.
  * `make_base_error` **(Many-Argument Workhorses)** (Impact: 112.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 577`, Structural Keywords (return/def/void/export) `structural_boundaries: 880`, Calls & Signatures With Arguments `args: 248`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 8`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 136`, Documentation Blocks `doc: 81`, Test Assertions `test: 6`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 39):` crate::Finalize, crate::Module, crate::ModuleKind, crate::ModuleOrUniformRoot, crate::ParentScope, crate::PathResult, crate::PathSource, crate::Resolver...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `library/stdarch/crates/stdarch-gen-loongarch/lasxintrin.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.103)
- **Top Global Matches:** file_cluster_15: 6.103, file_cluster_17: 6.923, file_cluster_2: 7.335
- **Magnitude:** 2230.24 | **LOC:** 5533 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Connectivity (formerly Api Exposure) (16.3%)
- **Documentation Coverage:** 60.325% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__lasx_xvmadd_b` **(Parameter Forwarders)** (Impact: 2.2)
  * `__lasx_xvmadd_h` **(Parameter Forwarders)** (Impact: 2.2)
  * `__lasx_xvmadd_w` **(Parameter Forwarders)** (Impact: 2.2)
  * `__lasx_xvmadd_d` **(Parameter Forwarders)** (Impact: 2.2)
  * `__lasx_xvmsub_b` **(Parameter Forwarders)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 599`, Calls & Signatures With Arguments `args: 555`, Function Declarations `func_start: 555`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Unreferenced Definitions `unreferenced_by_name: 555`
* *Architecture:* Public / Exported Surface `api: 1133`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 1):` lsxintrin.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `compiler/rustc_resolve/src/late.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.253)
- **Top Global Matches:** file_cluster_4: 7.253, file_cluster_0: 10.529, file_cluster_12: 10.877
- **Magnitude:** 2206.4 | **LOC:** 5611 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **102**; blast radius 0.014; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.1%), Guard Balance (formerly Safety Score) (52.8%)
- **Documentation Coverage:** 84.4156% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `smart_resolve_path_fragment` **(Many-Argument Workhorses)** (Impact: 133.0)
  * `with_generic_param_rib` **(Many-Argument Workhorses)** (Impact: 94.1)
  * `resolve_anonymous_lifetime` **(Many-Argument Workhorses)** (Impact: 91.5)
  * `resolve_elided_lifetimes_in_path` **(Many-Argument Workhorses)** (Impact: 91.2)
  * `resolve_qpath` **(Many-Argument Workhorses)** (Impact: 52.6)
    * *Intent:* /// Handles paths that may refer to associated items.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 99 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 393
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 474`, Structural Keywords (return/def/void/export) `structural_boundaries: 875`, Calls & Signatures With Arguments `args: 361`, Function Declarations `func_start: 131`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 195`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 19`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 274`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.014
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 43):` diagnostics, LifetimeBinderKind::*, ResolutionError::*, crate::BindingError, crate::BindingKey, crate::Decl, crate::DelegationFnSig, crate::Finalize...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `compiler/rustc_parse/src/parser/expr.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.941)
- **Top Global Matches:** file_cluster_4: 6.941, file_cluster_16: 11.957, file_cluster_12: 12.002
- **Magnitude:** 2161.64 | **LOC:** 4451 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **110**; blast radius 0.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.0%), Guard Balance (formerly Safety Score) (51.4%), Mutation Surface (formerly State Flux) (45.3%)
- **Documentation Coverage:** 52.1505% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_expr_bottom` **(Compute Cores)** (Impact: 128.1)
    * *Intent:* /// At the bottom (top?) of the precedence hierarchy, /// Parses things like parenthesized exprs, ma...
  * `parse_expr_assoc_rest_with` **(Many-Argument Workhorses)** (Impact: 108.7)
    * *Intent:* /// Parses the rest of an associative expression (i.e. the part after the lhs) with operators /// of...
  * `parse_struct_fields` **(Many-Argument Workhorses)** (Impact: 87.3)
  * `parse_arm` **(Compute Cores)** (Impact: 60.7)
  * `parse_expr_labeled` **(Many-Argument Workhorses)** (Impact: 59.3)
    * *Intent:* /// Parse `'label: $expr`. The label is already parsed.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 55 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 662`, Structural Keywords (return/def/void/export) `structural_boundaries: 856`, Calls & Signatures With Arguments `args: 314`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 88`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 12`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 130`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 43):` FloatComponent::*, ast::CoroutineKind, ast::ForLoopKind, ast::GenBlockKind, ast::MatchKind, ast::Pat, ast::Path, ast::PathSegment...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `library/stdarch/crates/stdarch-gen-loongarch/lsxintrin.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.019)
- **Top Global Matches:** file_cluster_15: 6.019, file_cluster_17: 6.599, file_cluster_2: 7.082
- **Magnitude:** 2093.84 | **LOC:** 5220 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.019; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%)
- **Documentation Coverage:** 60.325% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__lsx_vmadd_b` **(Parameter Forwarders)** (Impact: 2.2)
  * `__lsx_vmadd_h` **(Parameter Forwarders)** (Impact: 2.2)
  * `__lsx_vmadd_w` **(Parameter Forwarders)** (Impact: 2.2)
  * `__lsx_vmadd_d` **(Parameter Forwarders)** (Impact: 2.2)
  * `__lsx_vmsub_b` **(Parameter Forwarders)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 563`, Calls & Signatures With Arguments `args: 519`, Function Declarations `func_start: 519`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* Public / Exported Surface `api: 1061`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.019
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `compiler/rustc_hir_typeck/src/fn_ctxt/suggestions.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.52)
- **Top Global Matches:** file_cluster_6: 7.52, file_cluster_8: 11.926, file_cluster_4: 14.412
- **Magnitude:** 2091.5 | **LOC:** 3743 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **72**; blast radius 0.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.4%), Connectivity (formerly Api Exposure) (27.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.3%)
- **Documentation Coverage:** 52.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `suggest_deref_or_ref` **(Many-Argument Workhorses)** (Impact: 213.8)
    * *Intent:* /// /// ```compile_fail,E0308 /// fn some_fn(s: &str) {} /// /// let x = "hey!".to_owned(); /// some...
  * `suggest_cast` **(Many-Argument Workhorses)** (Impact: 192.8)
  * `suggest_deref_ref_or_into` **(Many-Argument Workhorses)** (Impact: 152.3)
  * `suggest_compatible_variants` **(Many-Argument Workhorses)** (Impact: 100.5)
    * *Intent:* /// If the expected type is an enum (Issue #55250) with any variants whose /// sole field is of the ...
  * `note_type_is_not_clone` **(Many-Argument Workhorses)** (Impact: 91.8)
    * *Intent:* /// Suggest that `&T` was cloned instead of `T` because `T` does not implement `Clone`, /// which is...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 25 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 480`, Structural Keywords (return/def/void/export) `structural_boundaries: 718`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 114`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 58):` core::cmp::min, core::iter, crate::errors, crate::fn_ctxt::rustc_span::BytePos, crate::method::probe, crate::method::probe::IsSuggestion, crate::method::probe::Mode, crate::method::probe::ProbeScope...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `compiler/rustc_parse/src/parser/item.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.652)
- **Top Global Matches:** file_cluster_6: 6.652, file_cluster_4: 12.898, file_cluster_8: 13.062
- **Magnitude:** 2082.54 | **LOC:** 3645 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **56**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.1%), Guard Balance (formerly Safety Score) (50.7%), Mutation Surface (formerly State Flux) (36.9%)
- **Documentation Coverage:** 38.3838% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_item_kind` **(Many-Argument Workhorses)** (Impact: 289.7)
    * *Intent:* /// Parses one of the items allowed by the flags.
  * `parse_fn_front_matter` **(Many-Argument Workhorses)** (Impact: 100.3)
    * *Intent:* /// Parses all the "front matter" (or "qualifiers") for a `fn` declaration, /// up to and including ...
  * `parse_item_impl` **(Many-Argument Workhorses)** (Impact: 85.6)
    * *Intent:* /// Parses an implementation item. /// /// ```ignore (illustrative) /// impl<'a, T> TYPE { /* impl i...
  * `parse_param_general` **(Many-Argument Workhorses)** (Impact: 74.8)
    * *Intent:* /// Parses a single function parameter. /// /// - `self` is syntactically allowed when `first_param`...
  * `recover_missing_kw_before_item` **(Compute Cores)** (Impact: 52.0)
    * *Intent:* /// Recover on encountering a struct, enum, or method definition where the user /// forgot to add th...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 654`, Structural Keywords (return/def/void/export) `structural_boundaries: 717`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 50`, Commented-Out Code `dead_code: 9`, FIXME / HACK Markers `fragile_debt: 13`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 230`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 37):` ast::token::IdentIsRaw, crate::errors, crate::errors::FnPointerCannotBeAsync, crate::errors::FnPointerCannotBeConst, crate::errors::MacroExpandsToAdtField, crate::exp, rustc_ast, rustc_ast::ast::*...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `compiler/rustc_middle/src/ty/print/pretty.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.929)
- **Top Global Matches:** file_cluster_4: 8.929, file_cluster_6: 10.599, file_cluster_0: 14.284
- **Magnitude:** 2071.38 | **LOC:** 3559 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **117** in-repo importer(s); it depends on **67**; blast radius 0.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.1%), Debt Markers (formerly Tech Debt) (52.9%), Guard Balance (formerly Safety Score) (51.4%)
- **Documentation Coverage:** 74.0506% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pretty_print_type` **(Many-Argument Workhorses)** (Impact: 327.6)
  * `pretty_print_opaque_impl_type` **(Many-Argument Workhorses)** (Impact: 195.0)
  * `pretty_print_const_valtree` **(Many-Argument Workhorses)** (Impact: 107.0)
  * `pretty_print_const_scalar_int` **(Many-Argument Workhorses)** (Impact: 88.7)
  * `try_print_visible_def_path_recur` **(Many-Argument Workhorses)** (Impact: 59.0)
    * *Intent:* /// Does the work of `try_print_visible_def_path`, building the /// full definition path recursively...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 56 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 817`, Structural Keywords (return/def/void/export) `structural_boundaries: 590`, Calls & Signatures With Arguments `args: 224`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 68`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 21`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 120`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 60):` crate::mir::UnOp, crate::mir::interpret::AllocRange, crate::mir::interpret::GlobalAlloc, crate::mir::interpret::Pointer, crate::mir::interpret::Provenance, crate::mir::interpret::Scalar, crate::query::IntoQueryKey, crate::query::Providers...
  * `Imported By (In-Degree: 117):` (Excluded from Brief to save tokens)

### `src/librustdoc/html/render/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.749)
- **Top Global Matches:** file_cluster_4: 7.749, file_cluster_6: 9.71, file_cluster_12: 14.005
- **Magnitude:** 2027.98 | **LOC:** 3062 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **90**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Connectivity (formerly Api Exposure) (34.4%)
- **Documentation Coverage:** 82.7957% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render_impl` **(Many-Argument Workhorses)** (Impact: 357.3)
  * `doc_impl_item` **(Many-Argument Workhorses)** (Impact: 211.5)
    * *Intent:* // For trait implementations, the `interesting` output contains all methods that have doc // comment...
  * `render_impl_summary` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `repr_attribute` **(Many-Argument Workhorses)** (Impact: 54.8)
    * *Intent:* /// Compute the *public* `#[repr]` of the item given by `DefId`. /// /// Read more about it here: //...
  * `render_call_locations` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* /// Generates the HTML for example call locations generated via the --scrape-examples flag.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 113 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 404`, Structural Keywords (return/def/void/export) `structural_boundaries: 546`, Calls & Signatures With Arguments `args: 182`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 163`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 81`, Test Assertions `test: 10`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 63):` context, ordered_json, print_item, search_index, sidebar, sorted_template, span_map, tests...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tests/ui/nll/promoted-closure-pair.rs` (RUST) | Magnitude: 2.54 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 4), Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Function Declarations (func_start: 2)
- `tests/ui/consts/const-blocks/const-repeat.rs` (RUST) | Magnitude: 5.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/ui/privacy/private-method.rs` (RUST) | Magnitude: 7.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/ui/consts/const-eval/ice-unhandled-type-122191.rs` (RUST) | Magnitude: 6.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `compiler/rustc_pattern_analysis/tests/intersection.rs` (RUST) | Magnitude: 10.6 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `compiler/rustc_interface/src/limits.rs` (RUST) | Magnitude: 7.98 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Documentation Blocks (doc: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 6)
- `tests/ui/traits/next-solver/canonical/const-region-infer-to-static-in-binder.rs` (RUST) | Magnitude: 1.16 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `library/coretests/tests/iter/adapters/inspect.rs` (RUST) | Magnitude: 6.36 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Test Assertions (test: 10), Variable Declarations (core_var_decl: 10)
- `src/tools/clippy/tests/ui/out_of_bounds_indexing/simple.rs` (RUST) | Magnitude: 0.0 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Calls & Signatures With Arguments (args: 3), Closures & Lambdas (closures: 2), Decorators, Annotations & Attributes (decorators: 2)
- `tests/debuginfo/skip_second_statement_collapse.rs` (RUST) | Magnitude: 8.34 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 5), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/tools/clippy/tests/ui-toml/toml_trivially_copy/test.rs` (RUST) | Magnitude: 0.01 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Decorators, Annotations & Attributes (decorators: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/ui/lint/non-snake-case/allow-snake-case-field-destructuring-issue-89469.rs` (RUST) | Magnitude: 4.64 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/ui/async-await/await-keyword/2015-edition-error-various-positions.rs` (RUST) | Magnitude: 14.84 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Async & Concurrency (concurrency: 10), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 2)
- `tests/ui/cast/cast-from-nil.rs` (RUST) | Magnitude: 1.12 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Test Assertions (test: 1)
- `tests/ui/mut/mutable-class-fields-2.rs` (RUST) | Magnitude: 7.18 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `compiler/rustc_driver_impl/src/signal_handler.rs` (RUST) | Magnitude: 75.02 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 21)
- `src/tools/tidy/src/edition.rs` (RUST) | Magnitude: 0.01 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/mbe/metavar_expr.rs` (RUST) | Magnitude: 0.04 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 229), Calls & Signatures With Arguments (args: 39), Function Declarations (func_start: 39), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 14)
- `compiler/rustc_data_structures/src/sorted_map/tests.rs` (RUST) | Magnitude: 124.14 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Test Assertions (test: 37), State Mutation (state_mutation: 34)
- `library/std/src/sys/net/connection/xous/udp.rs` (RUST) | Magnitude: 317.34 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 366), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Branches & Conditionals (branch: 65), Calls & Signatures With Arguments (args: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `compiler/rustc_codegen_cranelift/example/mini_core_hello_world.rs` (RUST) | Magnitude: 94.62 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 368), Structural Keywords (return/def/void/export) (structural_boundaries: 108), Pointers & Addressing (pointers: 89), Explicit Casts & Conversions (explicit_casts: 61)
- `tests/ui/parser/issues/issue-27255.rs` (RUST) | Magnitude: 1.18 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `tests/assembly-llvm/regparm-module-flag.rs` (RUST) | Magnitude: 12.64 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 7), Decorators, Annotations & Attributes (decorators: 6)
- `tests/ui/consts/const-nullary-enum.rs` (RUST) | Magnitude: 4.86 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Branches & Conditionals (branch: 2), Process Exit, Eval & Shell Execution (high_risk_execution: 2), Global State (globals: 2)
- `tests/ui/span/issue-27522.rs` (RUST) | Magnitude: 2.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `src/tools/miri/tests/pass-dep/libc/prctl-threadname.rs` (RUST) | Magnitude: 0.01 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `src/tools/clippy/tests/ui/manual_pop_if.rs` (RUST) | Magnitude: 0.3 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 192), Branches & Conditionals (branch: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 45)
- `src/tools/clippy/tests/ui/mut_mutex_lock.rs` (RUST) | Magnitude: 0.02 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 30), Space Indentation (indent_spaces: 19), Locks & Synchronization (sync_locks: 14), Variable Declarations (core_var_decl: 13)
- `src/tools/clippy/tests/ui/starts_ends_with.rs` (RUST) | Magnitude: 0.01 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6), Calls & Signatures With Arguments (args: 4)
- `tests/ui/lint/rfc-2383-lint-reason/expect_tool_lint_rfc_2383.rs` (RUST) | Magnitude: 46.1 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Documentation Blocks (doc: 23), Variable Declarations (core_var_decl: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `library/std/src/sys/random/fuchsia.rs` (RUST) | Magnitude: 4.54 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `tests/codegen-llvm/global-allocator-attributes.rs` (RUST) | Magnitude: 9.22 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Pointers & Addressing (pointers: 8), Calls & Signatures With Arguments (args: 4)
- `tests/ui/methods/suggest-method-on-call-for-ambig-receiver.rs` (RUST) | Magnitude: 6.94 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Variable Declarations (core_var_decl: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2)
- `src/tools/miri/tests/pass/adjacent-allocs.rs` (RUST) | Magnitude: 0.01 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)
- `tests/ui/parser/semi-in-let-chain.rs` (RUST) | Magnitude: 10.62 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 3), Short-Circuit Boolean Operators (short_circuit: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/tools/rust-analyzer/crates/ide-assists/src/handlers/expand_rest_pattern.rs` (RUST) | Magnitude: 0.14 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 443), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Calls & Signatures With Arguments (args: 60), Function Declarations (func_start: 51)
- `compiler/rustc_target/src/spec/targets/armv7s_apple_ios.rs` (RUST) | Magnitude: 3.44 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1)
- `tests/ui/use/use-self-type.rs` (RUST) | Magnitude: 4.58 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `compiler/rustc_target/src/spec/base/solaris.rs` (RUST) | Magnitude: 2.78 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `compiler/rustc_target/src/spec/targets/powerpc64_ibm_aix.rs` (RUST) | Magnitude: 4.66 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tests/ui/consts/const-meth-pattern.rs` (RUST) | Magnitude: 3.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Variable Declarations (core_var_decl: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2)
- `tests/ui/inline-const/expr-unsafe-err.rs` (RUST) | Magnitude: 2.56 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Immutability (const/readonly/final) (immutability_locks: 2)
- `tests/ui/macros/issue-57597.rs` (RUST) | Magnitude: 2.5 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Branches & Conditionals (branch: 18), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 12), Preprocessor Directives & Macros (macros: 12)
- `tests/ui/consts/issue-66693.rs` (RUST) | Magnitude: 3.62 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Process Exit, Eval & Shell Execution (high_risk_execution: 6), Error Exits (raise/throw/abort) (panics_and_aborts: 6), Immutability (const/readonly/final) (immutability_locks: 4), Calls & Signatures With Arguments (args: 3)
- `tests/ui/const-ptr/forbidden_slices.rs` (RUST) | Magnitude: 20.38 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Global State (globals: 23), Immutability (const/readonly/final) (immutability_locks: 23), Public / Exported Surface (api: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/tools/rustfmt/tests/source/issue_4675.rs` (RUST) | Magnitude: 0.01 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Preprocessor Directives & Macros (macros: 1)
- `tests/rustdoc-json/traits/has_body.rs` (RUST) | Magnitude: 12.22 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7), Space Indentation (indent_spaces: 7), Unreferenced Definitions (unreferenced_by_name: 7)
- `tests/rustdoc-html/extern/link-extern-crate-title-33178.rs` (RUST) | Magnitude: 13.56 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Public / Exported Surface (api: 2), Decorators, Annotations & Attributes (decorators: 1)
- `tests/ui/simd/portable-intrinsics-arent-exposed.rs` (RUST) | Magnitude: 1.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `tests/ui/consts/const-eval/parse_ints.rs` (RUST) | Magnitude: 1.24 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Global State (globals: 3), Immutability (const/readonly/final) (immutability_locks: 3), Space Indentation (indent_spaces: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `compiler/rustc_span/src/edit_distance.rs` (RUST) | Magnitude: 148.96 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Documentation Blocks (doc: 49), Variable Declarations (core_var_decl: 35)
- `src/tools/unicode-table-generator/src/raw_emitter.rs` (RUST) | Magnitude: 0.2 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 284), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Branches & Conditionals (branch: 44), State Mutation (state_mutation: 33)
- `src/tools/clippy/tests/ui/range_plus_minus_one.rs` (RUST) | Magnitude: 0.06 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 21), Variable Declarations (core_var_decl: 18)
- `src/tools/miri/src/concurrency/genmc/shims.rs` (RUST) | Magnitude: 0.09 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Generics & Type Parameters (generics: 37), Branches & Conditionals (branch: 31)
- `compiler/rustc_trait_selection/src/traits/select/candidate_assembly.rs` (RUST) | Magnitude: 625.16 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1125), Structural Keywords (return/def/void/export) (structural_boundaries: 213), Branches & Conditionals (branch: 128), Calls & Signatures With Arguments (args: 128)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/ui/allocator/no_std-alloc-error-handler-custom.rs` (RUST) | Magnitude: 24.22 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Pointers & Addressing (pointers: 15), Decorators, Annotations & Attributes (decorators: 12)
- `compiler/rustc_data_structures/src/sync.rs` (RUST) | Magnitude: 82.0 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Public / Exported Surface (api: 32), Documentation Blocks (doc: 30)
- `library/coretests/tests/iter/sources.rs` (RUST) | Magnitude: 47.2 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Test Assertions (test: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 30)
- `library/std/src/sys/stdio/solid.rs` (RUST) | Magnitude: 16.88 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 9), Calls & Signatures With Arguments (args: 5)
- `tests/ui/process/no-stdio.rs` (RUST) | Magnitude: 20.4 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/tools/clippy/clippy_lints/src/useless_conversion.rs` (RUST) | Magnitude: 0.27 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 347), Structural Keywords (return/def/void/export) (structural_boundaries: 116), Short-Circuit Boolean Operators (short_circuit: 51), Branches & Conditionals (branch: 50)
- `library/stdarch/crates/stdarch-gen-arm/src/intrinsic.rs` (RUST) | Magnitude: 863.1 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1379), Structural Keywords (return/def/void/export) (structural_boundaries: 325), Branches & Conditionals (branch: 254), Calls & Signatures With Arguments (args: 135)
- `src/tools/clippy/clippy_lints/src/loops/same_item_push.rs` (RUST) | Magnitude: 0.12 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 139), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Generics & Type Parameters (generics: 42), Branches & Conditionals (branch: 21)
- `src/tools/clippy/clippy_lints/src/derivable_impls.rs` (RUST) | Magnitude: 0.13 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 166), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Documentation Blocks (doc: 35), Generics & Type Parameters (generics: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/tools/miri/tests/pass-dep/shims/windows-fs.rs` (RUST) | Magnitude: 0.06 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 299), Structural Keywords (return/def/void/export) (structural_boundaries: 106), Variable Declarations (core_var_decl: 66), snake_case Names (design_snake_case: 65)
- `src/tools/rust-analyzer/crates/proc-macro-srv/proc-macro-test/imp/src/lib.rs` (RUST) | Magnitude: 0.06 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 18)
- `src/tools/rustfmt/tests/source/issue-2179/one.rs` (RUST) | Magnitude: 0.01 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 7), Branches & Conditionals (branch: 6)
- `src/tools/clippy/tests/ui/ptr_offset_with_cast.rs` (RUST) | Magnitude: 0.01 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 15), Explicit Casts & Conversions (explicit_casts: 10)
- `src/tools/clippy/tests/ui/redundant_slicing.rs` (RUST) | Magnitude: 0.0 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 15), Short Names (design_short_vars: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `compiler/rustc_mir_transform/src/validate.rs` (RUST) | Magnitude: 708.16 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1456), Branches & Conditionals (branch: 221), Structural Keywords (return/def/void/export) (structural_boundaries: 208), Variable Declarations (core_var_decl: 101)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `compiler/rustc_codegen_cranelift/build_system/bench.rs` (RUST) | Magnitude: 51.26 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 31)
- `compiler/rustc_mir_transform/src/trivial_const.rs` (RUST) | Magnitude: 30.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Documentation Blocks (doc: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 10)
- `src/tools/clippy/tests/ui/set_contains_or_insert.rs` (RUST) | Magnitude: 0.13 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Branches & Conditionals (branch: 29), State Mutation (state_mutation: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 24)
- `src/tools/rustfmt/tests/source/issue-2179/two.rs` (RUST) | Magnitude: 0.01 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 7), Branches & Conditionals (branch: 6)
- `src/tools/clippy/clippy_lints/src/attrs/deprecated_cfg_attr.rs` (RUST) | Magnitude: 0.06 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 12), Short-Circuit Boolean Operators (short_circuit: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `compiler/rustc_middle/src/query/plumbing.rs` -> Churn: **100.0%** | Cog Load: 3.4442% | Debt: 64.5159%
- `compiler/rustc_query_impl/src/plumbing.rs` -> Churn: **99.05%** | Cog Load: 7.0787% | Debt: 56.9001%
- `compiler/rustc_middle/src/ty/context.rs` -> Churn: **75.1%** | Cog Load: 5.0474% | Debt: 62.348%
- `compiler/rustc_query_impl/src/dep_kind_vtables.rs` -> Churn: **68.96%** | Cog Load: 4.9001% | Debt: 79.35%
- `compiler/rustc_infer/src/infer/relate/generalize.rs` -> Churn: **67.89%** | Cog Load: 7.6957% | Debt: 60.8539%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `library/stdarch/crates/core_arch/src/mips/msa.rs` -> **cyrgani** (100.0% isolated ownership) | Magnitude: 4302.4
- `src/librustdoc/html/static/js/stringdex.js` -> **Michael Howell** (100.0% isolated ownership) | Magnitude: 3971.96
- `src/etc/completions/x.sh` -> **Urhengulas** (100.0% isolated ownership) | Magnitude: 3507.3
- `src/librustdoc/html/render/mod.rs` -> **Guillaume Gomez** (100.0% isolated ownership) | Magnitude: 2027.98
- `library/stdarch/crates/core_arch/src/s390x/vector.rs` -> **Ralf Jung** (100.0% isolated ownership) | Magnitude: 1991.74

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `library/core/src/marker.rs` -> **Severity: 1513.105** (Blast Radius: 36.987 * Doc Risk: 40.9091%)
- `library/core/src/marker/variance.rs` -> **Severity: 1096.959** (Blast Radius: 16.953 * Doc Risk: 64.7059%)
- `library/core/src/hash/mod.rs` -> **Severity: 1006.23** (Blast Radius: 16.491 * Doc Risk: 61.0169%)
- `tests/rustdoc-html/notable-trait/doc-notable_trait_box_is_not_an_iterator.rs` -> **Severity: 631.8** (Blast Radius: 6.318 * Doc Risk: 100.0%)
- `library/core/src/fmt/mod.rs` -> **Severity: 550.155** (Blast Radius: 21.707 * Doc Risk: 25.3446%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 8836 literal sites + 481 sites through wrappers = 9317
- **`panics_and_aborts`:** 7595 literal sites + 599 sites through wrappers = 8194

- `eprint` (function, debug_prints, primitive): 42 call sites in 1 files -- `src/bootstrap/bootstrap.py`
- `foo` (function, panics_and_aborts, primitive): 31 call sites in 1 files -- `src/tools/clippy/tests/ui/redundant_else.rs`
- `foo` (function, debug_prints, primitive): 24 call sites in 1 files -- `src/tools/clippy/tests/ui/unit_arg.rs`
- `foo` (function, panics_and_aborts, primitive): 17 call sites in 1 files -- `src/tools/clippy/tests/ui/collapsible_match.rs`
- `make_foo` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `tests/ui/borrowck/borrowck-borrow-from-owned-ptr.rs`
- `make_foo` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `tests/ui/borrowck/borrowck-borrow-from-stack-variable.rs`
- `to_opt` (function, panics_and_aborts, primitive): 13 call sites in 1 files -- `src/tools/clippy/tests/ui/manual_filter_map.rs`
- `to_opt` (function, panics_and_aborts, primitive): 13 call sites in 1 files -- `src/tools/clippy/tests/ui/manual_find_map.rs`
- `foo_rslice` (function, debug_prints, primitive): 12 call sites in 1 files -- `src/tools/clippy/tests/ui/useless_asref.rs`
- `to_ref` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `src/tools/clippy/tests/ui/manual_filter_map.rs`
- `to_ref` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `src/tools/clippy/tests/ui/manual_find_map.rs`
- `tracked_env_var_os` (function, debug_prints, primitive): 12 call sites in 1 files -- `compiler/rustc_llvm/build.rs`
*(+519 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 554999 call pairs -- scoped 43.7%, unique 0.0%, ambiguous 35.6%, external 20.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 546580 | 44.0% | 0.0% | 36.0% | 19.9% |
| python | 1884 | 24.8% | 0.0% | 1.0% | 74.2% |
| javascript | 1809 | 27.3% | 0.0% | 17.1% | 55.7% |
| c | 1397 | 0.7% | 0.5% | 1.5% | 97.3% |
| typescript | 1150 | 30.9% | 0.0% | 5.7% | 63.4% |
| cpp | 1093 | 11.8% | 0.7% | 2.0% | 85.5% |
| shell | 1060 | 22.4% | 3.9% | 0.8% | 72.9% |
| livecode | 14 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 8 | 0.0% | 0.0% | 0.0% | 100.0% |
| assembly | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 32341 source files by call graph, 8 headers by include count, 4901 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/tools/clippy/clippy_utils/src/diagnostics.rs` | 615 (+78 possible) | 737 | 910 |
| `library/core/src/option.rs` | 570 (+572 possible) | 884 | 1144 |
| `compiler/rustc_errors/src/diagnostic.rs` | 414 (+111 possible) | 936 | 1522 |
| `compiler/rustc_span/src/lib.rs` | 382 (+249 possible) | 967 | 1223 |
| `compiler/rustc_middle/src/ty/context.rs` | 378 (+274 possible) | 735 | 779 |

| Header | Files that include it |
|---|---|
| `compiler/rustc_llvm/llvm-wrapper/LLVMWrapper.h` | 5 |
| `src/tools/miri/genmc-sys/cpp/include/MiriInterface.hpp` | 2 |
| `compiler/rustc_llvm/llvm-wrapper/SuppressLLVMWarnings.h` | 1 |
| `library/stdarch/crates/stdarch-gen-loongarch/lsxintrin.h` | 1 |
| `src/tools/miri/genmc-sys/cpp/include/ResultHandling.hpp` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| itertools | 251 | 275 | 0 |
| rustc_hash | 129 | 175 | 0 |
| either | 124 | 139 | 0 |
| expect_test | 122 | 166 | 0 |
| thin_vec | 104 | 135 | 0 |
| anyhow | 61 | 101 | 0 |
| triomphe | 60 | 66 | 0 |
| m | 42 | 55 | 0 |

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
