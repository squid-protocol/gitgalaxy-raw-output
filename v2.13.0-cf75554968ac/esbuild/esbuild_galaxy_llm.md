# ARCHITECTURAL_BRIEF: esbuild
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/evanw/esbuild.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 322 analyzed artifact(s), 160868 LOC.
- **Load-bearing artifact:** `internal/logger/logger.go` -- 67 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pkg/api/api_impl.go` -- pulls in 32 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `internal/js_parser/js_parser.go` at magnitude 14670.0 (structural weight, not risk).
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
| Total Artifacts | 348 |
| Analyzed Artifacts (Scanned) | 322 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 26 |
| Total LOC | 160868 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 92.5% |
| Dominant Lang | GO |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.433 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1883 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9661 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 15 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| GO | 147 | 116683 | 45.7% |
| PLAINTEXT | 55 | 0 | 17.1% |
| MARKDOWN | 46 | 0 | 14.3% |
| JAVASCRIPT | 24 | 29175 | 7.5% |
| TYPESCRIPT | 20 | 9072 | 6.2% |
| JSON | 13 | 3242 | 4.0% |
| XML | 5 | 0 | 1.6% |
| HTML | 5 | 1456 | 1.6% |
| YAML | 4 | 347 | 1.2% |
| MAKEFILE | 1 | 804 | 0.3% |
| SHELL | 1 | 17 | 0.3% |
| CSS | 1 | 72 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 322 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 43%, Large Core Modules (3) 17%, Compute Cores Files 9%, Large Core Modules 9%, State Mutators Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 221 | 68.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 101 | 31.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 26*

**Composition by Extension & Reason:**
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 5x Excluded (Explicitly Denied Extension: '.png')
- `.go`: 1x Excluded (Machine-Generated Source Code Signature: 423 LOC), 1x Excluded (Machine-Generated Source Code Signature: 938 LOC), 1x Excluded (Embedded Hex Payload: 4058 hex tokens in 2066 LOC)
- `.md`: 2x Excluded (ignored directory: docs)
- `.json`: 1x Excluded (Massive Static Asset Blob: 5304 LOC), 1x Excluded (Static Asset Blob without Intent: 2344 LOC)
- `.mod`: 1x Unsupported Format (.mod)
- `.sum`: 1x Excluded (Unsupported Extension: '.sum')
- `.version`: 1x Excluded (Unsupported Extension: '.version')
- `.ts`: 1x Unsupported Format (.undeterminable)
- `.js`: 1x Excluded (ignored directory: node_modules)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.conf`: 1x Excluded (Unsupported Extension: '.conf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 35.1 | 23.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.4 | 42.6 | 55.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 34.8 | 22.3 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 26.3 | 2.3 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 87.9 | 8.1 | 3.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 57.1 | 91.6 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 14.2 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.7 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 62.3 | 5.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 76.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1499 | 102 | 11 | `internal/js_parser/js_parser.go` |
| cleanup | 358 | 36 | 1 | `scripts/js-api-tests.js` |
| guards | 2481 | 158 | 20 | `internal/js_parser/js_parser.go` |
| danger | 1309 | 87 | 6 | `scripts/decorator-tests.ts` |
| concurrency | 2978 | 57 | 10 | `scripts/js-api-tests.js` |
| connectivity | 5097 | 138 | 30 | `internal/js_ast/js_ast.go` |
| io | 634 | 50 | 3 | `Makefile` |
| crypto | 4 | 4 | 0 | `lib/npm/node-install.ts` |
| ipc | 156 | 26 | 0 | `lib/npm/node.ts` |
| time | 38 | 13 | 0 | `pkg/api/serve_other.go` |
| serialization | 193 | 25 | 0 | `scripts/js-api-tests.js` |
| regex | 334 | 37 | 1 | `scripts/plugin-tests.js` |
| events | 76 | 16 | 0 | `scripts/js-api-tests.js` |
| tests | 3626 | 49 | 5 | `scripts/js-api-tests.js` |
| docs | 561 | 93 | 4 | `lib/shared/types.ts` |
| debt | 1889 | 70 | 4 | `scripts/decorator-tests.js` |
| mutation | 25753 | 179 | 180 | `internal/js_parser/js_parser.go` |
| dead_code | 2484 | 145 | 15 | `scripts/js-api-tests.js` |
| credential | 314 | 11 | 0 | `scripts/browser/package-lock.json` |
| threat | 37 | 13 | 0 | `internal/bundler_tests/bundler_default_test.go` |
| ml_ai | 100 | 17 | 0 | `internal/js_ast/js_ast_helpers.go` |
| ui | 37 | 9 | 0 | `scripts/try.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Makefile` (Hits: 123)
- `scripts/js-api-tests.js` (Hits: 118)
- `scripts/esbuild.js` (Hits: 44)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **logger.go** (`internal/logger/logger.go`) — 67 inbound connections
2. **config.go** (`internal/config/config.go`) — 38 inbound connections
3. **bitset.go** (`internal/helpers/bitset.go`) — 36 inbound connections
4. **compat.go** (`internal/compat/compat.go`) — 34 inbound connections
5. **ast.go** (`internal/ast/ast.go`) — 31 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **api_impl.go** (`pkg/api/api_impl.go`) — 32 outbound dependencies
2. **linker.go** (`internal/linker/linker.go`) — 31 outbound dependencies
3. **bundler.go** (`internal/bundler/bundler.go`) — 30 outbound dependencies
4. **bundler_test.go** (`internal/bundler_tests/bundler_test.go`) — 16 outbound dependencies
5. **js_parser.go** (`internal/js_parser/js_parser.go`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `visitExprInOut` **(Many-Argument Workhorses)** (@ `internal/js_parser/js_parser.go`) -> Impact: **1342.3** | LOC: 2424
  * *Intent:* // This function takes "exprIn" as input from the caller and produces "exprOut" // for the caller to pass along extra data. This is mostly for optiona...
- `printExpr` **(Many-Argument Workhorses)** (@ `internal/js_printer/js_printer.go`) -> Impact: **923.4** | LOC: 1348
- `parseOptionsImpl` **(Many-Argument Workhorses)** (@ `pkg/cli/cli_impl.go`) -> Impact: **795.4** | LOC: 926
- `visitAndAppendStmt` **(Many-Argument Workhorses)** (@ `internal/js_parser/js_parser.go`) -> Impact: **603.0** | LOC: 1218
- `parseStmt` **(Many-Argument Workhorses)** (@ `internal/js_parser/js_parser.go`) -> Impact: **486.0** | LOC: 1348
- `parseProperty` **(Many-Argument Workhorses)** (@ `internal/js_parser/js_parser.go`) -> Impact: **441.4** | LOC: 555
- `parseSuffix` **(Many-Argument Workhorses)** (@ `internal/js_parser/js_parser.go`) -> Impact: **416.0** | LOC: 718
- `printStmt` **(Many-Argument Workhorses)** (@ `internal/js_printer/js_printer.go`) -> Impact: **347.0** | LOC: 809
- `parsePrefix` **(Many-Argument Workhorses)** (@ `internal/js_parser/js_parser.go`) -> Impact: **298.5** | LOC: 610
- `mangleStmts` **(Many-Argument Workhorses)** (@ `internal/js_parser/js_parser.go`) -> Impact: **275.4** | LOC: 519

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `internal/js_parser` | 11 | 20839.94 | 44.62% | 36.09% |
| `scripts` | 28 | 15253.08 | 52.29% | 22.77% |
| `internal/css_parser` | 21 | 7797.14 | 59.01% | 22.37% |
| `internal/bundler_tests` | 15 | 4847.2 | 4.39% | 68.77% |
| `internal/linker` | 2 | 4596.92 | 64.08% | 12.3% |
| `internal/resolver` | 7 | 4240.26 | 47.9% | 32.13% |
| `internal/js_printer` | 2 | 3959.4 | 42.37% | 52.41% |
| `internal/js_ast` | 4 | 3313.34 | 20.77% | 35.28% |
| `pkg/api` | 8 | 3116.4 | 25.96% | 37.91% |
| `lib/shared` | 5 | 2968.23 | 72.0% | 21.39% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `internal/helpers/float.go` -> **100.0%** Exposure
- `scripts/decorator-tests.ts` -> **100.0%** Exposure
- `scripts/decorator-tests.js` -> **100.0%** Exposure
- `internal/fs/iswin_wasm.go` -> **99.9925%** Exposure
- `npm/esbuild-wasm/bin/esbuild` -> **99.9901%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cmd/esbuild/stdio_protocol.go` -> **100.0%** Exposure
- `internal/bundler_tests/bundler_test.go` -> **100.0%** Exposure
- `internal/config/config.go` -> **100.0%** Exposure
- `internal/css_parser/css_decls.go` -> **100.0%** Exposure
- `internal/css_parser/css_decls_box_shadow.go` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `scripts/decorator-tests.js` -> **0** Orphaned Functions | **535** Duplicates
- `scripts/decorator-tests.ts` -> **0** Orphaned Functions | **408** Duplicates
- `scripts/js-api-tests.js` -> **323** Orphaned Functions | **44** Duplicates
- `internal/bundler_tests/bundler_default_test.go` -> **301** Orphaned Functions | **0** Duplicates
- `internal/js_parser/js_parser_test.go` -> **130** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `903` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `internal/js_parser/js_parser.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.799)
- **Top Global Matches:** file_cluster_8: 7.799, file_cluster_6: 12.999, file_cluster_4: 21.204
- **Magnitude:** 14670.0 | **LOC:** 18789 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **16**; blast radius 4.157; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 85.4369% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visitExprInOut` **(Many-Argument Workhorses)** (Impact: 1342.3)
    * *Intent:* // This function takes "exprIn" as input from the caller and produces "exprOut" // for the caller to...
  * `visitAndAppendStmt` **(Many-Argument Workhorses)** (Impact: 603.0)
  * `parseStmt` **(Many-Argument Workhorses)** (Impact: 486.0)
  * `parseProperty` **(Many-Argument Workhorses)** (Impact: 441.4)
  * `parseSuffix` **(Many-Argument Workhorses)** (Impact: 416.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 1821 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 32
* *State Mutation (weighted view):* 5667
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3369`, Structural Keywords (return/def/void/export) `structural_boundaries: 1425`, Calls & Signatures With Arguments `args: 196`, Function Declarations `func_start: 196`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 34`, State Mutation `state_mutation: 2025`, Commented-Out Code `dead_code: 62`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 35`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.157
  * `Betweenness (structural):` 0.003721 | `Closeness (structural):` 0.066783
  * `Imports (Out-Degree: 22):` fmt, ast, compat, config, helpers, js_ast, js_lexer, logger...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `internal/linker/linker.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.524)
- **Top Global Matches:** file_cluster_8: 6.524, file_cluster_6: 17.118, file_cluster_3: 19.949
- **Magnitude:** 4508.92 | **LOC:** 7294 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **31**; blast radius 2.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.8%), Guard Balance (formerly Safety Score) (69.0%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scanImportsAndExports` **(I/O & Config Routines)** (Impact: 188.8)
  * `generateCodeForFileInChunkJS` **(Many-Argument Workhorses)** (Impact: 181.7)
  * `generateChunkJS` **(Many-Argument Workhorses)** (Impact: 153.4)
  * `convertStmtsForChunk` **(Many-Argument Workhorses)** (Impact: 141.6)
  * `generateChunkCSS` **(Many-Argument Workhorses)** (Impact: 140.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 17 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 602 instances
* *Async & Concurrency (weighted view):* 56
* *Manual Memory Allocation (weighted view):* 54
* *State Mutation (weighted view):* 1917
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1035`, Structural Keywords (return/def/void/export) `structural_boundaries: 580`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 713`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 20`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.65
  * `Betweenness (structural):` 0.006882 | `Closeness (structural):` 0.039696
  * `Imports (Out-Degree: 36):` bytes, base64, binary, fmt, ast, bundler, compat, config...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `internal/js_printer/js_printer.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.454)
- **Top Global Matches:** file_cluster_6: 8.454, file_cluster_8: 10.391, file_cluster_4: 15.85
- **Magnitude:** 3777.18 | **LOC:** 5026 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 2.278; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.8%), Guard Balance (formerly Safety Score) (62.6%)
- **Documentation Coverage:** 89.1892% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printExpr` **(Many-Argument Workhorses)** (Impact: 923.4)
  * `printStmt` **(Many-Argument Workhorses)** (Impact: 347.0)
  * `printUnquotedUTF16` **(Many-Argument Workhorses)** (Impact: 135.2)
  * `printRequireOrImportExpr` **(Many-Argument Workhorses)** (Impact: 125.6)
  * `printProperty` **(Compute Cores)** (Impact: 121.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 335 instances
* *State Mutation (weighted view):* 1013
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1043`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 343`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.278
  * `Betweenness (structural):` 0.000296 | `Closeness (structural):` 0.03705
  * `Imports (Out-Degree: 13):` bytes, fmt, ast, compat, config, helpers, js_ast, logger...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `scripts/js-api-tests.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.065)
