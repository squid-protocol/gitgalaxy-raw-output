# ARCHITECTURAL_BRIEF: swc
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/swc-project/swc.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 58034 analyzed artifact(s), 4550552 LOC.
- **Load-bearing artifact:** `packages/helpers/esm/_class_call_check.js` -- 2220 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `crates/swc_ecma_parser/benches/files/cal.com.tsx` -- pulls in 518 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `crates/swc_ecma_minifier/benches/full/echarts.js` at magnitude 78355.56 (structural weight, not risk).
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
| Total Artifacts | 82586 |
| Analyzed Artifacts (Scanned) | 58034 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 24552 |
| Total LOC | 4550552 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 70.3% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6977 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2806 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.9854 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 411 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 28568 | 1470246 | 49.2% |
| JSON | 19428 | 1969920 | 33.5% |
| TYPESCRIPT | 6727 | 256109 | 11.6% |
| RUST | 1343 | 699096 | 2.3% |
| CSS | 1337 | 151530 | 2.3% |
| PLAINTEXT | 217 | 2 | 0.4% |
| MARKDOWN | 137 | 0 | 0.2% |
| XML | 111 | 52 | 0.2% |
| SHELL | 90 | 828 | 0.2% |
| BMS | 48 | 674 | 0.1% |
| YAML | 25 | 2007 | 0.0% |
| PYTHON | 3 | 88 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 57565 |
| utf-8 | bom | 468 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 70%, Declarative / Non-Code 8%, State Mutators Files 7%, Interface Declarations Files 5%, Callbacks & Closures Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 57665 | 99.4% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 353 | 0.6% |
| Static: Minified & Vendor Opaque Mass | 15 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 24552*

