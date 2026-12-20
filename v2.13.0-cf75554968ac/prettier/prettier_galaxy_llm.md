# ARCHITECTURAL_BRIEF: prettier
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/prettier/prettier.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 7116 analyzed artifact(s), 135960 LOC.
- **Load-bearing artifact:** `src/document/index.js` -- 112 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `website/data/users.yml` -- pulls in 81 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/language-js/parentheses/needs-parentheses.js` at magnitude 823.62 (structural weight, not risk).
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
| Total Artifacts | 9196 |
| Analyzed Artifacts (Scanned) | 7116 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2080 |
| Total LOC | 135960 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 77.4% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6666 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0237 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.6949 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 154 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 4826 | 108045 | 67.8% |
| TYPESCRIPT | 672 | 9648 | 9.4% |
| HTML | 417 | 6254 | 5.9% |
| MARKDOWN | 416 | 0 | 5.8% |
| CSS | 294 | 8389 | 4.1% |
| YAML | 291 | 2497 | 4.1% |
| JSON | 96 | 1069 | 1.3% |
| XML | 59 | 40 | 0.8% |
| PLAINTEXT | 44 | 0 | 0.6% |
| SHELL | 1 | 18 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 7102 |
| utf-8 | bom | 14 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 67%, Declarative / Non-Code 15%, State Mutators Files 4%, Callbacks & Closures Files 4%, Compute Cores Files 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 6616 | 93.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 460 | 6.5% |
| Static: Minified & Vendor Opaque Mass | 40 | 0.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2080*

**Composition by Extension & Reason:**
- `.snap`: 1436x Excluded (Unsupported Extension: '.snap'), 5x Excluded (ignored directory: classes), 2x Unsupported Format (.snap)
- `.js`: 52x Excluded (ignored directory: build), 41x Excluded (ignored directory: classes), 25x Excluded (ignored directory: release)
- `.yml`: 94x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.png`: 75x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 56x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 13x Unsupported Format (.undeterminable), 1x Excluded (ignored directory: .hg)
- `.graphql`: 68x Excluded (Unsupported Extension: '.graphql')
- `.md`: 24x Excluded (ignored directory: docs), 1x Excluded (ignored directory: build), 1x Excluded (ignored directory: release)
- `.json`: 10x Excluded (ignored directory: node_modules), 2x Excluded (ignored directory: .vscode), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.foo`: 9x Excluded (Unsupported Extension: '.foo'), 5x Unsupported Format (.foo)
- `.css`: 1x Excluded (Saturation: Line 2 exceeds 500 chars), 1x Excluded (Saturation: Line 85 exceeds 500 chars), 1x Zero-Density Threshold (LOC: 52, Signals: 0)
- `.mjs`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mjml`: 9x Excluded (Unsupported Extension: '.mjml')
- `.scss`: 1x Zero-Density Threshold (LOC: 168, Signals: 0), 1x Zero-Density Threshold (LOC: 117, Signals: 0), 1x Zero-Density Threshold (LOC: 97, Signals: 0)
- `.lock`: 3x Excluded (Unsupported Extension: '.lock'), 2x Unsupported Format (.lock), 1x Excluded (ignored directory: release)
- `.unknown`: 6x Excluded (Unsupported Extension: '.unknown')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.5 | 11.5 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 4.4 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 3.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.3 | 0.7 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 52.5 | 2.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 23.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 96.7 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 224 | 102 | 0 | `tests/format/flow/flow-repo/core_tests/boolean.js` |
| cleanup | 67 | 43 | 0 | `tests/format/flow/flow-repo/try/init.js` |
| guards | 2453 | 555 | 0 | `tests/format/css/atrule/supports.css` |
| danger | 2116 | 591 | 0 | `tests/format/flow/flow-repo/type-printer/types.js` |
| concurrency | 2192 | 411 | 0 | `tests/integration/__tests__/cache.js` |
| connectivity | 3686 | 1530 | 1 | `tests/format/flow/flow-repo/type-printer/types.js` |
| io | 744 | 177 | 0 | `tests/format/angular/angular/real-world.component.html` |
| crypto | 3 | 3 | 0 | `tests/config/install-prettier.js` |
| ipc | 34 | 12 | 0 | `tests/format/js/module-blocks/quote-props/worker.js` |
| time | 37 | 15 | 0 | `tests/format/flow/flow-repo/date/date.js` |
| serialization | 91 | 51 | 0 | `tests/unit/whitespace-utilities.js` |
| regex | 786 | 226 | 0 | `tests/integration/__tests__/cache.js` |
| events | 428 | 85 | 0 | `tests/format/vue/event-binding/assignment.vue` |
| tests | 1307 | 201 | 0 | `tests/integration/__tests__/public-utilities.js` |
| docs | 1672 | 661 | 0 | `tests/format/flow/flow-repo/logical/logical.js` |
| debt | 1044 | 394 | 0 | `tests/format/js/function/dangling-comments.js` |
| mutation | 17280 | 2753 | 6 | `website/playground/Playground.jsx` |
| dead_code | 1851 | 762 | 1 | `tests/format/flow/flow-repo/logical/logical.js` |
| credential | 7 | 7 | 0 | `tests/format/json/json/pass1.json` |
| threat | 16 | 5 | 0 | `tests/integration/__tests__/public-utilities.js` |
| ml_ai | 179 | 20 | 0 | `tests/format/css/parens/parens.css` |
| ui | 2454 | 323 | 0 | `tests/format/flow/flow-repo/type-printer/types.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/format/angular/angular/real-world.component.html` (Hits: 130)
- `tests/integration/__tests__/cache.js` (Hits: 34)
- `tests/integration/__tests__/patterns-dirs.js` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.js** (`src/document/index.js`) — 112 inbound connections
2. **group.js** (`src/document/builders/group.js`) — 73 inbound connections
3. **indent.js** (`src/document/builders/indent.js`) — 65 inbound connections
4. **node-types.js** (`src/language-js/utilities/node-types.js`) — 55 inbound connections
5. **index.js** (`src/document/utilities/index.js`) — 39 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **users.yml** (`website/data/users.yml`) — 81 outbound dependencies
2. **estree.js** (`src/language-js/print/estree.js`) — 39 outbound dependencies
3. **flow.js** (`src/language-js/print/flow.js`) — 38 outbound dependencies
4. **typescript.js** (`src/language-js/print/typescript.js`) — 34 outbound dependencies
5. **production-plugins.js** (`src/main/plugins/builtin-plugins/production-plugins.js`) — 28 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `needsParentheses` **(Many-Argument Workhorses)** (@ `src/language-js/parentheses/needs-parentheses.js`) -> Impact: **756.0** | LOC: 848
  * *Intent:* /** */ /** */