- **Top Global Matches:** file_cluster_10: 8.065, file_cluster_15: 8.361, file_cluster_12: 8.664
- **Magnitude:** 3516.02 | **LOC:** 8070 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.657; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (91.6%), Guard Balance (formerly Safety Score) (45.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeEventStream` **(Callbacks & Closures)** (Impact: 19.0)
  * `testWatchStdoutChildProcess` **(Callbacks & Closures)** (Impact: 16.3)
  * `testIncrementalChildProcessExit` **(Callbacks & Closures)** (Impact: 12.0)
    * *Intent:* // More info about this test case: https://github.com/evanw/esbuild/issues/2727
  * `rebuildCancel` **(Callbacks & Closures)** (Impact: 11.5)
  * `rapidRebuildCancel` **(Defensive Guards)** (Impact: 10.5)
    * *Intent:* // This test checks for races between manual "rebuild()" and "cancel()". // Ideally calling "cancel(...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 98 instances
* *Amplified Cascading Flux:* 50 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 46
* *Async & Concurrency (weighted view):* 1973
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 1499`, Calls & Signatures With Arguments `args: 732`, Function Declarations `func_start: 531`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, Process Exit, Eval & Shell Execution `high_risk_execution: 50`, State Mutation `state_mutation: 113`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 44`, Unreferenced Definitions `unreferenced_by_name: 323`
* *Architecture:* File & Network I/O `io: 118`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 1483`, Imports & Includes `import: 57`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 154`, Test Assertions `test: 964`, Resource Cleanup (close/free/dispose) `cleanup: 86`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.657
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` , esbuild, assert, child_process, crypto, javascript, events, fs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/decorator-tests.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 15.53)
- **Top Global Matches:** file_cluster_10: 15.53, file_cluster_12: 15.681, file_cluster_15: 16.598
- **Magnitude:** 3484.28 | **LOC:** 5384 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 3.065; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (92.7%), Complexity Load (formerly Cognitive Load) (90.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__decorateElement` **(Compute Cores)** (Impact: 130.8)
  * `__runInitializers` **(Compute Cores)** (Impact: 9.1)
  * `prettyPrint` **(Defensive Guards)** (Impact: 7.5)
  * `__decoratorContext` **(Callbacks & Closures)** (Impact: 7.4)
  * `__privateAdd` **(Compute Cores)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 50 instances
* *Amplified Cascading Flux:* 222 instances
* *Async & Concurrency (weighted view):* 306
* *State Mutation (weighted view):* 1672
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 2486`, Calls & Signatures With Arguments `args: 1870`, Function Declarations `func_start: 639`, Class / Struct Declarations `class_start: 131`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, State Mutation `state_mutation: 1228`, Duplicated Logic `duplicate_logic: 535`
* *Architecture:* Async & Concurrency `concurrency: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.065
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003115
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `internal/bundler/bundler.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.741)
- **Top Global Matches:** file_cluster_3: 9.741, file_cluster_8: 14.711, file_cluster_6: 27.484
- **Magnitude:** 2658.26 | **LOC:** 3532 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **30**; blast radius 3.221; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.2%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 75.6098% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseFile` **(Many-Argument Workhorses)** (Impact: 220.8)
  * `processScannedFiles` **(Many-Argument Workhorses)** (Impact: 153.4)
  * `runOnLoadPlugins` **(Many-Argument Workhorses)** (Impact: 112.6)
  * `addEntryPoints` **(Compute Cores)** (Impact: 108.6)
  * `RunOnResolvePlugins` **(Many-Argument Workhorses)** (Impact: 91.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 351 instances
* *Async & Concurrency (weighted view):* 65
* *Manual Memory Allocation (weighted view):* 26
* *State Mutation (weighted view):* 1092
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 548`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 390`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 7`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.221
  * `Betweenness (structural):` 0.007845 | `Closeness (structural):` 0.043134
  * `Imports (Out-Degree: 31):` bytes, base32, base64, fmt, ast, cache, compat, config...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `scripts/decorator-tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.236)
- **Top Global Matches:** file_cluster_5: 10.236, file_cluster_7: 10.332, file_cluster_12: 10.464
- **Magnitude:** 2613.28 | **LOC:** 3913 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.5%), Complexity Load (formerly Cognitive Load) (93.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prettyPrint` **(Defensive Guards)** (Impact: 7.5)
  * `run` **(Defensive Guards)** (Impact: 4.8)
  * `assertEq` **(Defensive Guards)** (Impact: 4.2)
  * `assertThrows` **(Defensive Guards)** (Impact: 4.2)
  * `fieldDec1` **(Callbacks & Closures)** (Impact: 4.0)
    * *Intent:* // Field decorators
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 56 instances
* *Amplified Cascading Flux:* 207 instances
* *Async & Concurrency (weighted view):* 337
* *State Mutation (weighted view):* 1152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 2481`, Calls & Signatures With Arguments `args: 1686`, Function Declarations `func_start: 494`, Class / Struct Declarations `class_start: 130`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 223`, State Mutation `state_mutation: 738`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 408`
* *Architecture:* Async & Concurrency `concurrency: 57`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.657
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/js_lexer/js_lexer.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.215)
- **Top Global Matches:** file_cluster_6: 6.215, file_cluster_4: 11.333, file_cluster_8: 14.275
- **Magnitude:** 2246.62 | **LOC:** 2666 | **CtrlFlow:** 31.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **9**; blast radius 4.005; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%)
- **Documentation Coverage:** 92.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Next` **(I/O & Config Routines)** (Impact: 241.6)
  * `tryToDecodeEscapeSequences` **(Many-Argument Workhorses)** (Impact: 152.1)
    * *Intent:* // If this fails, this returns "nil, false, end" where "end" is the value to // store to "lexer.end"...
  * `parseNumericLiteralOrDot` **(I/O & Config Routines)** (Impact: 120.3)
  * `NextInsideJSXElement` **(I/O & Config Routines)** (Impact: 56.0)
  * `scanCommentText` **(I/O & Config Routines)** (Impact: 46.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 351 instances
* *State Mutation (weighted view):* 1064
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 573`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 362`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 181`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.005
  * `Betweenness (structural):` 0.000306 | `Closeness (structural):` 0.070288
  * `Imports (Out-Degree: 7):` fmt, ast, config, helpers, js_ast, logger, strconv, strings...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `internal/js_ast/js_ast_helpers.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.754)
