# ARCHITECTURAL_BRIEF: typescript-eslint
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/typescript-eslint/typescript-eslint.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3131 analyzed artifact(s), 263113 LOC.
- **Load-bearing artifact:** `packages/ast-spec/src/ast-node-types.ts` -- 171 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/ast-spec/src/unions/Node.ts` -- pulls in 168 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/eslint-plugin/tests/rules/member-ordering.test.ts` at magnitude 31768.7 (structural weight, not risk).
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
| Total Artifacts | 8445 |
| Analyzed Artifacts (Scanned) | 3131 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5314 |
| Total LOC | 263113 |
| Volatility Index | 0.007 |
| % Scanned of codebase = | 37.1% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8275 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2279 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.9675 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 226 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 2604 | 256144 | 83.2% |
| MARKDOWN | 266 | 0 | 8.5% |
| JSON | 96 | 1823 | 3.1% |
| JAVASCRIPT | 44 | 1626 | 1.4% |
| CSS | 36 | 1668 | 1.1% |
| PLAINTEXT | 32 | 1 | 1.0% |
| YAML | 28 | 1736 | 0.9% |
| XML | 18 | 0 | 0.6% |
| HTML | 7 | 115 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3130 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 62%, Declarative / Non-Code 19%, Compute Cores Files 4%, Large Core Modules (3) 3%, Large Core Modules (2) 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2833 | 90.5% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 297 | 9.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5314*