- `genericPrint` **(Many-Argument Workhorses)** (@ `src/language-css/printer-postcss.js`) -> Impact: **392.4** | LOC: 529
- `printCommaSeparatedValueGroup` **(Many-Argument Workhorses)** (@ `src/language-css/print/comma-separated-value-group.js`) -> Impact: **388.6** | LOC: 493
  * *Intent:* /** */ /** */
- `printFlow` **(Many-Argument Workhorses)** (@ `src/language-js/print/flow.js`) -> Impact: **317.6** | LOC: 315
- `printEstree` **(Many-Argument Workhorses)** (@ `src/language-js/print/estree.js`) -> Impact: **281.2** | LOC: 258
  * *Intent:* /** */ /** */
- `printMdast` **(Many-Argument Workhorses)** (@ `src/language-markdown/print/mdast.js`) -> Impact: **222.8** | LOC: 336
- `print` **(Many-Argument Workhorses)** (@ `src/language-handlebars/printer-glimmer.js`) -> Impact: **213.2** | LOC: 385
  * *Intent:* // https://github.com/glimmerjs/glimmer-vm/blob/master/packages/%40glimmer/syntax/lib/generation/print.ts
- `printTernary` **(Many-Argument Workhorses)** (@ `src/language-js/print/ternary.js`) -> Impact: **208.3** | LOC: 276
  * *Intent:* /** * The following is the shared logic for * ternary operators, namely ConditionalExpression, * ConditionalTypeAnnotation and TSConditionalType */
- `tokenizeHtmlText` **(Many-Argument Workhorses)** (@ `src/language-markdown/parse/micromark/micromark-extension-html-text.js`) -> Impact: **204.1** | LOC: 762
  * *Intent:* /** * Context. */
- `genericPrint` **(Many-Argument Workhorses)** (@ `src/language-graphql/printer-graphql.js`) -> Impact: **194.7** | LOC: 413

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/language-js/print` | 73 | 6645.66 | 19.29% | 1.17% |
| `tests/integration/__tests__` | 75 | 2120.28 | 3.11% | 0.0% |
| `src/language-markdown/print` | 12 | 1461.44 | 16.07% | 5.93% |
| `src/main` | 17 | 1413.88 | 40.65% | 2.18% |
| `tests/format/yaml/spec` | 99 | 1265.98 | 0.05% | 0.0% |
| `src/language-css` | 10 | 1077.02 | 21.34% | 2.49% |
| `src/language-js/parentheses` | 4 | 1059.88 | 24.8% | 4.53% |
| `src/language-js/utilities` | 61 | 1051.22 | 8.15% | 3.61% |
| `website/playground` | 17 | 963.22 | 12.54% | 2.51% |
| `src/cli` | 17 | 883.24 | 22.83% | 0.5% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `website/playground/sidebar/options.jsx` -> **99.9955%** Exposure
- `src/document/public.d.ts` -> **99.9818%** Exposure
- `website/playground/sidebar/inputs.jsx` -> **99.9768%** Exposure
- `src/standalone.d.ts` -> **99.593%** Exposure
- `src/index.d.ts` -> **99.5461%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benchmarks/string-buffer-compress.js` -> **100.0%** Exposure
- `src/common/ast-path.js` -> **100.0%** Exposure
- `src/common/get-file-info.js` -> **100.0%** Exposure
- `src/config/editorconfig/editorconfig-to-prettier.js` -> **100.0%** Exposure
- `src/config/editorconfig/index.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/format/flow/flow-repo/logical/logical.js` -> **65** Orphaned Functions | **0** Duplicates
- `src/index.d.ts` -> **44** Orphaned Functions | **2** Duplicates
- `tests/format/js/function/dangling-comments.js` -> **1** Orphaned Functions | **39** Duplicates
- `tests/format/flow/flow-repo/binding/rebinding.js` -> **33** Orphaned Functions | **4** Duplicates
- `tests/format/flow/flow-repo/dictionary/dictionary.js` -> **31** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `website/docusaurus.config.js` -> **96.6735%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `12` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1181` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/language-js/parentheses/needs-parentheses.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.028)
- **Top Global Matches:** file_cluster_3: 7.028, file_cluster_8: 20.604, file_cluster_6: 33.43
- **Magnitude:** 823.62 | **LOC:** 1000 | **CtrlFlow:** 52.1% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **13**; blast radius 0.238; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Complexity Load (formerly Cognitive Load) (46.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.8%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `needsParentheses` **(Many-Argument Workhorses)** (Impact: 756.0)
    * *Intent:* /** */ /** */
  * `isFollowedByRightBracket` **(Compute Cores)** (Impact: 24.2)
    * *Intent:* /** */
  * `isPathInForStatementInitializer` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* /** */
  * `endsWithRightBracket` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 254`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.238
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.002533
  * `Imports (Out-Degree: 14):` comments.js, create-type-check-function.js, function-parameters.js, get-precedence.js, is-bitwise-operator.js, is-nullish-coalescing.js, is-object-property.js, node-types.js...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `tests/format/flow/flow-repo/type_param_variance2/libs/Promise.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.115)
- **Top Global Matches:** file_cluster_14: 9.115, file_cluster_7: 9.815, file_cluster_5: 13.003
- **Magnitude:** 663.6 | **LOC:** 48 | **CtrlFlow:** 66.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (6.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`
* *Architecture:* Async & Concurrency `concurrency: 18`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/language-js/print/jsx.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.141)
- **Top Global Matches:** file_cluster_6: 7.141, file_cluster_8: 10.271, file_cluster_4: 14.779
- **Magnitude:** 626.06 | **LOC:** 856 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Complexity Load (formerly Cognitive Load) (35.8%)
- **Documentation Coverage:** 88.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printJsxElementInternal` **(Many-Argument Workhorses)** (Impact: 151.7)
    * *Intent:* // This is both to break children before attributes, // and to ensure that when children break, thei...
  * `printJsxChildren` **(Many-Argument Workhorses)** (Impact: 65.1)
    * *Intent:* // JSX Children are strange, mostly for two reasons: // 1. JSX reads newlines into string values, in...
  * `printJsx` **(Compute Cores)** (Impact: 40.1)
  * `printJsxExpressionContainer` **(Compute Cores)** (Impact: 35.6)
  * `printJsxOpeningElement` **(Many-Argument Workhorses)** (Impact: 31.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 39`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.001069
  * `Imports (Out-Degree: 19):` index.js, print.js, get-preferred-quote.js, unexpected-node-error.js, needs-parentheses.js, comments.js, create-type-check-function.js, get-raw.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/format/typescript/_errors_/modifiers/format.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.499)