- **Top Global Matches:** file_cluster_8: 6.754, file_cluster_6: 17.727, file_cluster_3: 19.313
- **Magnitude:** 2236.22 | **LOC:** 3017 | **CtrlFlow:** 44.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **7**; blast radius 2.524; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.8%), Complexity Load (formerly Cognitive Load) (47.7%)
- **Documentation Coverage:** 61.3861% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SimplifyUnusedExpr` **(Many-Argument Workhorses)** (Impact: 192.7)
    * *Intent:* // This will return a nil expression if the expression can be totally removed. // // This function i...
  * `MangleIfExpr` **(Many-Argument Workhorses)** (Impact: 146.1)
    * *Intent:* // This function intentionally avoids mutating the input AST so it can be // called after the AST ha...
  * `CheckEqualityIfNoSideEffects` **(Many-Argument Workhorses)** (Impact: 115.5)
    * *Intent:* // Returns "equal, ok". If "ok" is false, then nothing is known about the two // values. If "ok" is ...
  * `FoldBinaryOperator` **(Many-Argument Workhorses)** (Impact: 111.1)
    * *Intent:* // This function intentionally avoids mutating the input AST so it can be // called after the AST ha...
  * `ExprCanBeRemovedIfUnused` **(Compute Cores)** (Impact: 109.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 118 instances
* *State Mutation (weighted view):* 359
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 753`, Structural Keywords (return/def/void/export) `structural_boundaries: 519`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 123`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.524
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.057304
  * `Imports (Out-Degree: 6):` ast, compat, helpers, logger, math, strconv, strings
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `internal/resolver/resolver.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.372)
- **Top Global Matches:** file_cluster_8: 6.372, file_cluster_6: 17.836, file_cluster_3: 18.796
- **Magnitude:** 2136.62 | **LOC:** 2973 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **16**; blast radius 3.468; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%), Complexity Load (formerly Cognitive Load) (58.9%)
- **Documentation Coverage:** 82.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finalizeImportsExportsResult` **(Many-Argument Workhorses)** (Impact: 270.7)
  * `parseTSConfigFromSource` **(Many-Argument Workhorses)** (Impact: 164.0)
  * `loadNodeModules` **(Many-Argument Workhorses)** (Impact: 113.0)
  * `Resolve` **(Many-Argument Workhorses)** (Impact: 112.4)
  * `ResolveGlob` **(Many-Argument Workhorses)** (Impact: 104.5)
    * *Intent:* // This returns nil on failure and non-nil on success. Note that this may // return an empty array t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 191 instances
* *State Mutation (weighted view):* 592
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 516`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 210`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 9`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.468
  * `Betweenness (structural):` 0.004477 | `Closeness (structural):` 0.052069
  * `Imports (Out-Degree: 18):` errors, fmt, ast, cache, compat, config, fs, helpers...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `lib/shared/common.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.479)
- **Top Global Matches:** file_cluster_4: 9.479, file_cluster_12: 11.657, file_cluster_6: 12.464
- **Magnitude:** 2133.72 | **LOC:** 1879 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 4.239; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildOrContextImpl` **(Many-Argument Workhorses)** (Impact: 196.2)
  * `flagsForBuildOptions` **(Many-Argument Workhorses)** (Impact: 152.8)
  * `buildOrContextContinue` **(Many-Argument Workhorses)** (Impact: 100.5)
    * *Intent:* // "buildOrContext" cannot be written using async/await due to "buildSync" // and must be written in...
  * `createChannel` **(Defensive Guards)** (Impact: 98.8)
    * *Intent:* // This can't use any promises in the main execution flow because it must work // for both sync and ...
  * `pushCommonFlags` **(Many-Argument Workhorses)** (Impact: 94.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 207 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 641
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 335`, Structural Keywords (return/def/void/export) `structural_boundaries: 344`, Calls & Signatures With Arguments `args: 160`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 227`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.239
  * `Betweenness (structural):` 7.8e-05 | `Closeness (structural):` 0.012461
  * `Imports (Out-Degree: 3):` stdio_protocol, types, uint8array_json_parser
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `internal/js_parser/js_parser_lower_class.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.896)
- **Top Global Matches:** file_cluster_8: 5.896, file_cluster_6: 17.038, file_cluster_3: 19.617
- **Magnitude:** 2089.08 | **LOC:** 2601 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 1.972; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.6%), Complexity Load (formerly Cognitive Load) (71.8%)
- **Documentation Coverage:** 78.7879% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processProperties` **(Many-Argument Workhorses)** (Impact: 180.7)
  * `finishAndGenerateCode` **(Many-Argument Workhorses)** (Impact: 129.4)
  * `lowerField` **(Many-Argument Workhorses)** (Impact: 100.6)
    * *Intent:* // Handle lowering of instance and static fields. Move their initializers // from the class body to ...
  * `analyzeProperty` **(Many-Argument Workhorses)** (Impact: 80.0)
  * `computeClassLoweringInfo` **(Compute Cores)** (Impact: 73.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 305 instances
* *State Mutation (weighted view):* 952
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 390`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 342`, Commented-Out Code `dead_code: 16`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.972
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.047042
  * `Imports (Out-Degree: 9):` fmt, ast, compat, config, helpers, js_ast, logger
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pkg/api/api_impl.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.578)
- **Top Global Matches:** file_cluster_4: 6.578, file_cluster_6: 6.98, file_cluster_9: 14.168
- **Magnitude:** 1756.36 | **LOC:** 2566 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **32**; blast radius 5.713; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.0%), Complexity Load (formerly Cognitive Load) (61.8%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateBuildOptions` **(Many-Argument Workhorses)** (Impact: 110.5)
  * `analyzeMetafileImpl` **(Many-Argument Workhorses)** (Impact: 80.8)
  * `rebuildImpl` **(Many-Argument Workhorses)** (Impact: 76.6)
  * `validateDefines` **(Many-Argument Workhorses)** (Impact: 75.6)
  * `validateFeatures` **(Many-Argument Workhorses)** (Impact: 53.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 204 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 14
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 638
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 420`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 230`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.713
  * `Betweenness (structural):` 0.009398 | `Closeness (structural):` 0.02289
  * `Imports (Out-Degree: 27):` bytes, base64, binary, errors, fmt, api_helpers, ast, bundler...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `internal/logger/logger.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.695)