**Composition by Extension & Reason:**
- `.shot`: 4641x Unsupported Format (.shot), 556x Excluded (Unsupported Extension: '.shot')
- `no_extension`: 28x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.ts`: 19x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (ignored directory: vendor), 1x Excluded (Machine-Generated Source Code Signature: 1814 LOC)
- `.snap`: 15x Excluded (Unsupported Extension: '.snap')
- `.png`: 11x Excluded (Explicitly Denied Extension: '.png')
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 6140 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2227 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 5587 LOC)
- `.jpg`: 8x Excluded (Explicitly Denied Extension: '.jpg')
- `.json`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: .vscode)
- `.mdx`: 1x Excluded (Saturation: Line 55 exceeds 500 chars), 1x Excluded (Saturation: Line 15 exceeds 500 chars), 1x Excluded (Saturation: Line 45 exceeds 500 chars)
- `.js`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: release)
- `.mts`: 2x Excluded (ignored directory: release)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.unknown`: 1x Excluded (Unsupported Extension: '.unknown')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 2.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 72.7 | 10.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 7.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.3 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 11.7 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 5.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.0 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 73.2 | 1.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 26.8 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 76.9 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 340 | 133 | 0 | `packages/typescript-estree/src/convert.ts` |
| cleanup | 40 | 11 | 0 | `packages/scope-manager/src/referencer/Referencer.ts` |
| guards | 2504 | 554 | 2 | `packages/eslint-plugin/tests/rules/array-type.test.ts` |
| danger | 577 | 270 | 0 | `packages/typescript-estree/src/check-syntax-errors.ts` |
| concurrency | 620 | 118 | 0 | `packages/typescript-estree/tests/lib/persistentParse.test.ts` |
| connectivity | 3642 | 1259 | 3 | `packages/utils/src/ts-eslint/Config.ts` |
| io | 168 | 35 | 0 | `packages/typescript-estree/tests/lib/semanticInfo.test.ts` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `packages/integration-tests/tools/pack-packages.ts` |
| time | 7 | 6 | 0 | `packages/typescript-estree/src/useProgramFromProjectService.ts` |
| serialization | 60 | 34 | 0 | `packages/website/src/components/hooks/useHashState.ts` |
| regex | 348 | 110 | 0 | `packages/eslint-plugin/tests/rules/prefer-optional-chain/prefer-optional-chain.test.ts` |
| events | 58 | 18 | 0 | `packages/website/src/components/editor/LoadedEditor.tsx` |
| tests | 3630 | 137 | 0 | `packages/scope-manager/tests/eslint-scope/es6-destructuring-assignments.test.ts` |
| docs | 4145 | 753 | 2 | `packages/eslint-plugin/tests/rules/no-deprecated.test.ts` |
| debt | 680 | 482 | 1 | `.github/workflows/release.yml` |
| mutation | 19961 | 1520 | 14 | `packages/eslint-plugin/tests/rules/member-ordering.test.ts` |
| dead_code | 498 | 340 | 1 | `packages/eslint-plugin/src/rules/strict-boolean-expressions.ts` |
| credential | 1 | 1 | 0 | `packages/website/docusaurus.config.mts` |
| threat | 57 | 2 | 0 | `packages/eslint-plugin/tests/rules/ban-ts-comment.test.ts` |
| ml_ai | 18 | 11 | 0 | `packages/eslint-plugin/src/rules/no-unused-vars.ts` |
| ui | 852 | 113 | 0 | `packages/website/src/components/Playground.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/typescript-estree/tests/lib/semanticInfo.test.ts` (Hits: 24)
- `packages/typescript-estree/tests/lib/persistentParse.test.ts` (Hits: 23)
- `packages/integration-tests/tools/pack-packages.ts` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **ast-node-types.ts** (`packages/ast-spec/src/ast-node-types.ts`) — 171 inbound connections
2. **BaseNode.ts** (`packages/ast-spec/src/base/BaseNode.ts`) — 155 inbound connections
3. **index.ts** (`packages/eslint-plugin/src/util/index.ts`) — 149 inbound connections
4. **index.ts** (`packages/scope-manager/src/variable/index.ts`) — 127 inbound connections
5. **base-config.ts** (`packages/scope-manager/src/lib/base-config.ts`) — 87 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Node.ts** (`packages/ast-spec/src/unions/Node.ts`) — 168 outbound dependencies
2. **index.ts** (`packages/eslint-plugin/src/rules/index.ts`) — 135 outbound dependencies
3. **index.ts** (`packages/scope-manager/src/lib/index.ts`) — 120 outbound dependencies
4. **index.ts** (`packages/ast-spec/src/index.ts`) — 49 outbound dependencies
5. **spec.ts** (`packages/ast-spec/src/type/spec.ts`) — 45 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `convertNode` **(Many-Argument Workhorses)** (@ `packages/typescript-estree/src/convert.ts`) -> Impact: **665.2** | LOC: 2185
  * *Intent:* /** * Converts a TypeScript node into an ESTree node. * The core of the conversion logic: * Identify and convert each relevant TypeScript SyntaxKind *...
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/no-unused-vars.ts`) -> Impact: **350.5** | LOC: 1052
- `checkSyntaxError` **(Many-Argument Workhorses)** (@ `packages/typescript-estree/src/check-syntax-errors.ts`) -> Impact: **340.9** | LOC: 618
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/no-misused-promises.ts`) -> Impact: **254.8** | LOC: 523
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/prefer-string-starts-ends-with.ts`) -> Impact: **245.7** | LOC: 654
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/no-unnecessary-condition.ts`) -> Impact: **242.8** | LOC: 699
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/consistent-type-imports.ts`) -> Impact: **238.5** | LOC: 855
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/no-shadow.ts`) -> Impact: **222.6** | LOC: 606
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/strict-boolean-expressions.ts`) -> Impact: **216.8** | LOC: 872
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/no-deprecated.ts`) -> Impact: **213.8** | LOC: 431

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/eslint-plugin/tests/rules` | 130 | 75961.5 | 0.38% | 0.0% |
| `packages/eslint-plugin/src/rules` | 135 | 21030.89 | 10.14% | 3.82% |
| `packages/eslint-plugin/tests/rules/member-ordering` | 5 | 8414.09 | 5.46% | 0.0% |
| `__monolith__` | 19 | 5226.18 | 0.83% | 0.49% |
| `packages/scope-manager/tests/eslint-scope` | 32 | 3380.63 | 1.02% | 0.0% |
| `packages/typescript-estree/src` | 20 | 2750.44 | 8.75% | 6.71% |
| `packages/type-utils/tests` | 12 | 2725.89 | 1.85% | 0.0% |
| `packages/eslint-plugin/src/util` | 46 | 1993.58 | 6.86% | 0.61% |
| `packages/scope-manager/src/lib` | 120 | 1873.12 | 0.0% | 0.0% |
| `packages/typescript-estree/tests/lib` | 18 | 1717.04 | 4.26% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/ast-spec/src/legacy-fixtures/types/fixtures/this-type-expanded/fixture.ts` -> **100.0%** Exposure
- `packages/ast-spec/src/legacy-fixtures/basics/fixtures/class-with-optional-computed-method/fixture.ts` -> **99.9999%** Exposure
- `packages/ast-spec/src/legacy-fixtures/basics/fixtures/interface-with-all-property-types/fixture.ts` -> **99.9983%** Exposure
- `packages/eslint-plugin/typings/typescript.d.ts` -> **99.9983%** Exposure
- `packages/type-utils/typings/typescript.d.ts` -> **99.9983%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/website-eslint/src/index.js` -> **100.0%** Exposure
- `packages/website-eslint/src/mock/assert.js` -> **100.0%** Exposure
- `packages/website-eslint/src/mock/path.js` -> **100.0%** Exposure
- `packages/ast-spec/tests/util/serializers/Node.ts` -> **100.0%** Exposure
- `packages/eslint-plugin/src/util/baseTypeUtils.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/eslint-plugin/typings/eslint-rules.d.ts` -> **9** Orphaned Functions | **19** Duplicates
- `packages/scope-manager/tests/types/reference-type.test.ts` -> **2** Orphaned Functions | **11** Duplicates
- `packages/scope-manager/tests/test-utils/custom-matchers/vitest-custom-matchers.d.ts` -> **10** Orphaned Functions | **0** Duplicates
- `packages/type-utils/tests/test-utils/custom-matchers/vitest-custom-matchers.d.ts` -> **9** Orphaned Functions | **0** Duplicates
- `packages/ast-spec/src/legacy-fixtures/types/fixtures/this-type-expanded/fixture.ts` -> **6** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/website/docusaurus.config.mts` -> **76.8824%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1775` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/eslint-plugin/tests/rules/member-ordering.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.578)
- **Top Global Matches:** file_cluster_2: 3.578, file_cluster_17: 5.33, file_cluster_15: 6.312
- **Magnitude:** 31768.7 | **LOC:** 5352 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (2.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 574`, Function Declarations `func_start: 569`, Class / Struct Declarations `class_start: 133`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` member-ordering, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/member-ordering/member-ordering-alphabetically-order.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.124)
- **Top Global Matches:** file_cluster_2: 3.124, file_cluster_17: 5.113, file_cluster_13: 6.119
- **Magnitude:** 6341.52 | **LOC:** 2735 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (5.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 69`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` member-ordering, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.npmrc` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/no-floating-promises.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.614)
- **Top Global Matches:** file_cluster_2: 3.614, file_cluster_17: 5.32, file_cluster_15: 6.386
- **Magnitude:** 4270.62 | **LOC:** 5619 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (2.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 845`, Function Declarations `func_start: 254`, Class / Struct Declarations `class_start: 56`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` no-floating-promises, RuleTester, node:path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/type-utils/tests/isTypeReadonly.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.791)
- **Top Global Matches:** file_cluster_10: 4.791, file_cluster_2: 6.951, file_cluster_17: 7.197
- **Magnitude:** 2510.7 | **LOC:** 441 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.6%), Complexity Load (formerly Cognitive Load) (3.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 65`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.js, utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/strict-boolean-expressions.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.276)
- **Top Global Matches:** file_cluster_2: 3.276, file_cluster_17: 5.213, file_cluster_15: 6.337
- **Magnitude:** 1850.48 | **LOC:** 4769 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 315`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` strict-boolean-expressions, RuleTester, rule-tester, node:path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/strict-void-return.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.549)
- **Top Global Matches:** file_cluster_2: 3.549, file_cluster_17: 5.219, file_cluster_15: 6.292
- **Magnitude:** 1672.03 | **LOC:** 2795 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 507`, Function Declarations `func_start: 261`, Class / Struct Declarations `class_start: 96`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` strict-void-return, RuleTester, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/member-ordering/member-ordering-alphabetically-case-insensitive-order.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.325)
- **Top Global Matches:** file_cluster_2: 2.325, file_cluster_17: 4.61, file_cluster_13: 5.69
- **Magnitude:** 1537.63 | **LOC:** 733 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` member-ordering, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/no-misused-promises.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.536)
- **Top Global Matches:** file_cluster_2: 3.536, file_cluster_17: 5.215, file_cluster_13: 6.291
- **Magnitude:** 1517.68 | **LOC:** 2664 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 399`, Function Declarations `func_start: 228`, Class / Struct Declarations `class_start: 141`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` no-misused-promises, RuleTester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/prefer-readonly.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.404)
- **Top Global Matches:** file_cluster_2: 3.404, file_cluster_17: 5.214, file_cluster_13: 6.331
- **Magnitude:** 1319.04 | **LOC:** 3493 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 220`, Function Declarations `func_start: 200`, Class / Struct Declarations `class_start: 255`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` prefer-readonly, RuleTester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/explicit-module-boundary-types.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.238)
- **Top Global Matches:** file_cluster_2: 3.238, file_cluster_17: 5.046, file_cluster_15: 6.121
- **Magnitude:** 1299.97 | **LOC:** 2199 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 306`, Function Declarations `func_start: 203`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` explicit-module-boundary-types, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/explicit-function-return-type.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.243)
- **Top Global Matches:** file_cluster_2: 3.243, file_cluster_17: 5.117, file_cluster_15: 6.199
- **Magnitude:** 1247.75 | **LOC:** 2108 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 282`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` explicit-function-return-type, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/typescript-estree/src/convert.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.053)
- **Top Global Matches:** file_cluster_4: 7.053, file_cluster_16: 10.391, file_cluster_12: 10.448
- **Magnitude:** 1200.74 | **LOC:** 3059 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 63.6%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 0.42; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (68.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.7%), Guard Balance (formerly Safety Score) (53.5%), Complexity Load (formerly Cognitive Load) (22.5%)
- **Documentation Coverage:** 47.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertNode` **(Many-Argument Workhorses)** (Impact: 665.2)
    * *Intent:* /** * Converts a TypeScript node into an ESTree node. * The core of the conversion logic: * Identify...
  * `deeplyCopy` **(Compute Cores)** (Impact: 35.4)
    * *Intent:* /** * For nodes that are copied directly from the TypeScript AST into * ESTree mostly as-is. The onl...
  * `fixExports` **(Many-Argument Workhorses)** (Impact: 24.7)
    * *Intent:* /** * Fixes the exports of the given ts.Node * @returns the ESTreeNode with fixed exports */
  * `convertChainExpression` **(Stateful Encapsulated Methods)** (Impact: 21.2)
  * `converter` **(Stateful Encapsulated Methods)** (Impact: 15.3)
    * *Intent:* /** * Converts a TypeScript node into an ESTree node. * @param node the child ts.Node * @param paren...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 376`, Structural Keywords (return/def/void/export) `structural_boundaries: 547`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 78`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.42
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.002875
  * `Imports (Out-Degree: 6):` check-syntax-errors, getModifiers, node-utils, parser-options, semantic-or-syntactic-errors, ts-estree, typescript
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/typescript-estree/tests/lib/getProjectConfigFiles.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.79)
- **Top Global Matches:** file_cluster_10: 3.79, file_cluster_2: 6.483, file_cluster_13: 6.91
- **Magnitude:** 1162.84 | **LOC:** 248 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (84.4%), Guard Balance (formerly Safety Score) (42.5%), Complexity Load (formerly Cognitive Load) (6.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 10`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 27`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` parseSettings, ExpiringCache, getProjectConfigFiles, getProjectConfigFiles.js, node:fs, node:path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/no-unnecessary-type-parameters.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.291)
- **Top Global Matches:** file_cluster_2: 3.291, file_cluster_17: 5.088, file_cluster_15: 6.165
- **Magnitude:** 1142.41 | **LOC:** 1907 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 281`, Function Declarations `func_start: 207`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` no-unnecessary-type-parameters, RuleTester, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/explicit-member-accessibility.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.04)
- **Top Global Matches:** file_cluster_2: 3.04, file_cluster_17: 4.693, file_cluster_13: 5.723
- **Magnitude:** 1116.6 | **LOC:** 2520 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 185`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 163`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` explicit-member-accessibility, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/scope-manager/tests/eslint-scope/es6-default-parameters.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.363)
- **Top Global Matches:** file_cluster_10: 4.363, file_cluster_2: 5.235, file_cluster_17: 6.033
- **Magnitude:** 1042.08 | **LOC:** 396 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (2.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 24`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 72`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` index.js, types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/return-await.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.109)
- **Top Global Matches:** file_cluster_2: 3.109, file_cluster_17: 5.002, file_cluster_15: 6.041
- **Magnitude:** 1007.21 | **LOC:** 1676 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 209`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` return-await, RuleTester, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/restrict-template-expressions.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.134)
- **Top Global Matches:** file_cluster_2: 2.134, file_cluster_17: 4.393, file_cluster_13: 5.504
- **Magnitude:** 950.51 | **LOC:** 771 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (2.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` restrict-template-expressions, RuleTester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/src/rules/no-unused-vars.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.032)
- **Top Global Matches:** file_cluster_4: 7.032, file_cluster_6: 8.475, file_cluster_15: 13.726
- **Magnitude:** 781.52 | **LOC:** 1470 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 0.519; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (62.4%), Guard Balance (formerly Safety Score) (51.9%), Debt Markers (formerly Tech Debt) (50.8%), Connectivity (formerly Api Exposure) (29.2%)
- **Documentation Coverage:** 77.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Many-Argument Workhorses)** (Impact: 350.5)
  * `collectUnusedVariables` **(I/O & Config Routines)** (Impact: 62.4)
  * `report` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `getImportFixer` **(Compute Cores)** (Impact: 31.1)
  * `markDeclarationChildAsUsed` **(Compute Cores)** (Impact: 29.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 243`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 26`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 18`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.519
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.00216
  * `Imports (Out-Degree: 5):` util, referenceContainsTypeQuery, scope-manager, utils
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/eslint-plugin/tests/rules/class-literal-property-style.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.904)
- **Top Global Matches:** file_cluster_2: 2.904, file_cluster_17: 4.807, file_cluster_13: 5.84
- **Magnitude:** 781.03 | **LOC:** 852 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (2.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 71`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` class-literal-property-style, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/no-explicit-any.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.04)
- **Top Global Matches:** file_cluster_2: 3.04, file_cluster_17: 5.044, file_cluster_13: 6.204
- **Magnitude:** 778.4 | **LOC:** 2087 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 64`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` no-explicit-any, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/unified-signatures.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.309)
- **Top Global Matches:** file_cluster_2: 3.309, file_cluster_17: 5.036, file_cluster_13: 6.147
- **Magnitude:** 769.91 | **LOC:** 1261 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 198`, Class / Struct Declarations `class_start: 41`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` unified-signatures, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/prefer-readonly-parameter-types.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.085)
- **Top Global Matches:** file_cluster_2: 3.085, file_cluster_17: 4.89, file_cluster_13: 5.994
- **Magnitude:** 758.24 | **LOC:** 1325 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (32.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 59`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` prefer-readonly-parameter-types, util, RuleTester, rule-tester, node:path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/eslint-plugin/tests/rules/no-confusing-void-expression.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.074)
- **Top Global Matches:** file_cluster_2: 3.074, file_cluster_17: 4.998, file_cluster_15: 6.059
- **Magnitude:** 751.48 | **LOC:** 1205 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.177; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 182`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.177
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` no-confusing-void-expression, RuleTester, rule-tester
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/website/src/components/TypeScriptOverlap/index.tsx` (TYPESCRIPT) | Magnitude: 10.12 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Defensive Checks (assert/try/guards) (safety: 3)
- `packages/type-utils/typings/typescript.d.ts` (TYPESCRIPT) | Magnitude: 0.33 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Documentation Blocks (doc: 6), Calls & Signatures With Arguments (args: 4)
- `packages/eslint-plugin/src/util/index.ts` (TYPESCRIPT) | Magnitude: 51.92 | Delta: **0.431** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 39), Public / Exported Surface (api: 36), Imports & Includes (import: 34), Space Indentation (indent_spaces: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tools/scripts/generate-configs.mts` (TYPESCRIPT) | Magnitude: 0.12 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 311), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Variable Declarations (core_var_decl: 31), Calls & Signatures With Arguments (args: 29)
- `packages/eslint-plugin/src/rules/no-invalid-this.ts` (TYPESCRIPT) | Magnitude: 35.42 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 8), State Mutation (state_mutation: 8)
- `packages/eslint-plugin-internal/src/rules/prefer-ast-types-enum.ts` (TYPESCRIPT) | Magnitude: 32.82 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 5)
- `packages/eslint-plugin/src/rules/consistent-type-definitions.ts` (TYPESCRIPT) | Magnitude: 57.08 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 10), Calls & Signatures With Arguments (args: 9)
- `packages/eslint-plugin/tests/util/getWrappingFixer.test.ts` (TYPESCRIPT) | Magnitude: 16.66 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 305), Calls & Signatures With Arguments (args: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Function Declarations (func_start: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/scope-manager/tests/fixtures/functions/arrow/default-params/readable-ref-nested.ts` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Function Declarations (func_start: 2), Variable Declarations (core_var_decl: 2)
- `packages/eslint-plugin/tests/fixtures/deprecated.ts` (TYPESCRIPT) | Magnitude: 0.03 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Documentation Blocks (doc: 13), Space Indentation (indent_spaces: 11), Calls & Signatures With Arguments (args: 10)
- `packages/integration-tests/tools/pack-packages.ts` (TYPESCRIPT) | Magnitude: 0.07 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Async & Concurrency (concurrency: 31), Variable Declarations (core_var_decl: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/website/tools/typedoc-plugin-no-inherit-fork.mjs` (JAVASCRIPT) | Magnitude: 0.07 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 13), Branches & Conditionals (branch: 11)
- `packages/website/src/components/linter/createParser.ts` (TYPESCRIPT) | Magnitude: 87.82 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 18), Calls & Signatures With Arguments (args: 12)
- `packages/type-utils/tests/test-utils/custom-matchers/vitest-custom-matchers.d.ts` (TYPESCRIPT) | Magnitude: 1.68 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 12), Calls & Signatures With Arguments (args: 9)
- `packages/eslint-plugin/src/util/hasOverloadSignatures.ts` (TYPESCRIPT) | Magnitude: 27.62 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Short-Circuit Boolean Operators (short_circuit: 7), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/ast-spec/src/element/MethodDefinition/fixtures/_error_/duplicated-accessibility-modifiers/fixture.ts` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `packages/ast-spec/src/declaration/ExportDefaultDeclaration/fixtures/function/fixture.ts` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `packages/scope-manager/tests/fixtures/export/default1.ts` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `packages/parser/tests/fixtures/basics/identifiers-double-underscore.src.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `packages/ast-spec/src/legacy-fixtures/errorRecovery/fixtures/_error_/decorator-on-variable/fixture.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 1), TODO / Stub Markers (planned_debt: 1), Variable Declarations (core_var_decl: 1), snake_case Names (design_snake_case: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/website/plugins/generated-rule-docs/insertions/insertRuleOptions.ts` (TYPESCRIPT) | Magnitude: 46.9 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 11)
- `packages/type-utils/src/discriminateAnyType.ts` (TYPESCRIPT) | Magnitude: 30.06 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 7), Imports & Includes (import: 3)
- `packages/scope-manager/tests/test-utils/custom-matchers/custom-matchers.ts` (TYPESCRIPT) | Magnitude: 112.9 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 203), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Branches & Conditionals (branch: 26), Calls & Signatures With Arguments (args: 20)
- `packages/type-utils/src/isSymbolFromDefaultLibrary.ts` (TYPESCRIPT) | Magnitude: 10.94 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Variable Declarations (core_var_decl: 2)
- `packages/scope-manager/src/referencer/ExportVisitor.ts` (TYPESCRIPT) | Magnitude: 31.54 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 9), Commented-Out Code (dead_code: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/ast-spec/src/base/FunctionBase.ts` (TYPESCRIPT) | Magnitude: 17.36 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Documentation Blocks (doc: 9), Space Indentation (indent_spaces: 9), Imports & Includes (import: 7)
- `packages/ast-spec/src/expression/ArrowFunctionExpression/spec.ts` (TYPESCRIPT) | Magnitude: 17.36 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 9), Imports & Includes (import: 7), Class / Struct Declarations (class_start: 1)
- `packages/scope-manager/src/lib/base-config.ts` (TYPESCRIPT) | Magnitude: 18.3 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 3), Public / Exported Surface (api: 3)
- `packages/ast-spec/src/legacy-fixtures/types/fixtures/mapped-readonly-minus/fixture.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), TODO / Stub Markers (planned_debt: 1), Immutability (const/readonly/final) (immutability_locks: 1)
- `packages/ast-spec/src/legacy-fixtures/types/fixtures/mapped-readonly-plus/fixture.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), TODO / Stub Markers (planned_debt: 1), Immutability (const/readonly/final) (immutability_locks: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/ast-spec/src/unions/ClassElement.ts` (TYPESCRIPT) | Magnitude: 16.34 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 8), Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 1)
- `packages/scope-manager/src/lib/es2017.ts` (TYPESCRIPT) | Magnitude: 16.44 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 11), Imports & Includes (import: 9), Public / Exported Surface (api: 1)
- `packages/scope-manager/src/lib/es2024.ts` (TYPESCRIPT) | Magnitude: 16.44 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 11), Imports & Includes (import: 9), Public / Exported Surface (api: 1)
- `packages/project-service/src/getParsedConfigFileFromTSServer.ts` (TYPESCRIPT) | Magnitude: 8.98 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `packages/ast-spec/src/element/Property/spec.ts` (TYPESCRIPT) | Magnitude: 18.68 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Space Indentation (indent_spaces: 19), Imports & Includes (import: 7), Class / Struct Declarations (class_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/eslint-plugin/src/rules/naming-convention.ts` (TYPESCRIPT) | Magnitude: 508.94 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 591), Structural Keywords (return/def/void/export) (structural_boundaries: 115), Variable Declarations (core_var_decl: 71), snake_case Names (design_snake_case: 65)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages/eslint-plugin-internal/src/rules/prefer-tsutils-methods.ts` (TYPESCRIPT) | Magnitude: 114.86 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/scope-manager/tests/test-utils/serializers/ScopeBase.ts` (TYPESCRIPT) | Magnitude: 16.32 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3), Imports & Includes (import: 2)
- `packages/eslint-plugin/src/rules/prefer-ts-expect-error.ts` (TYPESCRIPT) | Magnitude: 31.56 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 8), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `packages/eslint-plugin/src/rules/prefer-nullish-coalescing.ts` (TYPESCRIPT) | Magnitude: 548.62 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 771), Structural Keywords (return/def/void/export) (structural_boundaries: 151), Branches & Conditionals (branch: 102), Short-Circuit Boolean Operators (short_circuit: 65)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/eslint-plugin-internal/src/rules/no-poorly-typed-ts-props.ts` (TYPESCRIPT) | Magnitude: 21.14 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 9), Variable Declarations (core_var_decl: 7)
- `packages/eslint-plugin/src/rules/no-array-constructor.ts` (TYPESCRIPT) | Magnitude: 46.32 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 6), Short-Circuit Boolean Operators (short_circuit: 5)
- `packages/rule-tester/src/utils/SourceCodeFixer.ts` (TYPESCRIPT) | Magnitude: 75.22 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 14), State Mutation (state_mutation: 11)
- `packages/eslint-plugin/src/rules/no-non-null-assertion.ts` (TYPESCRIPT) | Magnitude: 70.44 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 10), Calls & Signatures With Arguments (args: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/type-utils/tests/isTypeReadonly.test.ts` -> **Tamashoo** (100.0% isolated ownership) | Magnitude: 2510.7
- `packages/eslint-plugin/tests/rules/prefer-readonly.test.ts` -> **Newton Yuan** (100.0% isolated ownership) | Magnitude: 1319.04
- `packages/eslint-plugin/tests/rules/no-unused-private-class-members.test.ts` -> **Yuya Yoshioka** (100.0% isolated ownership) | Magnitude: 691.85
- `packages/eslint-plugin/src/rules/no-misused-promises.ts` -> **mdm317** (100.0% isolated ownership) | Magnitude: 668.76
- `packages/eslint-plugin/tests/rules/naming-convention/naming-convention.test.ts` -> **Josh Goldberg ✨** (100.0% isolated ownership) | Magnitude: 642.99

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/scope-manager/src/variable/ImplicitLibVariable.ts` -> **Severity: 0.03** (Bridge: 0.0003 * Flux: 98.2014%)
- `packages/scope-manager/src/analyze.ts` -> **Severity: 0.029** (Bridge: 0.0006 * Flux: 48.8237%)
- `packages/eslint-plugin/src/util/collectUnusedVariables.ts` -> **Severity: 0.018** (Bridge: 0.0002 * Flux: 100.0%)
- `packages/scope-manager/src/referencer/Referencer.ts` -> **Severity: 0.014** (Bridge: 0.0007 * Flux: 21.6041%)
- `packages/ast-spec/tests/util/serializers/Node.ts` -> **Severity: 0.01** (Bridge: 0.0001 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/eslint-plugin/src/util/collectUnusedVariables.ts` -> **Severity: 2.51** (Embedded: 0.0447 * Error Risk: 56.1734%)
- `packages/eslint-plugin/src/util/getFunctionHeadLoc.ts` -> **Severity: 2.509** (Embedded: 0.0402 * Error Risk: 62.3363%)
- `packages/eslint-plugin/src/util/getThisExpression.ts` -> **Severity: 2.241** (Embedded: 0.0399 * Error Risk: 56.1121%)
- `packages/eslint-plugin/src/util/misc.ts` -> **Severity: 2.203** (Embedded: 0.0437 * Error Risk: 50.3813%)
- `packages/eslint-plugin/src/util/getWrappingFixer.ts` -> **Severity: 2.139** (Embedded: 0.0402 * Error Risk: 53.1798%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/scope-manager/src/ID.ts` -> **Severity: 400.9** (Blast Radius: 4.009 * Doc Risk: 100.0%)
- `packages/eslint-plugin/src/util/astUtils.ts` -> **Severity: 351.955** (Blast Radius: 7.919 * Doc Risk: 44.4444%)
- `packages/scope-manager/src/ScopeManager.ts` -> **Severity: 328.382** (Blast Radius: 4.021 * Doc Risk: 81.6667%)
- `packages/eslint-plugin/tests/RuleTester.ts` -> **Severity: 260.75** (Blast Radius: 5.215 * Doc Risk: 50.0%)
- `packages/eslint-plugin/tests/rules/naming-convention/cases/createTestCases.ts` -> **Severity: 258.3** (Blast Radius: 2.583 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 231 literal sites + 6 sites through wrappers = 237

- `throwMissingLegacyESLintError` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/utils/src/ts-eslint/eslint/LegacyESLint.ts`
- `alignErrorPath` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/typescript-estree/tests/lib/parse.test.ts`
- `diagnosticReporter` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/typescript-estree/src/create-program/getWatchProgramsForProjects.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 10636 call pairs -- scoped 29.4%, unique 0.0%, ambiguous 14.7%, external 56.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 10520 | 29.4% | 0.0% | 14.8% | 55.8% |
| javascript | 108 | 25.0% | 0.0% | 5.6% | 69.4% |
| html | 8 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 905 source files by call graph, 0 headers by include count, 2226 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/utils/src/eslint-utils/RuleCreator.ts` | 147 | 0 | 0 |
| `packages/utils/src/eslint-utils/getParserServices.ts` | 62 | 62 | 3 |
| `packages/rule-tester/src/noFormat.ts` | 50 | 2 | 0 |
| `packages/utils/src/eslint-utils/nullThrows.ts` | 49 | 74 | 61 |
| `packages/eslint-plugin/src/util/misc.ts` | 39 | 48 | 34 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @typescript-eslint/utils | 280 | 330 | 0 |
| @typescript-eslint/rule-tester | 133 | 133 | 0 |
| @typescript-eslint/types | 92 | 92 | 0 |
| ts-api-utils | 71 | 71 | 0 |
| mod | 45 | 45 | 0 |
| @typescript-eslint/typescript-estree | 33 | 33 | 0 |
| vitest | 29 | 29 | 0 |
| @typescript-eslint/scope-manager | 25 | 25 | 0 |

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