- **Top Global Matches:** file_cluster_10: 4.499, file_cluster_2: 6.047, file_cluster_17: 6.915
- **Magnitude:** 572.2 | **LOC:** 157 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.118; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (7.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (6.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` outdent
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/language-handlebars/printer-glimmer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.796)
- **Top Global Matches:** file_cluster_15: 6.796, file_cluster_4: 8.28, file_cluster_10: 8.425
- **Magnitude:** 511.86 | **LOC:** 858 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.193; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.9%), Complexity Load (formerly Cognitive Load) (55.7%)
- **Documentation Coverage:** 94.8718% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `print` **(Many-Argument Workhorses)** (Impact: 213.2)
    * *Intent:* // https://github.com/glimmerjs/glimmer-vm/blob/master/packages/%40glimmer/syntax/lib/generation/pri...
  * `isElseIfBlock` **(Callbacks & Closures)** (Impact: 13.1)
  * `isPathExpressionPartNeedBrackets` **(Callbacks & Closures)** (Impact: 12.8)
  * `printInverse` **(Compute Cores)** (Impact: 8.9)
  * `printOpenBlock` **(Compute Cores)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.193
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.001251
  * `Imports (Out-Degree: 17):` index.js, get-preferred-quote.js, html-whitespace.js, is-non-empty-array.js, unexpected-node-error.js, embed.js, get-visitor-keys.js, loc.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-css/print/comma-separated-value-group.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.834)
- **Top Global Matches:** file_cluster_3: 6.834, file_cluster_8: 21.097, file_cluster_6: 33.999
- **Magnitude:** 499.12 | **LOC:** 568 | **CtrlFlow:** 46.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.3%), Guard Balance (formerly Safety Score) (57.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printCommaSeparatedValueGroup` **(Many-Argument Workhorses)** (Impact: 388.6)
    * *Intent:* /** */ /** */
  * `isPossibleFontSize` **(Defensive Guards)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00108
  * `Imports (Out-Degree: 8):` index.js, loc.js, index.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-html/utilities/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.246)
- **Top Global Matches:** file_cluster_4: 6.246, file_cluster_6: 10.138, file_cluster_15: 11.033
- **Magnitude:** 454.88 | **LOC:** 655 | **CtrlFlow:** 35.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **6**; blast radius 0.884; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.8%), Connectivity (formerly Api Exposure) (18.9%), Mutation Surface (formerly State Flux) (18.2%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isLeadingSpaceSensitiveNode` **(Compute Cores)** (Impact: 42.6)
  * `isTrailingSpaceSensitiveNode` **(Compute Cores)** (Impact: 36.7)
  * `getNodeCssStyleDisplay` **(Defensive Guards)** (Impact: 33.2)
  * `shouldPreserveContent` **(Compute Cores)** (Impact: 24.4)
  * `inferParserByTypeAttribute` **(Compute Cores)** (Impact: 24.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 52`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.884
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.002125
  * `Imports (Out-Degree: 9):` index.js, index.js, html-whitespace.js, infer-parser.js, constants.evaluate.js, is-unknown-namespace.js
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `src/language-markdown/parse/micromark/micromark-extension-html-text.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.337)
- **Top Global Matches:** file_cluster_15: 6.337, file_cluster_4: 7.133, file_cluster_12: 7.707
- **Magnitude:** 432.08 | **LOC:** 813 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.158; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.8%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 6.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tokenizeHtmlText` **(Many-Argument Workhorses)** (Impact: 204.1)
    * *Intent:* /** * Context. */
  * `tagOpenAttributeValueBefore` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* /** * Before unquoted, double quoted, or single quoted attribute value, allowing * whitespace. * * `...
  * `tagOpenAttributeValueUnquoted` **(Compute Cores)** (Impact: 15.3)
    * *Intent:* /** * In unquoted attribute value. * * ```markdown * > | a <b c=d> e * ^ * ``` * */
  * `tagOpenBetween` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* /** * In opening tag, after tag name. * * ```markdown * > | a <b> c * ^ * ``` * */
  * `tagOpen` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /** * After `<x`, in opening tag name. * * ```markdown * > | a <b> c * ^ * ``` * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.158
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000844
  * `Imports (Out-Degree: 0):` micromark-factory-space, micromark-util-character, micromark-util-symbol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-js/comments/handle-comments.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.141)
- **Top Global Matches:** file_cluster_4: 6.141, file_cluster_6: 10.632, file_cluster_9: 10.757
- **Magnitude:** 425.9 | **LOC:** 1088 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 93.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 0.134; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.5%), Guard Balance (formerly Safety Score) (46.4%), Mutation Surface (formerly State Flux) (22.9%)
- **Documentation Coverage:** 78.3784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleLastFunctionParameterComments` **(Defensive Guards)** (Impact: 42.1)
  * `handleClassComments` **(Compute Cores)** (Impact: 31.0)
  * `handleMethodNameComments` **(Compute Cores)** (Impact: 28.3)
  * `handleCommentInEmptyParens` **(Compute Cores)** (Impact: 23.2)
  * `handleConditionalExpressionComments` **(Compute Cores)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 10`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.001218
  * `Imports (Out-Degree: 24):` utilities.js, get-next-non-space-non-comment-character-index.js, get-next-non-space-non-comment-character.js, has-newline-in-range.js, has-newline.js, is-non-empty-array.js, index.js, call-arguments.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/document/printer/printer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.689)
- **Top Global Matches:** file_cluster_3: 15.689, file_cluster_1: 33.395, file_cluster_8: 37.035
- **Magnitude:** 422.6 | **LOC:** 578 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 0.989; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.6%), Complexity Load (formerly Cognitive Load) (41.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printDocToString` **(Many-Argument Workhorses)** (Impact: 139.4)
    * *Intent:* */
  * `fits` **(Many-Argument Workhorses)** (Impact: 103.7)
    * *Intent:* /** */
  * `printGroup` **(I/O & Config Routines)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 52`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.989
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.011622
  * `Imports (Out-Degree: 10):` end-of-line.js, get-string-width.js, index.js, index.js, invalid-doc-error.js, indent.js, print-result.js, trim-indentation.js
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/language-css/printer-postcss.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.559)
- **Top Global Matches:** file_cluster_1: 4.559, file_cluster_3: 48.144, file_cluster_8: 70.018
- **Magnitude:** 414.02 | **LOC:** 603 | **CtrlFlow:** 34.5% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.174; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.7%), Complexity Load (formerly Cognitive Load) (19.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `genericPrint` **(Many-Argument Workhorses)** (Impact: 392.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.174
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.001251
  * `Imports (Out-Degree: 21):` index.js, is-non-empty-array.js, print-string.js, unexpected-node-error.js, embed.js, get-visitor-keys.js, loc.js, index.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-markdown/print/preprocess.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.347)
- **Top Global Matches:** file_cluster_4: 7.347, file_cluster_9: 8.481, file_cluster_15: 9.14
- **Magnitude:** 394.92 | **LOC:** 603 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.138; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.7%), Debt Markers (formerly Tech Debt) (49.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `splitTextIntoSentences` **(Compute Cores)** (Impact: 34.8)
  * `markAlignedList` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `markAlignedListLegacy` **(Many-Argument Workhorses)** (Impact: 27.9)
  * `getBracketContent` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `preprocess` **(Compute Cores)** (Impact: 18.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 40`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001049
  * `Imports (Out-Degree: 2):` html-whitespace.js, utilities.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-markdown/print/mdast.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.465)