- **Top Global Matches:** file_cluster_6: 5.695, file_cluster_4: 10.205, file_cluster_8: 14.969
- **Magnitude:** 1752.56 | **LOC:** 2074 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **67** in-repo importer(s); it depends on **9**; blast radius 67.379; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%), Complexity Load (formerly Cognitive Load) (67.3%)
- **Documentation Coverage:** 82.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `detailStruct` **(Many-Argument Workhorses)** (Impact: 74.3)
  * `msgString` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `GenerateStringInJSTable` **(Many-Argument Workhorses)** (Impact: 64.6)
    * *Intent:* // For Yarn PnP we sometimes parse JSON embedded in a JS string. This generates // a table that rema...
  * `PrintSummary` **(Many-Argument Workhorses)** (Impact: 63.2)
  * `NewStderrLog` **(Compute Cores)** (Impact: 51.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 224 instances
* *State Mutation (weighted view):* 680
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 320`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 232`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 187`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 12`, Locks & Synchronization `sync_locks: 18`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 67.379
  * `Betweenness (structural):` 0.000927 | `Closeness (structural):` 0.233991
  * `Imports (Out-Degree: 1):` binary, fmt, os, runtime, sort, strings, sync, time...
  * `Imported By (In-Degree: 67):` (Excluded from Brief to save tokens)

### `internal/css_parser/css_parser.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.47)
- **Top Global Matches:** file_cluster_8: 6.47, file_cluster_6: 11.7, file_cluster_4: 20.182
- **Magnitude:** 1714.32 | **LOC:** 2487 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **8**; blast radius 5.691; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseAtRule` **(Compute Cores)** (Impact: 238.9)
  * `convertTokensHelper` **(Many-Argument Workhorses)** (Impact: 149.8)
  * `parseListOfRules` **(Compute Cores)** (Impact: 64.8)
  * `mangleRules` **(Many-Argument Workhorses)** (Impact: 63.5)
  * `parseSelectorRule` **(Many-Argument Workhorses)** (Impact: 48.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 232 instances
* *State Mutation (weighted view):* 710
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 426`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 246`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.691
  * `Betweenness (structural):` 0.010768 | `Closeness (structural):` 0.061443
  * `Imports (Out-Degree: 13):` fmt, ast, compat, config, css_ast, css_lexer, logger, strings
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `pkg/cli/cli_impl.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.164)
- **Top Global Matches:** file_cluster_6: 6.164, file_cluster_8: 11.73, file_cluster_4: 13.266
- **Magnitude:** 1691.24 | **LOC:** 1565 | **CtrlFlow:** 34.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 2.754; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.8%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseOptionsImpl` **(Many-Argument Workhorses)** (Impact: 795.4)
  * `runImpl` **(Many-Argument Workhorses)** (Impact: 99.7)
  * `parseServeOptionsImpl` **(Compute Cores)** (Impact: 36.0)
  * `serveImpl` **(Defensive Guards)** (Impact: 21.4)
  * `parseOptionsForRun` **(Compute Cores)** (Impact: 18.0)
    * *Intent:* // This returns either BuildOptions, TransformOptions, or an error
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 205 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 620
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 400`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 210`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.754
  * `Betweenness (structural):` 0.000652 | `Closeness (structural):` 0.008011
  * `Imports (Out-Degree: 7):` fmt, cli_helpers, fs, logger, api, ioutil, net, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `scripts/plugin-tests.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.185)