**Composition by Extension & Reason:**
- `.js`: 5008x Excluded: Neighborhood Micro-Mass Limit Exceeded, 409x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 42x Excluded (ignored directory: classes)
- `.rust-debug`: 3966x Excluded (Unsupported Extension: '.rust-debug')
- `.ts`: 2670x Excluded (ignored directory: .cache), 533x Excluded: Neighborhood Micro-Mass Limit Exceeded, 29x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.swc-stderr`: 2859x Excluded (Unsupported Extension: '.swc-stderr'), 351x Excluded (ignored directory: vendor), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.html`: 2676x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1053x Excluded (ignored directory: vendor), 145x Excluded: Neighborhood Micro-Mass Limit Exceeded, 83x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.stderr`: 1920x Excluded (Unsupported Extension: '.stderr')
- `.css`: 353x Excluded (ignored directory: vendor), 185x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 41x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.debug`: 230x Excluded (Unsupported Extension: '.debug'), 5x Unsupported Format (.debug)
- `.toml`: 149x Unsupported Format (.toml), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (Unsupported Extension: '.toml')
- `.stdout`: 102x Excluded (Unsupported Extension: '.stdout'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 81x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Unsupported Format (.undeterminable), 3x Excluded (ignored directory: node_modules)
- `.mjs`: 75x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 39 exceeds 500 chars)
- `.snap`: 61x Excluded (Unsupported Extension: '.snap')
- `.map`: 15x Excluded (Saturation: Line 1 exceeds 500 chars), 10x Excluded (Saturation: Line 2 exceeds 500 chars), 1x Excluded (Saturation: Line 11 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 2.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.0 | 12.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 0.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 1.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.7 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 31.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 68.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6497 | 999 | 0 | `crates/swc_css_visit/src/generated.rs` |
| cleanup | 3238 | 774 | 0 | `crates/swc_ecma_minifier/tests/fixture/next/syncfusion/933-e9f9a6bf671b96fc/input.js` |
| guards | 38375 | 4111 | 0 | `crates/swc_css_codegen/tests/fixture/packages/material-components-web_13_0_0/input.css` |
| danger | 35909 | 5198 | 0 | `crates/swc_ecma_minifier/tests/fixture/next/syncfusion/933-e9f9a6bf671b96fc/input.js` |
| concurrency | 18974 | 2431 | 0 | `crates/swc_ecma_minifier/tests/fixture/next/wrap-contracts/output.js` |
| connectivity | 47168 | 9065 | 1 | `crates/swc_ecma_minifier/tests/fixture/next/wrap-contracts/input.js` |
| io | 1708 | 436 | 0 | `crates/swc/tests/deno-unit/fetch_test.ts` |
| crypto | 3 | 3 | 0 | `crates/swc_ecma_parser/tests/typescript/next/stack-overflow/1/input.ts` |
| ipc | 181 | 34 | 0 | `crates/swc_ecma_minifier/tests/fixture/next/33265/static/chunks/d6e1aeb5-38a8d7ae57119c23/input.js` |
| time | 1369 | 232 | 0 | `crates/swc_ecma_minifier/benches/full/victory.js` |
| serialization | 950 | 289 | 0 | `crates/swc_ecma_minifier/tests/fixture/next/wrap-contracts/input.js` |
| regex | 8672 | 673 | 0 | `crates/swc_ecma_minifier/tests/fixture/next/syncfusion/933-e9f9a6bf671b96fc/input.js` |
| events | 3825 | 281 | 0 | `crates/swc_ecma_minifier/tests/fixture/next/33265/static/chunks/d6e1aeb5-38a8d7ae57119c23/input.js` |
| tests | 12023 | 1771 | 0 | `crates/swc_ecma_minifier/tests/exec.rs` |
| docs | 52499 | 2119 | 0 | `crates/swc_css_visit/src/generated.rs` |
| debt | 33309 | 9012 | 1 | `crates/swc_css_visit/src/generated.rs` |
| mutation | 577878 | 21839 | 5 | `crates/swc_ecma_minifier/benches/full/echarts.js` |
| dead_code | 25326 | 8419 | 1 | `crates/swc_ecma_minifier/tests/exec.rs` |
| credential | 109 | 36 | 0 | `crates/swc_ecma_minifier/benches/full/victory.js` |
| threat | 1196 | 76 | 0 | `crates/swc_ecma_minifier/tests/mangle/reuse/3/input.js` |
| ml_ai | 1118 | 192 | 0 | `crates/swc_ecma_parser/benches/files/three-0.138.3.js` |
| ui | 33129 | 753 | 0 | `crates/swc_ecma_visit/src/generated.rs` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `crates/swc/tests/deno-unit/fetch_test.ts` (Hits: 44)
- `crates/swc_ecma_minifier/tests/fixture/next/wrap-contracts/output.js` (Hits: 39)
- `crates/swc/tests/deno-unit/write_file_test.ts` (Hits: 38)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_class_call_check.js** (`packages/helpers/esm/_class_call_check.js`) — 2220 inbound connections
2. **_inherits.js** (`packages/helpers/esm/_inherits.js`) — 661 inbound connections
3. **_call_super.js** (`packages/helpers/esm/_call_super.js`) — 657 inbound connections
4. **syntax_pos.rs** (`crates/swc_common/src/syntax_pos.rs`) — 625 inbound connections
5. **mod.rs** (`crates/swc_ecma_minifier/src/option/mod.rs`) — 482 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **cal.com.tsx** (`crates/swc_ecma_parser/benches/files/cal.com.tsx`) — 518 outbound dependencies
2. **cal.com.tsx** (`crates/swc_es_parser/benches/files/cal.com.tsx`) — 518 outbound dependencies
3. **lib.rs** (`crates/swc_ecma_ast/src/lib.rs`) — 458 outbound dependencies
4. **output.mjs** (`crates/swc_ecma_preset_env/tests/fixtures/corejs3/entry-all/output.mjs`) — 291 outbound dependencies
5. **output.mjs** (`crates/swc_ecma_preset_env/tests/fixtures/corejs3/entry-entries-es-proposals-stage/output.mjs`) — 286 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `runInContext` **(Many-Argument Workhorses)** (@ `crates/swc_ecma_minifier/benches/full/lodash.js`) -> Impact: **3069.0** | LOC: 15730
  * *Intent:* * * _.isFunction(_.foo); * // => true * _.isFunction(_.bar); * // => false * * lodash.isFunction(lodash.foo); * // => false * lodash.isFunction(lodash...
- `flushPendingUnsafeLifecycleWarnings` **(Compute Cores)** (@ `crates/swc_ecma_minifier/tests/projects/output/react-dom-17.0.2.js`) -> Impact: **2834.8** | LOC: 6617
- `$$$reconciler` **(Many-Argument Workhorses)** (@ `crates/swc_ecma_minifier/tests/fixture/next/react-pdf-renderer/input.js`) -> Impact: **2670.9** | LOC: 5392
  * *Intent:* * react-reconciler.production.min.js * * Copyright (c) Facebook, Inc. and its affiliates. * * This source code is licensed under the MIT license found...
- `r1` **(Many-Argument Workhorses)** (@ `crates/swc_ecma_minifier/tests/fixture/next/react-pdf-renderer/output.js`) -> Impact: **2646.1** | LOC: 1727
- `e` **(Compute Cores)** (@ `crates/swc_ecma_minifier/tests/fixture/next/react-pdf-renderer/output.js`) -> Impact: **2448.9** | LOC: 2874
  * *Intent:* /***/ }, /***/ 7287: /***/ function(t, e, r) { * react-reconciler.production.min.js * * Copyright (c) Facebook, Inc. and its affiliates. * * This sour...
- `process_token` **(Many-Argument Workhorses)** (@ `crates/swc_html_parser/src/parser/mod.rs`) -> Impact: **1626.2** | LOC: 5605
- `parse` **(Many-Argument Workhorses)** (@ `crates/swc_ecma_minifier/tests/benches-full/terser.js`) -> Impact: **1373.1** | LOC: 1619
- `parse` **(Many-Argument Workhorses)** (@ `crates/swc_ecma_minifier/benches/full/terser.js`) -> Impact: **1167.2** | LOC: 2421
  * *Intent:* /* -----[ Parser ]----- */
- `WebGLTextures` **(Many-Argument Workhorses)** (@ `crates/swc_ecma_parser/benches/files/three-0.138.3.js`) -> Impact: **1105.1** | LOC: 1228
- `WebGLTextures` **(Many-Argument Workhorses)** (@ `crates/swc_es_parser/benches/files/three-0.138.3.js`) -> Impact: **1105.1** | LOC: 1228

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `crates/swc_ecma_minifier/benches/full` | 9 | 216417.04 | 72.85% | 32.74% |
| `crates/swc_ecma_minifier/tests/benches-full` | 9 | 131805.48 | 34.79% | 0.0% |
| `crates/swc_ecma_parser/tests/tsc` | 7344 | 131098.4 | 1.05% | 0.0% |
| `crates/swc/tests/tsc-references` | 8643 | 120544.58 | 2.61% | 0.0% |
| `crates/swc_es_parser/tests/snapshots/ecma_reuse/tsc` | 4290 | 70426.22 | 0.0% | 0.0% |
| `crates/swc_ecma_parser/benches/files` | 8 | 68542.5 | 64.73% | 51.62% |
| `crates/swc_es_parser/benches/files` | 8 | 68542.5 | 64.73% | 51.62% |
| `crates/swc_ecma_minifier/tests/projects/files` | 8 | 45515.62 | 70.35% | 0.0% |
| `crates/swc_css_visit/src` | 2 | 38772.82 | 2.11% | 49.04% |
| `crates/swc_ecma_minifier/tests/projects/output` | 7 | 32248.3 | 77.15% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/minifier/src/binding.d.ts` -> **100.0%** Exposure
- `crates/swc_allocator/src/allocators/scoped.rs` -> **100.0%** Exposure
- `crates/swc_common/src/pos.rs` -> **100.0%** Exposure
- `crates/swc_ecma_ast/src/source_map.rs` -> **100.0%** Exposure
- `crates/swc_ecma_codegen/src/text_writer.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `crates/swc/tests/fixture/next.js/shared/lib/router/1/output/index.ts` -> **100.0%** Exposure
- `crates/swc_ecma_transforms_module/tests/fixture/common/issue-5042/2/output.umd.ts` -> **100.0%** Exposure
- `crates/swc_bundler/src/bundler/helpers/_require.js` -> **100.0%** Exposure
- `crates/swc_ecma_minifier/benches/full/d3.js` -> **100.0%** Exposure
- `crates/swc_ecma_minifier/benches/full/lodash.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `crates/swc_css_visit/src/generated.rs` -> **0** Orphaned Functions | **2935** Duplicates
- `crates/swc_ecma_minifier/tests/fixture/next/wrap-contracts/output.js` -> **182** Orphaned Functions | **672** Duplicates
- `crates/swc_ecma_minifier/benches/full/victory.js` -> **23** Orphaned Functions | **678** Duplicates
- `crates/swc_ecma_minifier/tests/fixture/next/wrap-contracts/input.js` -> **0** Orphaned Functions | **647** Duplicates
- `crates/swc_ecma_minifier/tests/exec.rs` -> **482** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `crates/swc/tests/fixture/ecosystem-ci/1/input/1.ts` -> **67.9689%** Exposure
- `crates/swc/tests/fixture/ecosystem-ci/1/output/1.ts` -> **67.9689%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `31426` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `crates/swc_ecma_minifier/benches/full/echarts.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 16.253)
- **Top Global Matches:** file_cluster_4: 16.253, file_cluster_15: 18.935, file_cluster_12: 19.222
- **Magnitude:** 78355.56 | **LOC:** 91563 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 79.9426% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ECharts` **(Compute Cores)** (Impact: 539.3)
  * `List` **(I/O & Config Routines)** (Impact: 381.7)
  * `internalField` **(I/O & Config Routines)** (Impact: 242.6)
    * *Intent:* // need to strictly hide private methods to JS users.
  * `LineView` **(Compute Cores)** (Impact: 218.3)
  * `TooltipView` **(Compute Cores)** (Impact: 215.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 7723 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 14
* *Async & Concurrency (weighted view):* 118
* *State Mutation (weighted view):* 28526
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9598`, Structural Keywords (return/def/void/export) `structural_boundaries: 18353`, Calls & Signatures With Arguments `args: 6054`, Function Declarations `func_start: 4885`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 200`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 13080`, Commented-Out Code `dead_code: 306`, TODO / Stub Markers `planned_debt: 176`, FIXME / HACK Markers `fragile_debt: 203`, Duplicated Logic `duplicate_logic: 149`, Unreferenced Definitions `unreferenced_by_name: 82`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 55`, Async & Concurrency `concurrency: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 1153`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/benches-full/echarts.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 15.413)
- **Top Global Matches:** file_cluster_4: 15.413, file_cluster_12: 18.172, file_cluster_15: 18.238
- **Magnitude:** 50478.26 | **LOC:** 48464 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (36.3%), Concurrency Surface (formerly Concurrency) (13.3%), Dead Code Surface (formerly Dead Code) (6.9%)
- **Documentation Coverage:** 59.4998% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ECharts` **(Compute Cores)** (Impact: 492.6)
  * `containPath` **(Many-Argument Workhorses)** (Impact: 371.6)
  * `brush` **(Compute Cores)** (Impact: 333.5)
  * `LineView` **(Compute Cores)** (Impact: 270.9)
  * `internalField` **(Callbacks & Closures)** (Impact: 226.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 2792 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 12
* *Async & Concurrency (weighted view):* 66
* *State Mutation (weighted view):* 10393
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6048`, Structural Keywords (return/def/void/export) `structural_boundaries: 9461`, Calls & Signatures With Arguments `args: 5754`, Function Declarations `func_start: 4088`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 248`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 4809`, Commented-Out Code `dead_code: 211`, TODO / Stub Markers `planned_debt: 112`, FIXME / HACK Markers `fragile_debt: 129`, Duplicated Logic `duplicate_logic: 153`, Unreferenced Definitions `unreferenced_by_name: 119`
* *Architecture:* File & Network I/O `io: 11`, Async & Concurrency `concurrency: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 83`, Documentation Blocks `doc: 1026`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_css_visit/src/generated.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 41.654)
- **Top Global Matches:** file_cluster_0: 41.654, file_cluster_4: 41.892, file_cluster_16: 42.123
- **Magnitude:** 38759.22 | **LOC:** 121691 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **84** in-repo importer(s); it depends on **4**; blast radius 0.318; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.6%), Connectivity (formerly Api Exposure) (48.1%)
- **Documentation Coverage:** 71.3029% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `experimental_raw_children` **(Many-Argument Workhorses)** (Impact: 182.2)
  * `visit_children_with_ast_path` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `fold_children_with_ast_path` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `visit_mut_children_with_ast_path` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `visit_children_with_ast_path` **(Many-Argument Workhorses)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7058`, Structural Keywords (return/def/void/export) `structural_boundaries: 32553`, Calls & Signatures With Arguments `args: 11484`, Function Declarations `func_start: 11191`, Class / Struct Declarations `class_start: 191`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 33`, Duplicated Logic `duplicate_logic: 2935`
* *Architecture:* Public / Exported Surface `api: 375`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 112`, Documentation Blocks `doc: 4056`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.318
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.005922
  * `Imports (Out-Degree: 4):` ::swc_visit::All, self::fields::AstParentKind, self::fields::AstParentNodeRef, swc_css_ast::*
  * `Imported By (In-Degree: 84):` (Excluded from Brief to save tokens)

### `crates/swc_ecma_minifier/benches/full/three.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 13.417)
- **Top Global Matches:** file_cluster_4: 13.417, file_cluster_12: 15.168, file_cluster_15: 15.306
- **Magnitude:** 38750.42 | **LOC:** 38298 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.4%)
- **Documentation Coverage:** 96.6983% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WebGLTextures` **(Many-Argument Workhorses)** (Impact: 707.8)
  * `WebGLRenderer` **(Compute Cores)** (Impact: 493.8)
  * `ObjectLoader` **(Compute Cores)** (Impact: 318.5)
  * `WebGLState` **(Many-Argument Workhorses)** (Impact: 250.8)
  * `WebGLMaterials` **(Compute Cores)** (Impact: 211.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 4540 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 17849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4200`, Structural Keywords (return/def/void/export) `structural_boundaries: 6585`, Calls & Signatures With Arguments `args: 2418`, Function Declarations `func_start: 3806`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 254`, State Mutation `state_mutation: 8769`, Commented-Out Code `dead_code: 37`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 134`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 520`, Async & Concurrency `concurrency: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 57`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_parser/benches/files/three-0.138.3.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 14.518)
- **Top Global Matches:** file_cluster_4: 14.518, file_cluster_15: 15.395, file_cluster_16: 16.248
- **Magnitude:** 33802.84 | **LOC:** 36950 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.029; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 97.8605% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WebGLTextures` **(Many-Argument Workhorses)** (Impact: 1105.1)
  * `WebGLRenderer` **(Compute Cores)** (Impact: 561.7)
  * `WebGLPrograms` **(Many-Argument Workhorses)** (Impact: 435.2)
  * `WebGLState` **(Many-Argument Workhorses)** (Impact: 297.6)
  * `setProgram` **(Many-Argument Workhorses)** (Impact: 267.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 3662 instances
* *Async & Concurrency (weighted view):* 110
* *State Mutation (weighted view):* 14958
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4052`, Structural Keywords (return/def/void/export) `structural_boundaries: 3798`, Calls & Signatures With Arguments `args: 2304`, Function Declarations `func_start: 2266`, Class / Struct Declarations `class_start: 207`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7634`, Commented-Out Code `dead_code: 30`, TODO / Stub Markers `planned_debt: 21`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 159`, Unreferenced Definitions `unreferenced_by_name: 241`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 441`, Async & Concurrency `concurrency: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 58`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 68`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 3.4e-05
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/swc_es_parser/benches/files/three-0.138.3.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 14.518)
- **Top Global Matches:** file_cluster_4: 14.518, file_cluster_15: 15.395, file_cluster_16: 16.248
- **Magnitude:** 33802.84 | **LOC:** 36950 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 97.8605% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WebGLTextures` **(Many-Argument Workhorses)** (Impact: 1105.1)
  * `WebGLRenderer` **(Compute Cores)** (Impact: 561.7)
  * `WebGLPrograms` **(Many-Argument Workhorses)** (Impact: 435.2)
  * `WebGLState` **(Many-Argument Workhorses)** (Impact: 297.6)
  * `setProgram` **(Many-Argument Workhorses)** (Impact: 267.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 3662 instances
* *Async & Concurrency (weighted view):* 110
* *State Mutation (weighted view):* 14958
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4052`, Structural Keywords (return/def/void/export) `structural_boundaries: 3798`, Calls & Signatures With Arguments `args: 2304`, Function Declarations `func_start: 2266`, Class / Struct Declarations `class_start: 207`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7634`, Commented-Out Code `dead_code: 30`, TODO / Stub Markers `planned_debt: 21`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 159`, Unreferenced Definitions `unreferenced_by_name: 241`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 441`, Async & Concurrency `concurrency: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 58`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/benches/full/victory.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.735)
- **Top Global Matches:** file_cluster_4: 11.735, file_cluster_12: 12.389, file_cluster_15: 12.502
- **Magnitude:** 29538.06 | **LOC:** 49427 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.015; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%)
- **Documentation Coverage:** 92.0183% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Many-Argument Workhorses)** (Impact: 204.4)
  * `VictoryTooltip` **(Compute Cores)** (Impact: 170.3)
  * `getTransitionPropsFactory` **(Many-Argument Workhorses)** (Impact: 110.5)
    * *Intent:* * so that each child will be synchoronized for each stage of a transition * animation. It will also ...
  * `clipEdge` **(Many-Argument Workhorses)** (Impact: 103.6)
    * *Intent:* // Liang–Barsky line clipping.
  * `getScopedEvents` **(Many-Argument Workhorses)** (Impact: 96.5)
    * *Intent:* /* Returns a modified events object where each event handler is replaced by a new * function that ca...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 2599 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 9353
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4870`, Structural Keywords (return/def/void/export) `structural_boundaries: 11068`, Calls & Signatures With Arguments `args: 4761`, Function Declarations `func_start: 2762`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 238`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 4155`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 678`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 221`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 189`, Documentation Blocks `doc: 2062`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/benches/full/d3.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.819)
- **Top Global Matches:** file_cluster_4: 12.819, file_cluster_15: 13.427, file_cluster_10: 14.308
- **Magnitude:** 23000.6 | **LOC:** 19567 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `brush$1` **(Compute Cores)** (Impact: 235.6)
  * `started` **(Compute Cores)** (Impact: 176.3)
  * `clipRectangle` **(Many-Argument Workhorses)** (Impact: 130.8)
    * *Intent:* // TODO Use d3-polygon’s polygonContains here for the ring check? // TODO Eliminate duplicate buffer...
  * `zoom` **(Callbacks & Closures)** (Impact: 119.8)
  * `clipLine` **(Many-Argument Workhorses)** (Impact: 106.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 2700 instances
* *Async & Concurrency (weighted view):* 95
* *State Mutation (weighted view):* 9615
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3151`, Structural Keywords (return/def/void/export) `structural_boundaries: 3668`, Calls & Signatures With Arguments `args: 2245`, Function Declarations `func_start: 2030`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 4215`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 18`, Duplicated Logic `duplicate_logic: 113`, Unreferenced Definitions `unreferenced_by_name: 50`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 549`, Async & Concurrency `concurrency: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/benches-full/three.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 15.292)
- **Top Global Matches:** file_cluster_12: 15.292, file_cluster_4: 16.068, file_cluster_7: 16.412
- **Magnitude:** 21072.54 | **LOC:** 16409 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (78.1%), Guard Balance (formerly Safety Score) (72.0%), Complexity Load (formerly Cognitive Load) (47.8%), Concurrency Surface (formerly Concurrency) (13.3%)
- **Documentation Coverage:** 96.1975% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WebGLTextures` **(Many-Argument Workhorses)** (Impact: 643.6)
  * `WebGLRenderer` **(Compute Cores)** (Impact: 404.4)
  * `WebGLProgram` **(Many-Argument Workhorses)** (Impact: 396.0)
  * `earcutLinked` **(Many-Argument Workhorses)** (Impact: 279.4)
  * `ObjectLoader` **(Compute Cores)** (Impact: 227.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1362 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 4775
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2481`, Structural Keywords (return/def/void/export) `structural_boundaries: 3964`, Calls & Signatures With Arguments `args: 2378`, Function Declarations `func_start: 2190`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 850`, State Mutation `state_mutation: 2051`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 12`, Duplicated Logic `duplicate_logic: 134`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 309`, Async & Concurrency `concurrency: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 45`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/benches/full/terser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.856)
- **Top Global Matches:** file_cluster_4: 11.856, file_cluster_15: 13.836, file_cluster_16: 14.695
- **Magnitude:** 19951.72 | **LOC:** 31780 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.015; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.4%)
- **Documentation Coverage:** 96.9486% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 1167.2)
    * *Intent:* /* -----[ Parser ]----- */
  * `tighten_body` **(Many-Argument Workhorses)** (Impact: 1013.7)
    * *Intent:* /** Tighten a bunch of statements together, and perform statement-level optimization. */
  * `collapse` **(Many-Argument Workhorses)** (Impact: 597.4)
    * *Intent:* // Search from right to left for assignment-like expressions: // - `var a = x;` // - `a = x;` // - `...
  * `tokenizer` **(Many-Argument Workhorses)** (Impact: 502.2)
  * `OutputStream` **(Compute Cores)** (Impact: 299.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 2164 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 267
* *State Mutation (weighted view):* 7218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3893`, Structural Keywords (return/def/void/export) `structural_boundaries: 3928`, Calls & Signatures With Arguments `args: 1808`, Function Declarations `func_start: 1037`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 2890`, Commented-Out Code `dead_code: 16`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 71`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 75`, Async & Concurrency `concurrency: 87`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 32`, Test Assertions `test: 36`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` source-map, acorn
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/benches-full/victory.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.095)
- **Top Global Matches:** file_cluster_4: 10.095, file_cluster_12: 10.542, file_cluster_15: 11.922
- **Magnitude:** 18622.58 | **LOC:** 34756 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.015; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.9%), Complexity Load (formerly Cognitive Load) (14.9%), Concurrency Surface (formerly Concurrency) (12.6%)
- **Documentation Coverage:** 77.7425% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clipEdges` **(Many-Argument Workhorses)** (Impact: 180.7)
  * `exports` **(Compute Cores)** (Impact: 170.2)
  * `getTransitionPropsFactory` **(Many-Argument Workhorses)** (Impact: 166.9)
  * `default` **(Callbacks & Closures)** (Impact: 118.9)
  * `voronoiContainerMixin` **(Compute Cores)** (Impact: 112.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 994 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 3498
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3873`, Structural Keywords (return/def/void/export) `structural_boundaries: 6613`, Calls & Signatures With Arguments `args: 4452`, Function Declarations `func_start: 1845`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 527`, State Mutation `state_mutation: 1510`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 292`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 189`, Documentation Blocks `doc: 1953`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_hooks/src/generated.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.657)
- **Top Global Matches:** file_cluster_13: 7.657, file_cluster_0: 8.248, file_cluster_15: 8.61
- **Magnitude:** 17827.96 | **LOC:** 35076 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **48** in-repo importer(s); it depends on **2**; blast radius 0.188; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (3.2%)
- **Documentation Coverage:** 63.0339% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enter_opt_ts_import_call_options` **(Generic / Templated Code)** (Impact: 4.5)
  * `enter_opt_ts_type_param_instantiation` **(Generic / Templated Code)** (Impact: 4.5)
  * `exit_opt_ts_type_param_instantiation` **(Generic / Templated Code)** (Impact: 4.5)
  * `enter_ts_union_or_intersection_type` **(Parameter Forwarders)** (Impact: 4.5)
  * `exit_ts_union_or_intersection_type` **(Parameter Forwarders)** (Impact: 4.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2368`, Structural Keywords (return/def/void/export) `structural_boundaries: 15067`, Calls & Signatures With Arguments `args: 5310`, Function Declarations `func_start: 5310`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 604`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1180`, Documentation Blocks `doc: 1801`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.188
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001533
  * `Imports (Out-Degree: 3):` swc_ecma_ast::*, swc_ecma_visit::*
  * `Imported By (In-Degree: 48):` (Excluded from Brief to save tokens)

### `crates/swc_ecma_minifier/tests/projects/files/react-dom-17.0.2.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.98)
- **Top Global Matches:** file_cluster_4: 9.98, file_cluster_15: 13.266, file_cluster_16: 14.195
- **Magnitude:** 17277.22 | **LOC:** 30853 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.015; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (74.6%), Guard Balance (formerly Safety Score) (62.1%), Concurrency Surface (formerly Concurrency) (12.5%), Connectivity (formerly Api Exposure) (4.8%)
- **Documentation Coverage:** 92.6829% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ChildReconciler` **(Compute Cores)** (Impact: 324.6)
    * *Intent:* // to be able to optimize each path individually by branching early. This needs // a compiler or we ...
  * `completeWork` **(Many-Argument Workhorses)** (Impact: 234.0)
  * `diffHydratedProperties` **(Many-Argument Workhorses)** (Impact: 216.7)
  * `diffProperties` **(Many-Argument Workhorses)** (Impact: 209.7)
  * `beginWork` **(Many-Argument Workhorses)** (Impact: 160.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1611 instances
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 5755
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3355`, Structural Keywords (return/def/void/export) `structural_boundaries: 4161`, Calls & Signatures With Arguments `args: 1057`, Function Declarations `func_start: 1007`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 2533`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 170`, FIXME / HACK Markers `fragile_debt: 14`, Duplicated Logic `duplicate_logic: 42`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 127`, Documentation Blocks `doc: 109`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 57`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/benches-full/d3.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.13)
- **Top Global Matches:** file_cluster_4: 12.13, file_cluster_12: 12.931, file_cluster_15: 13.136
- **Magnitude:** 14634.8 | **LOC:** 11247 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.4%), Complexity Load (formerly Cognitive Load) (48.2%), Concurrency Surface (formerly Concurrency) (16.3%), Dead Code Surface (formerly Dead Code) (4.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clipRectangle` **(Compute Cores)** (Impact: 206.6)
    * *Intent:* // TODO Use d3-polygon’s polygonContains here for the ring check? // TODO Eliminate duplicate buffer...
  * `brush$1` **(Compute Cores)** (Impact: 204.7)
  * `started` **(Compute Cores)** (Impact: 155.6)
  * `zoom` **(Callbacks & Closures)** (Impact: 104.8)
  * `formatLocale` **(Compute Cores)** (Impact: 98.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 884 instances
* *Async & Concurrency (weighted view):* 50
* *State Mutation (weighted view):* 3001
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2423`, Structural Keywords (return/def/void/export) `structural_boundaries: 3291`, Calls & Signatures With Arguments `args: 2226`, Function Declarations `func_start: 1908`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 85`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 1233`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 15`, Duplicated Logic `duplicate_logic: 114`, Unreferenced Definitions `unreferenced_by_name: 198`
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/projects/output/react-dom-17.0.2.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 13.975)
- **Top Global Matches:** file_cluster_4: 13.975, file_cluster_6: 16.0, file_cluster_12: 18.101
- **Magnitude:** 14151.78 | **LOC:** 11759 | **CtrlFlow:** 40.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.015; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (89.7%), Guard Balance (formerly Safety Score) (61.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.9%), Concurrency Surface (formerly Concurrency) (12.9%)
- **Documentation Coverage:** 94.4162% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flushPendingUnsafeLifecycleWarnings` **(Compute Cores)** (Impact: 2834.8)
  * `completeWork` **(Many-Argument Workhorses)** (Impact: 594.9)
  * `dispatchEventForPluginEventSystem` **(Many-Argument Workhorses)** (Impact: 524.1)
  * `beginWork` **(Many-Argument Workhorses)** (Impact: 333.6)
  * `ChildReconciler` **(Compute Cores)** (Impact: 257.8)
    * *Intent:* // to be able to optimize each path individually by branching early. This needs // a compiler or we ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 518 instances
* *Async & Concurrency (weighted view):* 11
* *State Mutation (weighted view):* 1926
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2307`, Structural Keywords (return/def/void/export) `structural_boundaries: 2471`, Calls & Signatures With Arguments `args: 853`, Function Declarations `func_start: 625`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 147`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 890`, TODO / Stub Markers `planned_debt: 102`, FIXME / HACK Markers `fragile_debt: 11`, Duplicated Logic `duplicate_logic: 43`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Async & Concurrency `concurrency: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 126`, Documentation Blocks `doc: 65`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 56`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/projects/files/angular-1.2.5.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.667)
- **Top Global Matches:** file_cluster_4: 10.667, file_cluster_15: 14.253, file_cluster_6: 14.952
- **Magnitude:** 12551.18 | **LOC:** 21880 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.9%), Complexity Load (formerly Cognitive Load) (62.8%), Concurrency Surface (formerly Concurrency) (29.4%), Dead Code Surface (formerly Dead Code) (4.8%)
- **Documentation Coverage:** 61.9718% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `$CompileProvider` **(Many-Argument Workhorses)** (Impact: 546.9)
  * `applyDirectivesToNode` **(Many-Argument Workhorses)** (Impact: 330.3)
    * *Intent:* * scope argument is auto-generated to the new * child of the transcluded parent scope. * argument ha...
  * `link` **(Many-Argument Workhorses)** (Impact: 230.9)
  * `minErr` **(Compute Cores)** (Impact: 179.9)
    * *Intent:* * * If fewer arguments are specified than necessary for interpolation, the extra * interpolation mar...
  * `$RootScopeProvider` **(Many-Argument Workhorses)** (Impact: 171.5)
    * *Intent:* */ /** * * All other scopes are descendant scopes of the root scope. Scopes provide separation * bet...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 1241 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 19
* *Async & Concurrency (weighted view):* 167
* *State Mutation (weighted view):* 4183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1557`, Structural Keywords (return/def/void/export) `structural_boundaries: 1508`, Calls & Signatures With Arguments `args: 1055`, Function Declarations `func_start: 689`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 21`, State Mutation `state_mutation: 1701`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 10`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 50`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 438`, Test Assertions `test: 203`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_parser/benches/files/angular-1.2.5.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.723)
- **Top Global Matches:** file_cluster_4: 10.723, file_cluster_15: 14.346, file_cluster_6: 14.952
- **Magnitude:** 12396.62 | **LOC:** 20369 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%), Complexity Load (formerly Cognitive Load) (53.2%)
- **Documentation Coverage:** 61.7268% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `$CompileProvider` **(Many-Argument Workhorses)** (Impact: 524.3)
  * `applyDirectivesToNode` **(Many-Argument Workhorses)** (Impact: 321.7)
    * *Intent:* * scope argument is auto-generated to the new * child of the transcluded parent scope. * argument ha...
  * `link` **(Many-Argument Workhorses)** (Impact: 227.1)
  * `minErr` **(Compute Cores)** (Impact: 178.7)
    * *Intent:* * * If fewer arguments are specified than necessary for interpolation, the extra * interpolation mar...
  * `$RootScopeProvider` **(Many-Argument Workhorses)** (Impact: 168.5)
    * *Intent:* */ /** * * All other scopes are descendant scopes of the root scope. Scopes provide separation * bet...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 1268 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 19
* *Async & Concurrency (weighted view):* 177
* *State Mutation (weighted view):* 4205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1557`, Structural Keywords (return/def/void/export) `structural_boundaries: 1508`, Calls & Signatures With Arguments `args: 1055`, Function Declarations `func_start: 684`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 21`, State Mutation `state_mutation: 1669`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 10`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 50`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 438`, Test Assertions `test: 203`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_es_parser/benches/files/angular-1.2.5.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.723)
- **Top Global Matches:** file_cluster_4: 10.723, file_cluster_15: 14.346, file_cluster_6: 14.952
- **Magnitude:** 12396.62 | **LOC:** 20369 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%), Complexity Load (formerly Cognitive Load) (53.2%)
- **Documentation Coverage:** 61.7268% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `$CompileProvider` **(Many-Argument Workhorses)** (Impact: 524.3)
  * `applyDirectivesToNode` **(Many-Argument Workhorses)** (Impact: 321.7)
    * *Intent:* * scope argument is auto-generated to the new * child of the transcluded parent scope. * argument ha...
  * `link` **(Many-Argument Workhorses)** (Impact: 227.1)
  * `minErr` **(Compute Cores)** (Impact: 178.7)
    * *Intent:* * * If fewer arguments are specified than necessary for interpolation, the extra * interpolation mar...
  * `$RootScopeProvider` **(Many-Argument Workhorses)** (Impact: 168.5)
    * *Intent:* */ /** * * All other scopes are descendant scopes of the root scope. Scopes provide separation * bet...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 1268 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 19
* *Async & Concurrency (weighted view):* 177
* *State Mutation (weighted view):* 4205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1557`, Structural Keywords (return/def/void/export) `structural_boundaries: 1508`, Calls & Signatures With Arguments `args: 1055`, Function Declarations `func_start: 684`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 21`, State Mutation `state_mutation: 1669`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 10`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 50`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 438`, Test Assertions `test: 203`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/benches-full/terser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.463)
- **Top Global Matches:** file_cluster_4: 12.463, file_cluster_15: 14.444, file_cluster_12: 14.713
- **Magnitude:** 10947.26 | **LOC:** 20385 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.015; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.1%), Connectivity (formerly Api Exposure) (40.5%), Complexity Load (formerly Cognitive Load) (29.1%), Concurrency Surface (formerly Concurrency) (17.7%)
- **Documentation Coverage:** 94.5293% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 1373.1)
  * `tighten_body` **(Compute Cores)** (Impact: 927.4)
  * `minify_sync_or_async` **(Many-Argument Workhorses)** (Impact: 439.5)
  * `OutputStream` **(Compute Cores)** (Impact: 269.9)
  * `statement1` **(Many-Argument Workhorses)** (Impact: 258.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 658 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 112
* *State Mutation (weighted view):* 2224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2417`, Structural Keywords (return/def/void/export) `structural_boundaries: 3144`, Calls & Signatures With Arguments `args: 1750`, Function Declarations `func_start: 719`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 79`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 908`, Commented-Out Code `dead_code: 14`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 70`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 87`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 27`, Test Assertions `test: 36`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` source-map, acorn
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/benches/full/vue.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.854)
- **Top Global Matches:** file_cluster_4: 9.854, file_cluster_15: 13.864, file_cluster_6: 14.236
- **Magnitude:** 10517.1 | **LOC:** 11966 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.7%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 81.6298% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createPatchFunction` **(Compute Cores)** (Impact: 348.4)
  * `parse` **(Many-Argument Workhorses)** (Impact: 168.5)
    * *Intent:* /** * Convert HTML string to AST. */
  * `parseHTML` **(Many-Argument Workhorses)** (Impact: 144.2)
  * `patchVnode` **(Many-Argument Workhorses)** (Impact: 98.9)
  * `enter` **(Compute Cores)** (Impact: 97.6)
    * *Intent:* /* */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 1027 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 132