- **Top Global Matches:** file_cluster_4: 6.465, file_cluster_9: 10.368, file_cluster_15: 10.439
- **Magnitude:** 391.42 | **LOC:** 560 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 57.1%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 0.176; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.0%), Complexity Load (formerly Cognitive Load) (37.2%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printMdast` **(Many-Argument Workhorses)** (Impact: 222.8)
  * `printRoot` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `printTitle` **(Compute Cores)** (Impact: 15.1)
  * `processor` **(Compute Cores)** (Impact: 9.8)
  * `printIgnoreComment` **(Defensive Guards)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.176
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.000932
  * `Imports (Out-Degree: 21):` index.js, get-max-continuous-count.js, get-min-not-present-continuous-count.js, get-preferred-quote.js, unexpected-node-error.js, loc.js, utilities.js, children.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/main/core.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.649)
- **Top Global Matches:** file_cluster_6: 6.649, file_cluster_4: 8.264, file_cluster_15: 15.413
- **Magnitude:** 378.84 | **LOC:** 432 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 0.301; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `coreFormat` **(Many-Argument Workhorses)** (Impact: 59.8)
  * `formatWithCursor` **(Compute Cores)** (Impact: 29.9)
  * `formatRange` **(Many-Argument Workhorses)** (Impact: 20.5)
  * `ensureIndexInText` **(Defensive Guards)** (Impact: 10.6)
  * `normalizeInputAndOptions` **(Compute Cores)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 36 instances
* *Async & Concurrency (weighted view):* 96
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.301
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.002339
  * `Imports (Out-Degree: 13):` end-of-line.js, constants.js, index.js, get-alignment-size.js, ast-to-doc.js, get-cursor-node.js, massage-ast.js, normalize-format-options.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/cli/format.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.241)
- **Top Global Matches:** file_cluster_6: 8.241, file_cluster_8: 10.48, file_cluster_4: 15.603
- **Magnitude:** 356.6 | **LOC:** 507 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.127; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.2%), Complexity Load (formerly Cognitive Load) (82.5%), Guard Balance (formerly Safety Score) (51.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `formatFiles` **(Compute Cores)** (Impact: 92.3)
  * `format` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `handleError` **(Many-Argument Workhorses)** (Impact: 36.6)
  * `formatStdin` **(Defensive Guards)** (Impact: 12.2)
  * `listDifferent` **(Defensive Guards)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 20 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 78
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.127
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00014
  * `Imports (Out-Degree: 10):` index.js, expand-patterns.js, find-cache-file.js, format-results-cache.js, mockable.js, get-options-for-file.js, prettier-internal.js, utilities.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-css/parser-postcss.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.004)
- **Top Global Matches:** file_cluster_6: 7.004, file_cluster_8: 12.411, file_cluster_4: 13.382
- **Magnitude:** 333.9 | **LOC:** 453 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 0.174; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseNestedCSS` **(Many-Argument Workhorses)** (Impact: 152.9)
  * `parseWithParser` **(Many-Argument Workhorses)** (Impact: 8.1)
  * `parseLess` **(Callbacks & Closures)** (Impact: 2.2)
  * `parseCss` **(Parameter Forwarders)** (Impact: 1.9)
  * `parseScss` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 55`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.174
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.001251
  * `Imports (Out-Degree: 13):` parser-create-error.js, index.js, is-object.js, replace-non-line-breaks-with-space.js, loc.js, parse-media-query.js, parse-selector.js, parse-value.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-js/print/flow.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.289)
- **Top Global Matches:** file_cluster_1: 6.289, file_cluster_3: 48.344, file_cluster_8: 70.156
- **Magnitude:** 331.38 | **LOC:** 378 | **CtrlFlow:** 39.5% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **38**; blast radius 0.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (47.9%), Complexity Load (formerly Cognitive Load) (21.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printFlow` **(Many-Argument Workhorses)** (Impact: 317.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.001069
  * `Imports (Out-Degree: 39):` assert, index.js, print-number.js, print-string.js, get-raw.js, is-flow-keyword-type.js, is-method.js, array-type.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `website/static/worker.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.518)
- **Top Global Matches:** file_cluster_4: 7.518, file_cluster_12: 9.613, file_cluster_15: 9.894
- **Magnitude:** 326.86 | **LOC:** 337 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.118; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleFormatMessage` **(Defensive Guards)** (Impact: 29.0)
    * *Intent:* /** */
  * `stringifyError` **(Compute Cores)** (Impact: 8.1)
  * `formatCode` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* /** */
  * `createPlugin` **(Callbacks & Closures)** (Impact: 6.8)
    * *Intent:* // Similar to `createParsersAndPrinters` in `src/plugins/builtin-plugins-proxy.js`
  * `serializeAst` **(Type Conversions)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 163
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 27`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 38`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.118
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` prettier-plugin-doc-explorer.mjs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/language-html/print-preprocess.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.283)
- **Top Global Matches:** file_cluster_6: 7.283, file_cluster_4: 9.534, file_cluster_9: 15.596
- **Magnitude:** 320.1 | **LOC:** 411 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.125; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%), Complexity Load (formerly Cognitive Load) (60.9%)
- **Documentation Coverage:** 78.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extractWhitespaces` **(Compute Cores)** (Impact: 36.6)
    * *Intent:* /** * - add `hasLeadingSpaces` field * - add `hasTrailingSpaces` field * - add `hasDanglingSpaces` f...
  * `mergeSimpleElementIntoText` **(Defensive Guards)** (Impact: 24.8)
  * `isSimpleElement` **(Defensive Guards)** (Impact: 19.1)
  * `extractInterpolation` **(Compute Cores)** (Impact: 18.7)
  * `mergeNodeIntoText` **(Many-Argument Workhorses)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 52`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001049
  * `Imports (Out-Degree: 2):` html-whitespace.js, index.js, angular-html-parser
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-js/print/assignment.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.659)
- **Top Global Matches:** file_cluster_4: 6.659, file_cluster_6: 8.969, file_cluster_9: 12.769
- **Magnitude:** 318.34 | **LOC:** 469 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 0.238; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.0%), Mutation Surface (formerly State Flux) (44.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.5%)
- **Documentation Coverage:** 79.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chooseLayout` **(Many-Argument Workhorses)** (Impact: 77.9)
  * `shouldBreakAfterOperator` **(Many-Argument Workhorses)** (Impact: 61.5)
  * `printAssignment` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* /** */
  * `isPoorlyBreakableMemberOrCallChain` **(Many-Argument Workhorses)** (Impact: 26.7)
    * *Intent:* /** * A chain with no calls at all or whose calls are all without arguments or with lone short argum...
  * `isCallExpressionWithComplexTypeArguments` **(Compute Cores)** (Impact: 16.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.238
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.001329
  * `Imports (Out-Degree: 16):` index.js, get-string-width.js, is-non-empty-array.js, call-arguments.js, has-leading-own-line-comment.js, is-lone-short-argument.js, is-object-property.js, node-types.js...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/document/utilities/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.19)
- **Top Global Matches:** file_cluster_6: 6.19, file_cluster_4: 10.957, file_cluster_8: 14.57
- **Magnitude:** 315.08 | **LOC:** 426 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **6**; blast radius 2.169; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Complexity Load (formerly Cognitive Load) (33.9%)
- **Documentation Coverage:** 86.9565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cleanDocFn` **(Compute Cores)** (Impact: 57.7)
  * `mapDoc` **(Compute Cores)** (Impact: 41.7)
    * *Intent:* /** */
  * `process` **(Compute Cores)** (Impact: 30.6)
  * `stripTrailingHardlineFromDoc` **(Compute Cores)** (Impact: 27.6)
  * `isEmptyDoc` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 17`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.169
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.013941
  * `Imports (Out-Degree: 6):` index.js, assert-doc.js, get-doc-type.js, invalid-doc-error.js, traverse-doc.js, trim-newlines
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `src/language-js/print/member-chain.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.604)
- **Top Global Matches:** file_cluster_6: 8.604, file_cluster_8: 10.905, file_cluster_4: 15.67
- **Magnitude:** 302.72 | **LOC:** 420 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.0%), Guard Balance (formerly Safety Score) (60.8%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printMemberChain` **(Many-Argument Workhorses)** (Impact: 174.2)
    * *Intent:* */
  * `rec` **(I/O & Config Routines)** (Impact: 19.9)
  * `shouldNotWrap` **(Defensive Guards)** (Impact: 15.2)
  * `shouldInsertEmptyLineAfter` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* // Here we try to retain one typed empty line after each call expression or // the first group wheth...
  * `lastGroupWillBreakAndOtherCallsHaveFunctionArguments` **(Callbacks & Closures)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.125
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.001193
  * `Imports (Out-Degree: 23):` index.js, print.js, get-next-non-space-non-comment-character-index.js, is-next-line-empty.js, index.js, needs-parentheses.js, comments.js, is-long-curried-call-expression.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-js/print/estree.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.091)
- **Top Global Matches:** file_cluster_1: 7.091, file_cluster_3: 48.456, file_cluster_8: 70.233
- **Magnitude:** 298.22 | **LOC:** 345 | **CtrlFlow:** 39.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **39**; blast radius 0.124; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (32.3%), Mutation Surface (formerly State Flux) (23.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printEstree` **(Many-Argument Workhorses)** (Impact: 281.2)
    * *Intent:* /** */ /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` 3.6e-05 | `Closeness (structural):` 0.001069
  * `Imports (Out-Degree: 42):` index.js, print.js, unexpected-node-error.js, comments.js, is-meaningful-empty-statement.js, is-method.js, node-types.js, array.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-yaml/printer-yaml.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.858)
- **Top Global Matches:** file_cluster_8: 6.858, file_cluster_6: 17.201, file_cluster_3: 20.199
- **Magnitude:** 290.98 | **LOC:** 428 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.2; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%), Complexity Load (formerly Cognitive Load) (30.6%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printNode` **(Many-Argument Workhorses)** (Impact: 125.8)
  * `genericPrint` **(Many-Argument Workhorses)** (Impact: 61.1)
  * `shouldPrintDocumentEndMarker` **(Compute Cores)** (Impact: 8.8)
  * `shouldPrintDocumentHeadEndMarker` **(I/O & Config Routines)** (Impact: 6.9)
  * `shouldPrintDocumentBody` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.2
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.001409
  * `Imports (Out-Degree: 19):` index.js, is-previous-line-empty.js, unexpected-node-error.js, embed.js, get-visitor-keys.js, loc.js, index.js, pragma.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/language-js/print/binaryish.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.004)