- **Top Global Matches:** file_cluster_10: 7.185, file_cluster_12: 7.758, file_cluster_15: 9.188
- **Magnitude:** 1549.9 | **LOC:** 3513 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.657; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (76.6%), Complexity Load (formerly Cognitive Load) (73.3%), Guard Balance (formerly Safety Score) (46.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `importAttributesOnResolve` **(Callbacks & Closures)** (Impact: 10.4)
  * `onEndCallback` **(Callbacks & Closures)** (Impact: 10.0)
  * `setup` **(Callbacks & Closures)** (Impact: 9.3)
  * `main` **(Callbacks & Closures)** (Impact: 9.3)
  * `fetch` **(Callbacks & Closures)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Amplified Race Conditions:* 57 instances
* *Amplified Cascading Flux:* 9 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Async & Concurrency (weighted view):* 700
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 663`, Calls & Signatures With Arguments `args: 403`, Function Declarations `func_start: 216`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 78`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 96`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 415`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Test Assertions `test: 268`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.657
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ), esbuild, assert, async resolveKindURLToken( esbuild ) 
    let resolveKind =, fs, http, path, url...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/js_parser/js_parser_lower.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.492)
- **Top Global Matches:** file_cluster_6: 5.492, file_cluster_8: 12.091, file_cluster_4: 12.465
- **Magnitude:** 1424.38 | **LOC:** 2133 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 1.818; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.0%), Guard Balance (formerly Safety Score) (68.3%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lowerOptionalChain` **(Many-Argument Workhorses)** (Impact: 133.3)
  * `lowerFunction` **(Many-Argument Workhorses)** (Impact: 124.9)
  * `lowerObjectRestHelper` **(Many-Argument Workhorses)** (Impact: 104.0)
  * `markSyntaxFeature` **(Many-Argument Workhorses)** (Impact: 59.3)
  * `lowerTemplateLiteral` **(Many-Argument Workhorses)** (Impact: 41.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 179 instances
* *State Mutation (weighted view):* 575
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 217`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.818
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.046748
  * `Imports (Out-Degree: 10):` fmt, ast, compat, config, helpers, js_ast, logger
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `internal/bundler_tests/bundler_default_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.659)
- **Top Global Matches:** file_cluster_2: 5.659, file_cluster_15: 6.488, file_cluster_11: 7.174
- **Magnitude:** 1268.28 | **LOC:** 9410 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.657; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (93.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.4%), Connectivity (formerly Api Exposure) (12.4%), Dead Code Surface (formerly Dead Code) (4.8%)
- **Documentation Coverage:** 90.3654% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestRequireResolve` **(I/O & Config Routines)** (Impact: 3.9)
  * `TestMetafileVariousCases` **(I/O & Config Routines)** (Impact: 3.9)
  * `TestInjectWithDefine` **(I/O & Config Routines)** (Impact: 3.8)
  * `TestExternalModuleExclusionScopedPackage` **(I/O & Config Routines)** (Impact: 3.4)
  * `TestWarningsInsideNodeModules` **(I/O & Config Routines)** (Impact: 3.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 345`, Calls & Signatures With Arguments `args: 301`, Function Declarations `func_start: 301`
* *Risk/State:* Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 301`
* *Architecture:* Public / Exported Surface `api: 301`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 29`, Test Assertions `test: 301`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.657
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` entry1.css, entry2.css, bundler, compat, config, helpers, js_ast, logger...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/css_ast/css_ast.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.01)
- **Top Global Matches:** file_cluster_15: 6.01, file_cluster_11: 7.406, file_cluster_16: 8.046
- **Magnitude:** 1227.66 | **LOC:** 1581 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **6**; blast radius 14.09; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (39.4%)
- **Documentation Coverage:** 99.1266% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Equal` **(Compute Cores)** (Impact: 35.6)
  * `Equal` **(Compute Cores)** (Impact: 24.0)
  * `NumberOrFractionForPercentage` **(Compute Cores)** (Impact: 18.4)
  * `Equal` **(Compute Cores)** (Impact: 18.3)
  * `Equal` **(Compute Cores)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 118`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 310`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.09
  * `Betweenness (structural):` 0.001445 | `Closeness (structural):` 0.129362
  * `Imports (Out-Degree: 5):` ast, css_lexer, helpers, logger, strconv, strings
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `internal/css_printer/css_printer.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.949)
- **Top Global Matches:** file_cluster_8: 5.949, file_cluster_6: 14.606, file_cluster_3: 22.663
- **Magnitude:** 1191.56 | **LOC:** 1324 | **CtrlFlow:** 36.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 2.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.1%), Complexity Load (formerly Cognitive Load) (62.1%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printRule` **(Many-Argument Workhorses)** (Impact: 235.4)
  * `printTokens` **(Many-Argument Workhorses)** (Impact: 99.9)
  * `printCompoundSelector` **(Many-Argument Workhorses)** (Impact: 84.1)
  * `printIdent` **(Many-Argument Workhorses)** (Impact: 83.6)
    * *Intent:* // Note: This function is hot in profiles
  * `printMediaQuery` **(Many-Argument Workhorses)** (Impact: 73.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 284
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 329`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 96`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.097
  * `Betweenness (structural):` 0.000114 | `Closeness (structural):` 0.032551
  * `Imports (Out-Degree: 10):` fmt, ast, compat, config, css_ast, css_lexer, helpers, logger...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `internal/js_parser/ts_parser.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.477)