* *State Mutation (weighted view):* 3332
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1821`, Structural Keywords (return/def/void/export) `structural_boundaries: 1935`, Calls & Signatures With Arguments `args: 675`, Function Declarations `func_start: 645`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 1278`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 13`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 118`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/benches/full/lodash.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.858)
- **Top Global Matches:** file_cluster_4: 12.858, file_cluster_15: 14.465, file_cluster_16: 15.285
- **Magnitude:** 10498.7 | **LOC:** 17210 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%), Complexity Load (formerly Cognitive Load) (48.9%)
- **Documentation Coverage:** 6.0411% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runInContext` **(Many-Argument Workhorses)** (Impact: 3069.0)
    * *Intent:* * * _.isFunction(_.foo); * // => true * _.isFunction(_.bar); * // => false * * lodash.isFunction(lod...
  * `baseClone` **(Many-Argument Workhorses)** (Impact: 88.4)
    * *Intent:* * traversed objects. * * 1 - Deep clone * 2 - Flatten inherited properties * 4 - Clone symbols */
  * `createWrap` **(Many-Argument Workhorses)** (Impact: 80.7)
    * *Intent:* * 16 - `_.curryRight` * 32 - `_.partial` * 64 - `_.partialRight` * 128 - `_.rearg` * 256 - `_.ary` *...
  * `baseMergeDeep` **(Many-Argument Workhorses)** (Impact: 79.4)
    * *Intent:* * A specialized version of `baseMerge` for arrays and objects which performs * deep merges and track...
  * `equalObjects` **(Many-Argument Workhorses)** (Impact: 69.3)
    * *Intent:* /** * A specialized version of `baseIsEqualDeep` for objects with support for * partial deep compari...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 879 instances
* *Async & Concurrency (weighted view):* 64
* *State Mutation (weighted view):* 3144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1170`, Structural Keywords (return/def/void/export) `structural_boundaries: 1560`, Calls & Signatures With Arguments `args: 693`, Function Declarations `func_start: 512`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1386`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 680`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_parser/benches/files/cal.com.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.793)
- **Top Global Matches:** file_cluster_4: 9.793, file_cluster_15: 12.106, file_cluster_10: 12.116
- **Magnitude:** 8610.28 | **LOC:** 30592 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **518**; blast radius 0.015; role: Isolated/Orphan
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (68.2%), Guard Balance (formerly Safety Score) (49.1%), Mutation Surface (formerly State Flux) (26.4%)
- **Documentation Coverage:** 96.6634% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Success` **(Many-Argument Workhorses)** (Impact: 221.8)
  * `BookingListItem` **(Compute Cores)** (Impact: 156.0)
  * `EventTypePage` **(Defensive Guards)** (Impact: 129.3)
  * `EventSetupTab` **(Compute Cores)** (Impact: 105.6)
  * `EventTypeList` **(Compute Cores)** (Impact: 101.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 59 instances
* *Amplified Cascading Flux:* 268 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 943
* *State Mutation (weighted view):* 923
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1875`, Structural Keywords (return/def/void/export) `structural_boundaries: 6066`, Calls & Signatures With Arguments `args: 1708`, Function Declarations `func_start: 751`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 387`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 38`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 653`, Async & Concurrency `concurrency: 648`, Imports & Includes `import: 2609`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 816`, Documentation Blocks `doc: 68`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` , type, slug, billing, index, slug, AppConnectionItem, ConnectedCalendarItem...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_es_parser/benches/files/cal.com.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.793)
- **Top Global Matches:** file_cluster_4: 9.793, file_cluster_15: 12.106, file_cluster_10: 12.116
- **Magnitude:** 8610.28 | **LOC:** 30592 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **518**; blast radius 0.015; role: Isolated/Orphan
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (68.2%), Guard Balance (formerly Safety Score) (49.1%), Mutation Surface (formerly State Flux) (26.4%)
- **Documentation Coverage:** 96.6634% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Success` **(Many-Argument Workhorses)** (Impact: 221.8)
  * `BookingListItem` **(Compute Cores)** (Impact: 156.0)
  * `EventTypePage` **(Defensive Guards)** (Impact: 129.3)
  * `EventSetupTab` **(Compute Cores)** (Impact: 105.6)
  * `EventTypeList` **(Compute Cores)** (Impact: 101.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 59 instances
* *Amplified Cascading Flux:* 268 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 943
* *State Mutation (weighted view):* 923
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1875`, Structural Keywords (return/def/void/export) `structural_boundaries: 6066`, Calls & Signatures With Arguments `args: 1708`, Function Declarations `func_start: 751`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 387`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 38`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 653`, Async & Concurrency `concurrency: 648`, Imports & Includes `import: 2609`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 816`, Documentation Blocks `doc: 68`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` , type, slug, billing, index, slug, AppConnectionItem, ConnectedCalendarItem...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/projects/output/angular-1.2.5.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.229)
- **Top Global Matches:** file_cluster_4: 10.229, file_cluster_12: 13.678, file_cluster_6: 14.147
- **Magnitude:** 8014.08 | **LOC:** 12187 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (62.7%), Complexity Load (formerly Cognitive Load) (49.7%), Concurrency Surface (formerly Concurrency) (37.0%), Dead Code Surface (formerly Dead Code) (4.9%)
- **Documentation Coverage:** 57.6547% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `$CompileProvider` **(Many-Argument Workhorses)** (Impact: 455.7)
    * *Intent:* * var templateHTML = angular.element('<p>{{total}}</p>'), * scope = ....; * * var clonedElement = $c...
  * `compileNodes` **(Many-Argument Workhorses)** (Impact: 338.1)
    * *Intent:* /** * Compile function matches each node in nodeList against the directives. Once all directives * f...
  * `applyDirectivesToNode` **(Many-Argument Workhorses)** (Impact: 337.3)
    * *Intent:* * scope argument is auto-generated to the new * child of the transcluded parent scope. * argument ha...
  * `link` **(Many-Argument Workhorses)** (Impact: 195.7)
  * `$RootScopeProvider` **(Many-Argument Workhorses)** (Impact: 151.0)
    * *Intent:* * Increasing the TTL could have performance implications, so you should not change it without * prop...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 439 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 16
* *Async & Concurrency (weighted view):* 112
* *State Mutation (weighted view):* 1605
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 965`, Structural Keywords (return/def/void/export) `structural_boundaries: 1135`, Calls & Signatures With Arguments `args: 989`, Function Declarations `func_start: 523`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, Process Exit, Eval & Shell Execution `high_risk_execution: 18`, State Mutation `state_mutation: 727`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 14`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 375`, Test Assertions `test: 146`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/swc_ecma_minifier/tests/benches-full/vue.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.933)
- **Top Global Matches:** file_cluster_4: 9.933, file_cluster_6: 11.519, file_cluster_12: 15.041
- **Magnitude:** 7267.7 | **LOC:** 4452 | **CtrlFlow:** 63.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.9%), Concurrency Surface (formerly Concurrency) (58.3%), Connectivity (formerly Api Exposure) (44.8%), Complexity Load (formerly Cognitive Load) (36.9%)
- **Documentation Coverage:** 77.5828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ast` **(Compute Cores)** (Impact: 323.2)
    * *Intent:* /* */ var ref$1 = (baseCompile = function(template, options) {
  * `patch` **(Compute Cores)** (Impact: 293.6)
  * `createComponent` **(Many-Argument Workhorses)** (Impact: 194.2)
  * `processElement` **(Compute Cores)** (Impact: 147.8)
  * `patchVnode` **(Compute Cores)** (Impact: 144.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 372 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 112
* *State Mutation (weighted view):* 1249
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1043`, Structural Keywords (return/def/void/export) `structural_boundaries: 1146`, Calls & Signatures With Arguments `args: 617`, Function Declarations `func_start: 411`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 505`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 97`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `crates/swc_node_comments/src/lib.rs` (RUST) | Magnitude: 101.46 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 22), Branches & Conditionals (branch: 18)
- `crates/swc_ecma_transforms_typescript/src/typescript.rs` (RUST) | Magnitude: 84.72 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Generics & Type Parameters (generics: 20), Calls & Signatures With Arguments (args: 18)
- `crates/swc_ecma_transforms_react/src/pure_annotations/tests.rs` (RUST) | Magnitude: 23.92 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 231), Variable Declarations (core_var_decl: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 33), snake_case Names (design_snake_case: 24)
- `crates/swc_estree_compat/src/swcify/pat.rs` (RUST) | Magnitude: 40.58 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 13)
- `crates/swc_ecma_parser/tests/tsc/twoGenericInterfacesWithDifferentConstraints.ts` (TYPESCRIPT) | Magnitude: 17.98 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 31), Space Indentation (indent_spaces: 26), Generics & Type Parameters (generics: 15), Class / Struct Declarations (class_start: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `crates/swc/tests/tsc-references/exportClassNameWithObjectAMD.1.normal.js` (JAVASCRIPT) | Magnitude: 2.7 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `crates/swc/tests/tsc-references/anonymousDefaultExportsAmd.1.normal.js` (JAVASCRIPT) | Magnitude: 3.96 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Calls & Signatures With Arguments (args: 5), Closures & Lambdas (closures: 4), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 4)
- `crates/swc/tests/tsc-references/TwoInternalModulesWithTheSameNameAndDifferentCommonRoot.2.minified.js` (JAVASCRIPT) | Magnitude: 3.9 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Short-Circuit Boolean Operators (short_circuit: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Function Declarations (func_start: 3)
- `crates/swc/tests/tsc-references/tsxStatelessFunctionComponentWithDefaultTypeParameter1.1.normal.js` (JAVASCRIPT) | Magnitude: 1.98 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 2), Variable Declarations (core_var_decl: 2)
- `crates/swc_ecma_minifier/tests/fixture/projects/next/archive-1/808.7518829f34ebf3ce0082/output.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Closures & Lambdas (closures: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `crates/swc_bundler/tests/deno-exec/deno-8224/haystack-core/input/filter/TokenObj.ts` (TYPESCRIPT) | Magnitude: 30.64 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Public / Exported Surface (api: 12), Documentation Blocks (doc: 12)
- `crates/swc_bundler/tests/deno-exec/deno-8224/haystack-core/input/core/HDateTime.ts` (TYPESCRIPT) | Magnitude: 144.98 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 204), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Documentation Blocks (doc: 33), Branches & Conditionals (branch: 30)
- `crates/swc/tests/tsc-references/importCallExpression2ES2020.2.minified.js` (JAVASCRIPT) | Magnitude: 3.26 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 1)
- `crates/swc_ecma_transforms_compat/tests/__swc_snapshots__/tests/es2015_parameters.rs/rest_binding_deoptimisation.js` (JAVASCRIPT) | Magnitude: 8.42 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 3), State Mutation (state_mutation: 2)
- `crates/swc_ecma_transforms_module/tests/fixture/common/allow-top-level-this/true/output.amd.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Closures & Lambdas (closures: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `crates/swc_ecma_minifier/tests/format.rs` (RUST) | Magnitude: 17.6 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)
- `crates/swc_ecma_parser/tests/tsc/importCallExpressionReturnPromiseOfAny.ts` (TYPESCRIPT) | Magnitude: 9.98 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 9), Space Indentation (indent_spaces: 5), Async & Concurrency (concurrency: 4)
- `crates/swc/tests/deno-unit/resources_test.ts` (TYPESCRIPT) | Magnitude: 18.4 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 12), Calls & Signatures With Arguments (args: 8)
- `crates/swc_ecma_minifier/tests/fixture/projects/wmr/archive-1/chunks/prerender.93c6f601/output.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 5), Closures & Lambdas (closures: 4)
- `crates/swc_sourcemap/src/decoder.rs` (RUST) | Magnitude: 220.96 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 379), Structural Keywords (return/def/void/export) (structural_boundaries: 115), Branches & Conditionals (branch: 65), Variable Declarations (core_var_decl: 65)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `crates/swc/tests/tsc-references/typedefCrossModule3.2.minified.js` (JAVASCRIPT) | Magnitude: 3.2 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Function Declarations (func_start: 2), Calls & Signatures With Arguments (args: 1), Public / Exported Surface (api: 1)
- `crates/swc/tests/fixture/issues-8xxx/8367/input/index.ts` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `crates/swc/tests/tsc-references/constructorTagOnClassConstructor.2.minified.js` (JAVASCRIPT) | Magnitude: 4.34 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Function Declarations (func_start: 4), Calls & Signatures With Arguments (args: 2), Public / Exported Surface (api: 2)
- `crates/swc/tests/tsc-references/jsDeclarationsExportAssignedVisibility.2.minified.js` (JAVASCRIPT) | Magnitude: 6.38 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Function Declarations (func_start: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 3), Calls & Signatures With Arguments (args: 2)
- `crates/swc/tests/tsc-references/callChainWithSuper(target=es2020).1.normal.js` (JAVASCRIPT) | Magnitude: 3.52 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `crates/swc_ecma_parser/tests/tsc/witness.ts` (TYPESCRIPT) | Magnitude: 24.3 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 73), Space Indentation (indent_spaces: 30), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 24)
- `crates/swc_ecma_transforms_module/tests/fixture/common/issue-2344/2/output.cjs` (JAVASCRIPT) | Magnitude: 0.02 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 4), Class / Struct Declarations (class_start: 4)
- `crates/swc_ecma_minifier/tests/terser/compress/evaluate/unsafe_array/output.js` (JAVASCRIPT) | Magnitude: 15.22 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2), Print / Console Output (debug_prints: 1)
- `crates/swc_ecma_transforms_react/tests/integration/fixture/jsxdev-fragment/output.mjs` (JAVASCRIPT) | Magnitude: 0.02 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Imports & Includes (import: 1)
- `crates/swc_ecma_minifier/tests/fixture/issues/10054/if/output.js` (JAVASCRIPT) | Magnitude: 0.02 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Global State (globals: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `crates/swc_ecma_minifier/tests/terser/compress/issue_t120/issue_t120_1/output.js` (JAVASCRIPT) | Magnitude: 7.68 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 1), Short-Circuit Boolean Operators (short_circuit: 1)
- `crates/swc_ecma_codegen/tests/test262-min/65228d6a31a06406.js` (JAVASCRIPT) | Magnitude: 35.52 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Short-Circuit Boolean Operators (short_circuit: 26), State Mutation (state_mutation: 25), Bitwise Operations (bitwise_ops: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `crates/swc_ecma_codegen/tests/test262-min/ecba8fb326c2c985.js` (JAVASCRIPT) | Magnitude: 46.52 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 18), State Mutation (state_mutation: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `crates/swc_ecma_parser/tests/tsc/jsDeclarationsFunctionLikeClasses2.ts` (TYPESCRIPT) | Magnitude: 49.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), State Mutation (state_mutation: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 8)
- `crates/swc/tests/fixture/jsc-paths/7603/1/output/src/users/users.controller.ts` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Function Declarations (func_start: 12), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `crates/swc_ecma_transforms_compat/tests/private-in-object/to-native-fields/class-expression-instance/input.js` (JAVASCRIPT) | Magnitude: 5.16 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `crates/swc_ecma_transforms_compat/tests/private-in-object/to-native-fields/class-expression-static/input.js` (JAVASCRIPT) | Magnitude: 5.16 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `crates/swc/tests/babel-exec/packages/babel-plugin-proposal-private-methods/test/fixtures/private-method-loose/assignment/exec.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `crates/swc/tests/babel-exec/packages/babel-plugin-proposal-private-methods/test/fixtures/private-method-privateFieldsAsProperties/assignment/exec.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `crates/swc/tests/babel-exec/packages/babel-plugin-proposal-private-methods/test/fixtures/private-method/assignment/exec.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `crates/swc_css_parser/src/parser/macros.rs` (RUST) | Magnitude: 23.86 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Branches & Conditionals (branch: 14), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 12), Preprocessor Directives & Macros (macros: 12)
- `crates/swc_ecma_parser/src/parser/macros.rs` (RUST) | Magnitude: 17.78 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 8)
- `crates/swc_css_prefixer/tests/fixture/important/output.css` (CSS) | Magnitude: 0.01 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 3), Space Indentation (indent_spaces: 3), Class / Struct Declarations (class_start: 1)
- `crates/swc_ecma_parser/tests/span/ts/expr/const-assertion.ts` (TYPESCRIPT) | Magnitude: 10.52 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 1)
- `crates/swc_ecma_parser/tests/typescript/custom/issue-432-readonly-array/input.ts` (TYPESCRIPT) | Magnitude: 10.52 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `crates/swc/tests/tsc-references/ArrowFunction4.1.normal.js` (JAVASCRIPT) | Magnitude: 1.82 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Function Declarations (func_start: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Variable Declarations (core_var_decl: 1)
- `crates/swc/tests/tsc-references/parserX_ArrowFunction4.1.normal.js` (JAVASCRIPT) | Magnitude: 1.82 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Function Declarations (func_start: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Variable Declarations (core_var_decl: 1)
- `crates/swc_ecma_minifier/tests/terser/compress/harmony/array_literal_with_spread_4b/input.js` (JAVASCRIPT) | Magnitude: 1.94 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)
- `crates/swc_ecma_minifier/tests/terser/compress/harmony/array_literal_with_spread_4b/output.js` (JAVASCRIPT) | Magnitude: 1.94 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)
- `crates/swc_ecma_minifier/tests/terser/compress/harmony/array_literal_with_spread_4b/output.terser.js` (JAVASCRIPT) | Magnitude: 1.94 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `crates/swc_xml_parser/src/parser/mod.rs` (RUST) | Magnitude: 256.62 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 523), Structural Keywords (return/def/void/export) (structural_boundaries: 106), Branches & Conditionals (branch: 56), Variable Declarations (core_var_decl: 56)
- `crates/swc_ecma_minifier/tests/fixture/next/31077/static/chunks/1606726a.10299989c08cb523/output.js` (JAVASCRIPT) | Magnitude: 5.46 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2788), Short-Circuit Boolean Operators (short_circuit: 1000), Structural Keywords (return/def/void/export) (structural_boundaries: 991), Branches & Conditionals (branch: 889)
- `crates/swc/tests/vercel/full/react-autosuggest/1/input/index.js` (JAVASCRIPT) | Magnitude: 244.36 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Branches & Conditionals (branch: 49), Variable Declarations (core_var_decl: 49)
- `crates/swc_ecma_minifier/tests/fixture/issues/react-autosuggest/1/input.js` (JAVASCRIPT) | Magnitude: 0.24 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Branches & Conditionals (branch: 49), Variable Declarations (core_var_decl: 49)
- `crates/swc_ecma_minifier/tests/fixture/issues/8643/input.js` (JAVASCRIPT) | Magnitude: 0.23 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Branches & Conditionals (branch: 32), Calls & Signatures With Arguments (args: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `bindings/binding_typescript_wasm/src/lib.rs` (RUST) | Magnitude: 59.86 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Generics & Type Parameters (generics: 29), Calls & Signatures With Arguments (args: 23)
- `crates/swc_bundler/tests/common/mod.rs` (RUST) | Magnitude: 122.44 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 239), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 49), snake_case Names (design_snake_case: 45)
- `crates/swc_common/src/source_map.rs` (RUST) | Magnitude: 738.14 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1233), Structural Keywords (return/def/void/export) (structural_boundaries: 314), Variable Declarations (core_var_decl: 223), Documentation Blocks (doc: 221)
- `crates/swc_ecma_parser/tests/tsc/subtypingWithConstructSignatures4.ts` (TYPESCRIPT) | Magnitude: 35.24 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 132), Calls & Signatures With Arguments (args: 42), Generics & Type Parameters (generics: 35), Closures & Lambdas (closures: 31)
- `crates/swc_ecma_parser/tests/tsc/tsxOpeningClosingNames.tsx` (TYPESCRIPT) | Magnitude: 13.64 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Generics & Type Parameters (generics: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `crates/swc/tests/tsc-references/variadicTuples1.1.normal.js` (JAVASCRIPT) | Magnitude: 154.9 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 237), Variable Declarations (core_var_decl: 90), snake_case Names (design_snake_case: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 65)
- `crates/swc_ecma_minifier/tests/fixture/issues/8924/output.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2)
- `crates/swc_ecma_parser/tests/tsc/derivedGenericClassWithAny.ts` (TYPESCRIPT) | Magnitude: 11.52 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `crates/swc_ecma_codegen/tests/test262/f658dbaa20c36388.js` (JAVASCRIPT) | Magnitude: 12.6 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Branches & Conditionals (branch: 1), Short-Circuit Boolean Operators (short_circuit: 1), Calls & Signatures With Arguments (args: 1)
- `crates/swc_ecma_minifier/tests/terser/compress/conditionals/delete_conditional_1/input.js` (JAVASCRIPT) | Magnitude: 13.12 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Print / Console Output (debug_prints: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `crates/swc/tests/vercel/loader-only/react-autowhatever/1/output/index.js` (JAVASCRIPT) | Magnitude: 31.62 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 11)
- `crates/swc_node_bundler/tests/pass/cjs/issue-967-recursive-require/output/entry.js` (JAVASCRIPT) | Magnitude: 64.3 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 13), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 12)
- `crates/swc_bundler/src/bundler/import/mod.rs` (RUST) | Magnitude: 297.38 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 477), Structural Keywords (return/def/void/export) (structural_boundaries: 151), Branches & Conditionals (branch: 71), Variable Declarations (core_var_decl: 58)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/CI.yml` -> Churn: **74.15%** | Cog Load: 8.6219% | Debt: 99.5207%
- `crates/swc_ecma_transforms_base/src/helpers/_wrap_reg_exp.js` -> Churn: **50.61%** | Cog Load: 100.0% | Debt: 79.35%
- `packages/helpers/esm/_wrap_reg_exp.js` -> Churn: **50.61%** | Cog Load: 100.0% | Debt: 49.2285%
- `crates/swc_ecma_minifier/src/compress/optimize/mod.rs` -> Churn: **50.61%** | Cog Load: 27.5845% | Debt: 73.1873%
- `crates/swc_ecma_minifier/src/program_data.rs` -> Churn: **50.61%** | Cog Load: 54.1684% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `crates/swc_ecma_minifier/tests/benches-full/victory.js` -> **Austaras** (100.0% isolated ownership) | Magnitude: 18622.58
- `crates/swc_ecma_minifier/tests/projects/output/react-dom-17.0.2.js` -> **Austaras** (100.0% isolated ownership) | Magnitude: 14151.78
- `crates/swc_es_parser/src/parser.rs` -> **Donny/강동윤** (100.0% isolated ownership) | Magnitude: 3670.5
- `crates/swc_ecma_parser/src/parser/typescript.rs` -> **Donny/강동윤** (100.0% isolated ownership) | Magnitude: 2629.14
- `crates/swc_ecma_transforms_proposal/src/decorator_impl.rs` -> **Donny/강동윤** (100.0% isolated ownership) | Magnitude: 1603.94

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `crates/swc_config/src/merge.rs` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.988%)
- `crates/swc_ecma_utils/src/lib.rs` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 47.8202%)
- `crates/swc_ecma_codegen/src/lib.rs` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 81.8892%)
- `crates/swc_ecma_parser/src/parser/mod.rs` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 27.3154%)
- `crates/swc_ecma_transforms_proposal/src/explicit_resource_management.rs` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 92.1082%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `crates/swc_common/src/syntax_pos.rs` -> **Severity: 0.613** (Embedded: 0.0124 * Error Risk: 49.2831%)
- `packages/helpers/esm/_inherits.js` -> **Severity: 0.577** (Embedded: 0.0114 * Error Risk: 50.7142%)
- `packages/helpers/esm/_call_super.js` -> **Severity: 0.574** (Embedded: 0.0113 * Error Risk: 50.7142%)
- `crates/swc_ecma_minifier/src/option/mod.rs` -> **Severity: 0.535** (Embedded: 0.0109 * Error Risk: 49.1143%)
- `crates/swc_common/src/syntax_pos/hygiene.rs` -> **Severity: 0.486** (Embedded: 0.0087 * Error Risk: 55.784%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/helpers/esm/_class_call_check.js` -> **Severity: 2019.9** (Blast Radius: 20.199 * Doc Risk: 100.0%)
- `packages/helpers/esm/_inherits.js` -> **Severity: 266.5** (Blast Radius: 2.665 * Doc Risk: 100.0%)
- `packages/helpers/esm/_call_super.js` -> **Severity: 261.1** (Blast Radius: 2.611 * Doc Risk: 100.0%)
- `packages/helpers/esm/_set_prototype_of.js` -> **Severity: 254.4** (Blast Radius: 2.544 * Doc Risk: 100.0%)
- `packages/helpers/esm/_async_to_generator.js` -> **Severity: 235.9** (Blast Radius: 2.359 * Doc Risk: 100.0%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 14189 literal sites + 357 sites through wrappers = 14546
- **`panics_and_aborts`:** 9287 literal sites + 252 sites through wrappers = 9539

- `throwError` (function, panics_and_aborts, primitive): 39 call sites in 1 files -- `crates/swc_ecma_minifier/benches/full/echarts.js`
- `throwError` (function, panics_and_aborts, primitive): 39 call sites in 1 files -- `crates/swc_ecma_minifier/tests/benches-full/echarts.js`
- `fn` (function, debug_prints, primitive): 24 call sites in 1 files -- `crates/swc_ecma_minifier/tests/terser/compress/collapse_vars/collapse_vars_side_effects_2/input.js`
- `fn` (function, debug_prints, primitive): 24 call sites in 1 files -- `crates/swc_ecma_minifier/tests/terser/compress/collapse_vars/collapse_vars_side_effects_2/output.js`
- `fn` (function, debug_prints, primitive): 24 call sites in 1 files -- `crates/swc_ecma_minifier/tests/terser/compress/collapse_vars/collapse_vars_side_effects_2/output.terser.js`
- `r` (function, debug_prints, primitive): 24 call sites in 1 files -- `crates/swc_ecma_minifier/tests/terser/compress/collapse_vars/collapse_vars_side_effects_2/output.mangleOnly.js`
- `log` (function, debug_prints, primitive): 18 call sites in 1 files -- `crates/swc_ecma_minifier/scripts/x/terser/compress.js`
- `disposedWarning` (function, debug_prints, primitive): 13 call sites in 1 files -- `crates/swc_ecma_minifier/tests/benches-full/echarts.js`
- `P` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `crates/swc_ecma_minifier/tests/fixture/next/react-pdf-renderer/input.js`
- `print_error` (function, debug_prints, primitive): 7 call sites in 1 files -- `crates/swc_ecma_minifier/benches/full/terser.js`
- `print_error` (function, debug_prints, primitive): 7 call sites in 1 files -- `crates/swc_ecma_minifier/tests/benches-full/terser.js`
- `log` (function, debug_prints, primitive): 6 call sites in 1 files -- `crates/swc_ecma_minifier/tests/terser/compress/collapse_vars/collapse_vars_assignment/input.js`
*(+204 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 398699 call pairs -- scoped 29.1%, unique 0.0%, ambiguous 34.5%, external 36.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 262004 | 27.7% | 0.0% | 34.5% | 37.8% |
| rust | 101679 | 30.4% | 0.0% | 35.4% | 34.2% |
| typescript | 34708 | 35.9% | 0.0% | 32.4% | 31.8% |
| shell | 286 | 1.4% | 0.0% | 0.0% | 98.6% |
| python | 22 | 4.5% | 0.0% | 0.0% | 95.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 18895 source files by call graph, 0 headers by include count, 39139 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `crates/hstr/src/wtf8/mod.rs` | 246 (+5 possible) | 523 | 817 |
| `crates/swc_arena/src/lib.rs` | 203 (+30 possible) | 375 | 253 |
| `crates/swc_ecma_utils/src/lib.rs` | 145 (+9 possible) | 330 | 377 |
| `crates/swc_common/src/source_map.rs` | 143 (+30 possible) | 230 | 411 |
| `crates/swc_common/src/errors/mod.rs` | 135 (+7 possible) | 193 | 169 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @swc/helpers | 3609 | 7009 | 0 |
| core-js | 189 | 4234 | 0 |
| rustc_hash | 179 | 230 | 0 |
| anyhow | 119 | 211 | 0 |
| regenerator-runtime | 76 | 76 | 0 |
| https: | 71 | 93 | 0 |
| foo.json | 64 | 64 | 0 |
| @nestjs/common | 40 | 40 | 0 |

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