- **Top Global Matches:** file_cluster_8: 11.004, file_cluster_3: 13.338, file_cluster_6: 23.56
- **Magnitude:** 290.04 | **LOC:** 397 | **CtrlFlow:** 35.9% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.148; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.4%), Complexity Load (formerly Cognitive Load) (38.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `printBinaryishExpression` **(Many-Argument Workhorses)** (Impact: 115.2)
    * *Intent:* */
  * `printBinaryishExpressions` **(Many-Argument Workhorses)** (Impact: 106.2)
    * *Intent:* // For binary expressions to be consistent, we need to group // subsequent operators with the same p...
  * `shouldInlineLogicalExpression` **(Compute Cores)** (Impact: 10.8)
  * `isVueFilterSequenceExpression` **(Callbacks & Closures)** (Impact: 9.2)
  * `isBitwiseOrExpression` **(Callbacks & Closures)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.001375
  * `Imports (Out-Degree: 16):` index.js, print.js, comments.js, has-leading-own-line-comment.js, is-boolean-type-coercion.js, is-object-property.js, is-type-cast-comment.js, node-types.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tests/format/typescript/optional-variance/basic.ts` (TYPESCRIPT) | Magnitude: 16.0 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 31), Space Indentation (indent_spaces: 18), Generics & Type Parameters (generics: 12), Calls & Signatures With Arguments (args: 5)
- `tests/format/typescript/optional-variance/with-jsx.tsx` (TYPESCRIPT) | Magnitude: 16.0 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 31), Space Indentation (indent_spaces: 18), Generics & Type Parameters (generics: 12), Calls & Signatures With Arguments (args: 5)
- `tests/format/typescript/multiparser-css/issue-6259.ts` (TYPESCRIPT) | Magnitude: 1.94 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/integration/__tests__/plugin-default-options.js` (JAVASCRIPT) | Magnitude: 15.8 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Test Assertions (test: 2)
- `tests/format/flow/flow-repo/refinements/bool.js` (JAVASCRIPT) | Magnitude: 19.06 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Branches & Conditionals (branch: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 5)
- `tests/format/js/functional-composition/pipe-function-calls-with-comments.js` (JAVASCRIPT) | Magnitude: 18.76 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Async & Concurrency (concurrency: 2)
- `tests/format/js/functional-composition/pipe-function-calls.js` (JAVASCRIPT) | Magnitude: 18.76 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Async & Concurrency (concurrency: 2)
- `tests/format/css/stylefmt-repo/nested-2/nested-2.css` (CSS) | Magnitude: 0.76 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Closures & Lambdas (closures: 2), Class / Struct Declarations (class_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/format/flow/flow-repo/new_react/state3.js` (JAVASCRIPT) | Magnitude: 3.88 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 3), Calls & Signatures With Arguments (args: 2)
- `tests/format/flow/flow-repo/more_react/App.react.js` (JAVASCRIPT) | Magnitude: 10.3 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `tests/format/flow/flow-repo/new_react/props5.js` (JAVASCRIPT) | Magnitude: 3.24 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Variable Declarations (core_var_decl: 2), Calls & Signatures With Arguments (args: 1)
- `tests/format/flow/flow-repo/arith/Arith.js` (JAVASCRIPT) | Magnitude: 30.88 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 9), Branches & Conditionals (branch: 8)
- `src/common/ast-path.js` (JAVASCRIPT) | Magnitude: 167.96 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Calls & Signatures With Arguments (args: 29), Function Declarations (func_start: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/format/css/attribute/spaces.css` (CSS) | Magnitude: 0.87 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10), Branches & Conditionals (branch: 8), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 8)
- `website/static/playground-redirect.html` (HTML) | Magnitude: 64.63 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `src/index.js` (JAVASCRIPT) | Magnitude: 47.66 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Imports & Includes (import: 22), Async & Concurrency (concurrency: 9)
- `src/language-js/parse/typescript.js` (JAVASCRIPT) | Magnitude: 32.24 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 13), Calls & Signatures With Arguments (args: 11)
- `tests/format/flow/flow-repo/union_new/test2.js` (JAVASCRIPT) | Magnitude: 10.68 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 11), Variable Declarations (core_var_decl: 10), UPPER_CASE Names (design_upper_case: 10), Short Names (design_short_vars: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/format/html/multiparser/css/html-with-css-style.html` (HTML) | Magnitude: 0.02 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Function Declarations (func_start: 1), Decorators, Annotations & Attributes (decorators: 1)
- `tests/format/flow/flow-repo/destructuring/refinement_non_termination.js` (JAVASCRIPT) | Magnitude: 4.54 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Class / Struct Declarations (class_start: 3), Space Indentation (indent_spaces: 2), Branches & Conditionals (branch: 1)
- `tests/format/html/multiparser/js/html-with-js-script.html` (HTML) | Magnitude: 0.02 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2)
- `tests/format/flow/flow-repo/import_type/import_type.js` (JAVASCRIPT) | Magnitude: 1.7 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 11), PascalCase Names (design_pascal_case: 7)
- `tests/format/typescript/conformance/types/ambient/ambientDeclarations.ts` (TYPESCRIPT) | Magnitude: 1.3 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Class / Struct Declarations (class_start: 3), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `tests/format/flow/flow-repo/function/function.js` (JAVASCRIPT) | Magnitude: 22.32 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 10), Calls & Signatures With Arguments (args: 9)
- `tests/format/flow-repo/ambient_declarations/component_namespace.js` (JAVASCRIPT) | Magnitude: 13.6 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `tests/format/flow/conditional-types/conditional-types.js` (JAVASCRIPT) | Magnitude: 10.32 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 27), Variable Declarations (core_var_decl: 12), PascalCase Names (design_pascal_case: 10)
- `src/language-js/utilities/is-flow-object-type-property-a-function.js` (JAVASCRIPT) | Magnitude: 11.74 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Short-Circuit Boolean Operators (short_circuit: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)
- `tests/format/flow/flow-repo/react_modules/es6class-types-callsite.js` (JAVASCRIPT) | Magnitude: 4.9 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), UI Components (ui_framework: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/format/typescript/class/parameter-properties.ts` (TYPESCRIPT) | Magnitude: 7.46 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Private Scope (private/static/_name) (encapsulation: 4), Calls & Signatures With Arguments (args: 3)
- `tests/format/flow/flow-repo/union_new/test11.js` (JAVASCRIPT) | Magnitude: 4.62 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 3), PascalCase Names (design_pascal_case: 3), Branches & Conditionals (branch: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `tests/format/flow/flow-repo/unreachable/unreachable.js` (JAVASCRIPT) | Magnitude: 7.42 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `src/utilities/print-number.js` (JAVASCRIPT) | Magnitude: 5.1 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Regex & String Matching (regex_execution: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2)
- `tests/config/browser-prettier/utilities.js` (JAVASCRIPT) | Magnitude: 132.92 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Calls & Signatures With Arguments (args: 22), Branches & Conditionals (branch: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `tests/format/typescript/optional-method/optional-method.ts` (TYPESCRIPT) | Magnitude: 4.26 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Branches & Conditionals (branch: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Function Declarations (func_start: 2)
- `tests/format/typescript/conformance/classes/classDeclarations/classAbstractKeyword/classAbstractMixedWithModifiers.ts` (TYPESCRIPT) | Magnitude: 12.12 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Function Declarations (func_start: 9), Space Indentation (indent_spaces: 9), Unreferenced Definitions (unreferenced_by_name: 7), Private Scope (private/static/_name) (encapsulation: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tests/format/js/comments/trailing-jsdocs.js` (JAVASCRIPT) | Magnitude: 13.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 4), Immutability (const/readonly/final) (immutability_locks: 4), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 1)
- `tests/format/typescript/mapped-type/issue-11098.ts` (TYPESCRIPT) | Magnitude: 15.64 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 10), PascalCase Names (design_pascal_case: 10)
- `.github/workflows/mark-issue-duplicate.yml` (YAML) | Magnitude: 15.36 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Calls & Signatures With Arguments (args: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1)
- `tests/format/flow/flow-repo/import_typeof/import_typeof.js` (JAVASCRIPT) | Magnitude: 15.68 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 18), Imports & Includes (import: 14), PascalCase Names (design_pascal_case: 10)
- `src/language-js/parse/index.js` (JAVASCRIPT) | Magnitude: 23.68 | Delta: **0.157** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9), Imports & Includes (import: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/format/handlebars/style-tag/with-lang-attribute-3.hbs` (HTML) | Magnitude: 12.08 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1), Decorators, Annotations & Attributes (decorators: 1)
- `.github/workflows/lock.yml` (YAML) | Magnitude: 16.38 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Calls & Signatures With Arguments (args: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Event Channels (emit/subscribe/poll) (events: 2)
- `tests/format/typescript/no-semi/no-semi.ts` (TYPESCRIPT) | Magnitude: 13.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Class / Struct Declarations (class_start: 1), Immutability (const/readonly/final) (immutability_locks: 1)
- `tests/format/flow/as-satisfies-expression/export_default_as.js` (JAVASCRIPT) | Magnitude: 2.12 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `tests/format/typescript/as/export_default_as.ts` (TYPESCRIPT) | Magnitude: 2.12 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/format/typescript/conformance/classes/classDeclarations/classHeritageSpecification/classIsSubtypeOfBaseType.ts` (TYPESCRIPT) | Magnitude: 13.12 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Class / Struct Declarations (class_start: 2), Space Indentation (indent_spaces: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/main/comments/attach.js` (JAVASCRIPT) | Magnitude: 249.3 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 266), Branches & Conditionals (branch: 66), Variable Declarations (core_var_decl: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/format/flow/flow-repo/try/init.js` (JAVASCRIPT) | Magnitude: 30.38 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Defensive Checks (assert/try/guards) (safety: 27), Calls & Signatures With Arguments (args: 15)
- `tests/format/typescript/conformance/classes/constructorDeclarations/constructorParameters/constructorOverloadsWithOptionalParameters.ts` (TYPESCRIPT) | Magnitude: 12.84 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `tests/format/flow/flow-repo/declare_class/declare_class.js` (JAVASCRIPT) | Magnitude: 16.22 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2), State Mutation (state_mutation: 1)
- `tests/format/jsx/comments/eslint-disable.js` (JAVASCRIPT) | Magnitude: 1.8 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Closures & Lambdas (closures: 2), Space Indentation (indent_spaces: 2)
- `src/utilities/public.js` (JAVASCRIPT) | Magnitude: 59.74 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Branches & Conditionals (branch: 19), Public / Exported Surface (api: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/language-js/print/template-literal.js` (JAVASCRIPT) | Magnitude: 167.68 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 36), Branches & Conditionals (branch: 25)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests/format/flow/flow-repo/type_param_variance2/libs/Promise.js` -> **fisker Cheung** (100.0% isolated ownership) | Magnitude: 663.6
- `src/language-js/print/jsx.js` -> **fisker Cheung** (100.0% isolated ownership) | Magnitude: 626.06
- `tests/format/typescript/_errors_/modifiers/format.test.js` -> **fisker Cheung** (100.0% isolated ownership) | Magnitude: 572.2
- `src/language-handlebars/printer-glimmer.js` -> **fisker Cheung** (100.0% isolated ownership) | Magnitude: 511.86
- `src/language-html/utilities/index.js` -> **fisker Cheung** (100.0% isolated ownership) | Magnitude: 454.88

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/index.js` -> **Severity: 0.006** (Bridge: 0.0003 * Flux: 20.783%)
- `src/language-js/print/index.js` -> **Severity: 0.003** (Bridge: 0.0001 * Flux: 27.4596%)
- `scripts/utilities/generate-schema.js` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 95.3635%)
- `src/cli/options/get-context-options.js` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 76.5323%)
- `src/cli/utilities.js` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 78.4538%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/document/utilities/index.js` -> **Severity: 0.79** (Embedded: 0.0139 * Error Risk: 56.7004%)
- `src/document/printer/printer.js` -> **Severity: 0.774** (Embedded: 0.0116 * Error Risk: 66.6019%)
- `src/document/builders/join.js` -> **Severity: 0.658** (Embedded: 0.0117 * Error Risk: 56.1121%)
- `src/document/builders/align.js` -> **Severity: 0.652** (Embedded: 0.0116 * Error Risk: 56.2528%)
- `src/document/utilities/traverse-doc.js` -> **Severity: 0.648** (Embedded: 0.0102 * Error Risk: 63.5891%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/utilities/noop.js` -> **Severity: 525.6** (Blast Radius: 5.256 * Doc Risk: 100.0%)
- `tests/config/get-prettier.js` -> **Severity: 268.7** (Blast Radius: 2.687 * Doc Risk: 100.0%)
- `tests/config/format-test/utilities.js` -> **Severity: 248.3** (Blast Radius: 2.483 * Doc Risk: 100.0%)
- `src/document/utilities/index.js` -> **Severity: 188.609** (Blast Radius: 2.169 * Doc Risk: 86.9565%)
- `tests/format/js/assignment/issue-2482-2.js` -> **Severity: 186.7** (Blast Radius: 1.867 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 298 literal sites + 5 sites through wrappers = 303
- **`panics_and_aborts`:** 285 literal sites + 1 sites through wrappers = 286

- `bar` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests/format/typescript/arrow/arrow_regression.ts`
- `print` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests/format/flow/flow-repo/union_new/issue-1462-i.js`
- `print` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests/format/flow/flow-repo/union_new/issue-1462-ii.js`
- `qux` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests/format/flow/flow-repo/try/return.js`
- `qux` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/format/flow/flow-repo/try/return.js`
- `showErrorMessage` (function, debug_prints, primitive): 1 call sites in 1 files -- `scripts/lint-changelog.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 13871 call pairs -- scoped 28.7%, unique 0.0%, ambiguous 26.0%, external 45.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 13232 | 29.4% | 0.0% | 26.1% | 44.5% |
| typescript | 545 | 16.5% | 0.0% | 29.0% | 54.5% |
| html | 87 | 3.4% | 0.0% | 1.1% | 95.4% |
| shell | 7 | 14.3% | 0.0% | 0.0% | 85.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1817 source files by call graph, 0 headers by include count, 5299 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/utilities/whitespace-utilities.js` | 84 (+30 possible) | 83 | 80 |
| `src/document/builders/group.js` | 78 | 97 | 62 |
| `src/common/ast-path.js` | 58 (+261 possible) | 60 | 70 |
| `src/document/utilities/index.js` | 39 | 39 | 74 |
| `src/language-js/utilities/comments.js` | 39 | 62 | 113 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| outdent | 44 | 44 | 0 |
| #universal | 16 | 16 | 0 |
| esm-utils | 14 | 14 | 0 |
| foo.json | 11 | 11 | 0 |
| linguist-languages | 8 | 8 | 0 |
| mod | 7 | 7 | 0 |
| url-or-path | 7 | 7 | 0 |
| fast-glob | 5 | 5 | 0 |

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