- **Top Global Matches:** file_cluster_6: 7.477, file_cluster_8: 10.191, file_cluster_4: 15.174
- **Magnitude:** 1080.5 | **LOC:** 2087 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 1.818; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.2%), Complexity Load (formerly Cognitive Load) (43.8%)
- **Documentation Coverage:** 62.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `skipTypeScriptTypeWithFlags` **(Many-Argument Workhorses)** (Impact: 193.7)
  * `parseTypeScriptNamespaceStmt` **(Many-Argument Workhorses)** (Impact: 68.8)
  * `generateClosureForTypeScriptNamespaceOrEnum` **(Many-Argument Workhorses)** (Impact: 65.9)
  * `parseTypeScriptEnumStmt` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `skipTypeScriptTypeParameters` **(Compute Cores)** (Impact: 45.4)
    * *Intent:* // This is the type parameter declarations that go with other symbol // declarations (class, functio...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 105 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 329
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 299`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 119`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.818
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.046748
  * `Imports (Out-Degree: 10):` fmt, ast, compat, helpers, js_ast, js_lexer, logger, strings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `internal/resolver/package_json.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.863)
- **Top Global Matches:** file_cluster_3: 8.863, file_cluster_8: 15.482, file_cluster_6: 28.336
- **Magnitude:** 1052.34 | **LOC:** 1463 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 1.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (53.4%)
- **Documentation Coverage:** 73.913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `esmPackageTargetResolve` **(Many-Argument Workhorses)** (Impact: 154.0)
  * `parseImportsExportsMap` **(Many-Argument Workhorses)** (Impact: 92.2)
  * `parsePackageJSON` **(Compute Cores)** (Impact: 90.6)
  * `checkBrowserMap` **(Many-Argument Workhorses)** (Impact: 83.8)
  * `esmPackageTargetReverseResolve` **(Many-Argument Workhorses)** (Impact: 57.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 93 instances
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 264`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 95`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.821
  * `Betweenness (structural):` 0.000293 | `Closeness (structural):` 0.036731
  * `Imports (Out-Degree: 10):` fmt, config, helpers, js_ast, js_lexer, js_parser, logger, url...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `internal/css_parser/css_decls_gradient.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.172)
- **Top Global Matches:** file_cluster_8: 5.172, file_cluster_6: 15.477, file_cluster_3: 21.191
- **Magnitude:** 1035.08 | **LOC:** 1039 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.82; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.9%), Guard Balance (formerly Safety Score) (75.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tryToParseColorStops` **(Compute Cores)** (Impact: 67.8)
  * `lowerAndMinifyGradient` **(Compute Cores)** (Impact: 63.3)
  * `parseGradient` **(Compute Cores)** (Impact: 53.5)
  * `removeColorInterpolation` **(Compute Cores)** (Impact: 52.0)
  * `removeImpliedPositions` **(Compute Cores)** (Impact: 43.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 163 instances
* *State Mutation (weighted view):* 505
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 179`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.82
  * `Betweenness (structural):` 0.000334 | `Closeness (structural):` 0.038615
  * `Imports (Out-Degree: 9):` fmt, compat, css_ast, css_lexer, helpers, logger, math, strconv...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `internal/js_ast/js_ast.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.968)
- **Top Global Matches:** file_cluster_15: 6.968, file_cluster_11: 7.088, file_cluster_16: 7.823
- **Magnitude:** 920.2 | **LOC:** 1860 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **3**; blast radius 12.109; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.0%), Debt Markers (formerly Tech Debt) (26.4%), Connectivity (formerly Api Exposure) (15.5%)
- **Documentation Coverage:** 89.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ExprToConstValue` **(Compute Cores)** (Impact: 20.2)
  * `EnsureValidIdentifier` **(Compute Cores)** (Impact: 19.6)
  * `ConstValueToExpr` **(Compute Cores)** (Impact: 15.0)
  * `HasSameFlagsAs` **(Compute Cores)** (Impact: 6.0)
  * `HasSameFlagsAs` **(Compute Cores)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 121`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 6`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 679`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.109
  * `Betweenness (structural):` 8.9e-05 | `Closeness (structural):` 0.122317
  * `Imports (Out-Degree: 2):` ast, logger, strconv
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `npm/esbuild-wasm/bin/esbuild` (JAVASCRIPT) | Magnitude: 61.68 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `scripts/deno-tests.js` (JAVASCRIPT) | Magnitude: 90.58 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Async & Concurrency (concurrency: 43), Variable Declarations (core_var_decl: 27)
- `scripts/decorator-tests.js` (JAVASCRIPT) | Magnitude: 3484.28 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5328), Structural Keywords (return/def/void/export) (structural_boundaries: 2486), Calls & Signatures With Arguments (args: 1870), Closures & Lambdas (closures: 1633)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `internal/helpers/joiner.go` (GO) | Magnitude: 55.2 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 10), Public / Exported Surface (api: 8)
- `internal/fs/iswin_other.go` (GO) | Magnitude: 2.18 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `scripts/dataurl-escapes.html` (HTML) | Magnitude: 56.1 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)
- `internal/js_ast/js_ast.go` (GO) | Magnitude: 920.2 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Public / Exported Surface (api: 679), Tab Indentation (indent_tabs: 678), Structural Keywords (return/def/void/export) (structural_boundaries: 315), Global State (globals: 149)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Makefile` (MAKEFILE) | Magnitude: 625.38 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 548), Short-Circuit Boolean Operators (short_circuit: 314), Function Declarations (func_start: 162), File & Network I/O (io: 123)
- `internal/compat/compat_test.go` (GO) | Magnitude: 17.76 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), State Mutation (state_mutation: 2)
- `internal/bundler_tests/bundler_loader_test.go` (GO) | Magnitude: 333.02 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1659), Structural Keywords (return/def/void/export) (structural_boundaries: 134), Calls & Signatures With Arguments (args: 85), Function Declarations (func_start: 85)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `scripts/decorator-tests.ts` (TYPESCRIPT) | Magnitude: 2613.28 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3647), Structural Keywords (return/def/void/export) (structural_boundaries: 2481), Calls & Signatures With Arguments (args: 1686), Closures & Lambdas (closures: 1423)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `Makefile` -> Churn: **62.31%** | Cog Load: 50.6375% | Debt: 80.5011%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `internal/js_parser/js_parser.go` -> **Evan Wallace** (100.0% isolated ownership) | Magnitude: 14670.0
- `internal/linker/linker.go` -> **Evan Wallace** (100.0% isolated ownership) | Magnitude: 4508.92
- `internal/js_printer/js_printer.go` -> **Evan Wallace** (100.0% isolated ownership) | Magnitude: 3777.18
- `scripts/js-api-tests.js` -> **Evan Wallace** (100.0% isolated ownership) | Magnitude: 3516.02
- `internal/bundler/bundler.go` -> **Evan Wallace** (100.0% isolated ownership) | Magnitude: 2658.26

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `internal/css_parser/css_parser.go` -> **Severity: 1.077** (Bridge: 0.0108 * Flux: 99.9997%)
- `pkg/api/api_impl.go` -> **Severity: 0.94** (Bridge: 0.0094 * Flux: 99.9953%)
- `internal/bundler_tests/bundler_test.go` -> **Severity: 0.873** (Bridge: 0.0087 * Flux: 100.0%)
- `internal/bundler/bundler.go` -> **Severity: 0.784** (Bridge: 0.0078 * Flux: 99.9999%)
- `internal/css_parser/css_decls.go` -> **Severity: 0.758** (Bridge: 0.0076 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `internal/logger/logger.go` -> **Severity: 16.464** (Embedded: 0.234 * Error Risk: 70.3615%)
- `internal/logger/msg_ids.go` -> **Severity: 10.282** (Embedded: 0.1402 * Error Risk: 73.3459%)
- `internal/ast/ast.go` -> **Severity: 9.344** (Embedded: 0.1638 * Error Risk: 57.0524%)
- `internal/helpers/utf.go` -> **Severity: 9.194** (Embedded: 0.1317 * Error Risk: 69.8082%)
- `internal/compat/compat.go` -> **Severity: 8.501** (Embedded: 0.1481 * Error Risk: 57.3944%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `internal/logger/logger.go` -> **Severity: 5582.829** (Blast Radius: 67.379 * Doc Risk: 82.8571%)
- `internal/logger/msg_ids.go` -> **Severity: 3974.869** (Blast Radius: 59.623 * Doc Risk: 66.6667%)
- `compat-table/src/index.ts` -> **Severity: 3111.6** (Blast Radius: 31.116 * Doc Risk: 100.0%)
- `internal/ast/ast.go` -> **Severity: 2341.752** (Blast Radius: 31.933 * Doc Risk: 73.3333%)
- `internal/helpers/bitset.go` -> **Severity: 2286.9** (Blast Radius: 22.869 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 727 literal sites + 10 sites through wrappers = 737
- **`panics_and_aborts`:** 487 literal sites + 22 sites through wrappers = 509

- `run` (function, debug_prints, primitive): 10 call sites in 1 files -- `scripts/test-yarnpnp.js`
- `__typeError` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `scripts/decorator-tests.js`
- `croak` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `scripts/terser-tests.js`
- `croak` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `scripts/uglify-tests.js`
- `log` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `scripts/terser-tests.js`
- `log` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `scripts/uglify-tests.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 16947 call pairs -- scoped 46.9%, unique 0.0%, ambiguous 3.4%, external 49.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| go | 10378 | 64.7% | 0.0% | 4.5% | 30.7% |
| javascript | 4612 | 14.9% | 0.0% | 1.4% | 83.7% |
| typescript | 1749 | 28.6% | 0.0% | 2.1% | 69.3% |
| html | 202 | 21.3% | 0.0% | 0.0% | 78.7% |
| shell | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 192 source files by call graph, 0 headers by include count, 130 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `internal/logger/logger.go` | 45 | 232 | 347 |
| `internal/helpers/utf.go` | 23 | 90 | 130 |
| `internal/ast/ast.go` | 20 (+6 possible) | 97 | 137 |
| `internal/css_ast/css_ast.go` | 15 (+2 possible) | 41 | 75 |
| `internal/bundler_tests/bundler_test.go` | 14 | 1066 | 1069 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| golang.org/x/sys | 3 | 3 | 0 |
| https: | 2 | 3 | 0 |
| ) | 1 | 1 | 0 |
| @mdn/browser-compat-data | 1 | 1 | 0 |
| @unicode/unicode-15.1.0 | 1 | 2 | 0 |
| @unicode/unicode-3.0.0 | 1 | 9 | 0 |
| async resolveKindURLToken( esbuild ) 
    let resolveKind = | 1 | 1 | 0 |
| aws-jwt-verify | 1 | 1 | 0 |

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
