# ARCHITECTURAL_BRIEF: TypeScript
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/microsoft/TypeScript.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 50736 analyzed artifact(s), 2372912 LOC.
- **Load-bearing artifact:** `tests/cases/fourslash/fourslash.ts` -- 6485 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/testRunner/tests.ts` -- pulls in 233 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/compiler/checker.ts` at magnitude 59416.44 (structural weight, not risk).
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
| Total Artifacts | 81366 |
| Analyzed Artifacts (Scanned) | 50736 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 30630 |
| Total LOC | 2372912 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 62.4% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5791 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3038 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1644 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 164 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 20788 | 646411 | 41.0% |
| JAVASCRIPT | 17509 | 1588253 | 34.5% |
| PLAINTEXT | 9953 | 11 | 19.6% |
| JSON | 2423 | 136337 | 4.8% |
| MARKDOWN | 32 | 0 | 0.1% |
| YAML | 29 | 1896 | 0.1% |
| SHELL | 2 | 4 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 49791 |
| utf-8 | bom | 940 |
| utf-16-le | bom | 5 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 52%, Declarative / Non-Code 20%, State Mutators Files 11%, Interface Declarations Files 6%, Callbacks & Closures Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 40751 | 80.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 9984 | 19.7% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 30630*

**Composition by Extension & Reason:**
- `.symbols`: 14016x Excluded (Unsupported Extension: '.symbols')
- `.types`: 14016x Excluded (Unsupported Extension: '.types')
- `.map`: 665x Unresolved Ambiguity (No Retainable Structure), 105x Excluded (Saturation: Line 3 exceeds 500 chars), 85x Excluded (Saturation: Line 2 exceeds 500 chars)
- `.js`: 85x Excluded (Saturation: Line 94 exceeds 500 chars), 79x Excluded (Saturation: Line 95 exceeds 500 chars), 78x Excluded (Saturation: Line 89 exceeds 500 chars)
- `.baseline`: 459x Excluded (Unsupported Extension: '.baseline')
- `.ts`: 225x Excluded: Neighborhood Micro-Mass Limit Exceeded, 10x Excluded (ignored directory: node_modules), 5x Excluded (Saturation: Line 6 exceeds 500 chars)
- `.md`: 72x Excluded (Lexical Monotony: High structural repetition detected in 2354 LOC), 4x Excluded (Lexical Monotony: High structural repetition detected in 2216 LOC)
- `.txt`: 2x Excluded (Lexical Monotony: High structural repetition detected in 3072 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2255 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 3415 LOC)
- `.diff`: 24x Excluded (Unsupported Extension: '.diff')
- `.json`: 5x Excluded (ignored directory: node_modules), 4x Excluded (ignored directory: .vscode), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lcl`: 13x Unsupported Format (.lcl)
- `.mjs`: 6x Excluded (ignored directory: build)
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.jsonc`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Monolithic Amalgamation: 583721 LOC exceeds the 150000 LOC backstop)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 3.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.6 | 20.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 0.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.3 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 32.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5982 | 694 | 0 | `src/compiler/checker.ts` |
| cleanup | 1226 | 384 | 0 | `src/lib/dom.generated.d.ts` |
| guards | 29274 | 2646 | 0 | `src/lib/dom.generated.d.ts` |
| danger | 34774 | 7863 | 1 | `src/lib/dom.generated.d.ts` |
| concurrency | 20481 | 2114 | 0 | `src/lib/dom.generated.d.ts` |
| connectivity | 99893 | 10963 | 3 | `tests/baselines/reference/manyConstExports(target=es2015).js` |
| io | 1706 | 369 | 0 | `tests/baselines/reference/instantiationExpressions.js` |
| crypto | 2 | 1 | 0 | `src/compiler/sys.ts` |
| ipc | 105 | 18 | 0 | `src/lib/webworker.generated.d.ts` |
| time | 400 | 136 | 0 | `tests/baselines/reference/temporal.js` |
| serialization | 224 | 89 | 0 | `src/harness/fourslashImpl.ts` |
| regex | 1294 | 392 | 0 | `src/compiler/utilities.ts` |
| events | 1194 | 129 | 0 | `src/lib/dom.generated.d.ts` |
| tests | 3668 | 592 | 0 | `src/testRunner/unittests/evaluation/esDecorators.ts` |
| docs | 33175 | 3039 | 0 | `src/lib/dom.generated.d.ts` |
| debt | 35974 | 4900 | 0 | `src/lib/dom.generated.d.ts` |
| mutation | 346185 | 22946 | 11 | `tests/baselines/reference/largeControlFlowGraph.js` |
| dead_code | 18634 | 6376 | 1 | `tests/baselines/reference/api/typescript.d.ts` |
| credential | 21 | 14 | 0 | `tests/baselines/reference/fixSignatureCaching.js` |
| threat | 43 | 26 | 0 | `src/compiler/utilities.ts` |
| ml_ai | 957 | 218 | 0 | `src/compiler/checker.ts` |
| ui | 6936 | 1151 | 0 | `tests/baselines/reference/resolvingClassDeclarationWhenInBaseTypeResolution.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/baselines/reference/instantiationExpressions.js` (Hits: 50)
- `src/testRunner/unittests/tscWatch/programUpdates.ts` (Hits: 44)
- `src/harness/vfsUtil.ts` (Hits: 43)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **fourslash.ts** (`tests/cases/fourslash/fourslash.ts`) — 6485 inbound connections
2. **core.ts** (`src/compiler/core.ts`) — 228 inbound connections
3. **utilities.ts** (`src/compiler/utilities.ts`) — 197 inbound connections
4. **ts.ts** (`src/testRunner/_namespaces/ts.ts`) — 192 inbound connections
5. **virtualFileSystemWithWatch.ts** (`src/testRunner/unittests/helpers/virtualFileSystemWithWatch.ts`) — 164 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **tests.ts** (`src/testRunner/tests.ts`) — 233 outbound dependencies
2. **ts.ts** (`src/compiler/_namespaces/ts.ts`) — 75 outbound dependencies
3. **ts.codefix.ts** (`src/services/_namespaces/ts.codefix.ts`) — 74 outbound dependencies
4. **ramdaToolsNoInfinite2.js** (`tests/baselines/reference/ramdaToolsNoInfinite2.js`) — 51 outbound dependencies
5. **ramdaToolsNoInfinite2.ts** (`tests/cases/compiler/ramdaToolsNoInfinite2.ts`) — 51 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `checkTypeRelatedTo` **(Many-Argument Workhorses)** (@ `src/compiler/checker.ts`) -> Impact: **2872.5** | LOC: 2521
  * *Intent:* /** * Checks if 'source' is related to 'target' (e.g.: is a assignable to). * @param source The left-hand-side of the relation. * @param target The ri...
- `createScanner` **(Many-Argument Workhorses)** (@ `src/compiler/scanner.ts`) -> Impact: **2696.1** | LOC: 3011
  * *Intent:* // Creates a scanner over a (possibly unspecified) range of a piece of text.
- `createProgram` **(Many-Argument Workhorses)** (@ `src/compiler/program.ts`) -> Impact: **2451.7** | LOC: 3327
- `getCompletionData` **(Many-Argument Workhorses)** (@ `src/services/completions.ts`) -> Impact: **2369.5** | LOC: 2019
- `createPrinter` **(Many-Argument Workhorses)** (@ `src/compiler/emitter.ts`) -> Impact: **2335.9** | LOC: 5115
- `createNodeFactory` **(Many-Argument Workhorses)** (@ `src/compiler/factory/nodeFactory.ts`) -> Impact: **2125.7** | LOC: 6695
  * *Intent:* /** * Creates a `NodeFactory` that can be used to create and update a syntax tree. * @param flags Flags that control factory behavior. * @param baseFa...
- `createNodeBuilder` **(Compute Cores)** (@ `src/compiler/checker.ts`) -> Impact: **1875.9** | LOC: 4858
- `getFlowTypeOfReference` **(Many-Argument Workhorses)** (@ `src/compiler/checker.ts`) -> Impact: **1248.9** | LOC: 1218
- `transformES2015` **(Many-Argument Workhorses)** (@ `src/compiler/transformers/es2015.ts`) -> Impact: **1206.1** | LOC: 4578
  * *Intent:* /** @internal */
- `createBinder` **(Compute Cores)** (@ `src/compiler/binder.ts`) -> Impact: **1110.9** | LOC: 3278

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/baselines/reference` | 24256 | 448935.25 | 3.57% | 0.0% |
| `src/compiler` | 39 | 134234.23 | 36.51% | 14.32% |
| `tests/cases/fourslash` | 6242 | 90775.34 | 0.04% | 0.0% |
| `tests/cases/compiler` | 6381 | 86884.36 | 1.67% | 0.0% |
| `src/services` | 39 | 33752.96 | 32.24% | 9.37% |
| `src/compiler/transformers` | 21 | 19803.46 | 29.64% | 12.8% |
| `tests/baselines/reference/tsserver/projectReferences` | 67 | 18967.61 | 4.34% | 0.0% |
| `src/harness` | 24 | 14108.18 | 48.41% | 11.12% |
| `src/services/codefixes` | 73 | 11195.89 | 13.85% | 47.55% |
| `src/compiler/factory` | 10 | 10601.78 | 19.76% | 43.76% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/compiler/factory/nodeTests.ts` -> **100.0%** Exposure
- `src/harness/fakesHosts.ts` -> **100.0%** Exposure
- `src/lib/decorators.d.ts` -> **100.0%** Exposure
- `src/lib/dom.generated.d.ts` -> **100.0%** Exposure
- `src/lib/es2015.collection.d.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scripts/failed-tests.cjs` -> **100.0%** Exposure
- `tests/baselines/reference/config/commandLineParsing/parseCommandLine/Handles may only be used with --build flags.js` -> **100.0%** Exposure
- `src/compiler/performance.ts` -> **100.0%** Exposure
- `src/harness/collectionsImpl.ts` -> **100.0%** Exposure
- `src/harness/tsserverLogger.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/lib/dom.generated.d.ts` -> **853** Orphaned Functions | **879** Duplicates
- `tests/baselines/reference/api/typescript.d.ts` -> **1269** Orphaned Functions | **194** Duplicates
- `src/lib/webworker.generated.d.ts` -> **410** Orphaned Functions | **220** Duplicates
- `tests/baselines/reference/privacyAccessorDeclFile(target=es5).js` -> **0** Orphaned Functions | **562** Duplicates
- `tests/baselines/reference/privacyFunctionReturnTypeDeclFile.js` -> **0** Orphaned Functions | **527** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3849` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/compiler/checker.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 21.124)
- **Top Global Matches:** file_cluster_6: 21.124, file_cluster_4: 21.292, file_cluster_12: 26.195
- **Magnitude:** 59416.44 | **LOC:** 54435 | **CtrlFlow:** 41.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **99** in-repo importer(s); it depends on **3**; blast radius 0.284; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.5%)
- **Documentation Coverage:** 90.993% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkTypeRelatedTo` **(Many-Argument Workhorses)** (Impact: 2872.5)
    * *Intent:* /** * Checks if 'source' is related to 'target' (e.g.: is a assignable to). * @param source The left...
  * `createNodeBuilder` **(Compute Cores)** (Impact: 1875.9)
  * `getFlowTypeOfReference` **(Many-Argument Workhorses)** (Impact: 1248.9)
  * `symbolTableToDeclarationStatements` **(Many-Argument Workhorses)** (Impact: 1099.9)
  * `inferTypes` **(Many-Argument Workhorses)** (Impact: 756.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2322 instances
* *State Mutation (weighted view):* 7665
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12375`, Structural Keywords (return/def/void/export) `structural_boundaries: 11286`, Calls & Signatures With Arguments `args: 3463`, Function Declarations `func_start: 2630`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 391`, State Mutation `state_mutation: 3021`, Commented-Out Code `dead_code: 86`, TODO / Stub Markers `planned_debt: 62`, FIXME / HACK Markers `fragile_debt: 19`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 84`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 534`, Documentation Blocks `doc: 239`, Immutability (const/readonly/final) `immutability_locks: 325`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.284
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.005484
  * `Imports (Out-Degree: 25):` ts.js, ts.moduleSpecifiers.js, ts.performance.js
  * `Imported By (In-Degree: 99):` (Excluded from Brief to save tokens)

### `tests/baselines/reference/largeControlFlowGraph.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.064)
- **Top Global Matches:** file_cluster_2: 4.064, file_cluster_17: 6.091, file_cluster_15: 7.066
- **Magnitude:** 20415.06 | **LOC:** 20014 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (88.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 20000`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/baselines/reference/manyConstExports(target=es2015).js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.791)
- **Top Global Matches:** file_cluster_2: 5.791, file_cluster_12: 6.79, file_cluster_17: 6.797
- **Magnitude:** 20317.04 | **LOC:** 10109 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (74.4%), Connectivity (formerly Api Exposure) (20.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5000`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 100`, State Mutation `state_mutation: 5100`
* *Architecture:* Public / Exported Surface `api: 15000`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/baselines/reference/manyConstExports(target=es5).js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.791)
- **Top Global Matches:** file_cluster_2: 5.791, file_cluster_12: 6.79, file_cluster_17: 6.797
- **Magnitude:** 20317.04 | **LOC:** 10109 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (74.4%), Connectivity (formerly Api Exposure) (20.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5000`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 100`, State Mutation `state_mutation: 5100`
* *Architecture:* Public / Exported Surface `api: 15000`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/compiler/utilities.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.072)
- **Top Global Matches:** file_cluster_4: 11.072, file_cluster_15: 13.296, file_cluster_12: 13.582
- **Magnitude:** 9948.38 | **LOC:** 12448 | **CtrlFlow:** 35.4% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **197** in-repo importer(s); it depends on **1**; blast radius 0.79; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (89.5%), Mutation Surface (formerly State Flux) (83.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.5%)
- **Documentation Coverage:** 12.1799% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveNameHelper` **(Many-Argument Workhorses)** (Impact: 472.1)
  * `createNameResolver` **(Compute Cores)** (Impact: 349.3)
    * *Intent:* /** @internal */
  * `getOperatorPrecedence` **(Compute Cores)** (Impact: 140.9)
    * *Intent:* /** @internal */
  * `isSourceElement` **(Compute Cores)** (Impact: 139.3)
    * *Intent:* /** @internal */
  * `canHaveJSDoc` **(Compute Cores)** (Impact: 101.2)
    * *Intent:* /** @internal */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 309 instances
* *State Mutation (weighted view):* 1007
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2266`, Structural Keywords (return/def/void/export) `structural_boundaries: 2661`, Calls & Signatures With Arguments `args: 1074`, Function Declarations `func_start: 924`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 389`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 738`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 157`, Documentation Blocks `doc: 773`, Immutability (const/readonly/final) `immutability_locks: 129`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.79
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.006811
  * `Imports (Out-Degree: 23):` ts.js
  * `Imported By (In-Degree: 197):` (Excluded from Brief to save tokens)

### `src/compiler/parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 13.308)
- **Top Global Matches:** file_cluster_4: 13.308, file_cluster_15: 15.447, file_cluster_0: 15.448
- **Magnitude:** 7796.44 | **LOC:** 10824 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **141** in-repo importer(s); it depends on **2**; blast radius 0.53; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.7%), Guard Balance (formerly Safety Score) (57.9%)
- **Documentation Coverage:** 94.7126% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseJSDocCommentWorker` **(Many-Argument Workhorses)** (Impact: 547.3)
  * `isListElement` **(Compute Cores)** (Impact: 114.6)
    * *Intent:* // True if positioned at the start of a list element
  * `parseJsonText` **(Many-Argument Workhorses)** (Impact: 70.5)
  * `parseTagComments` **(Many-Argument Workhorses)** (Impact: 66.3)
  * `isStartOfType` **(Compute Cores)** (Impact: 66.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 388 instances
* *State Mutation (weighted view):* 1276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1873`, Structural Keywords (return/def/void/export) `structural_boundaries: 1898`, Calls & Signatures With Arguments `args: 786`, Function Declarations `func_start: 839`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 500`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 16`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 158`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.53
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.006301
  * `Imports (Out-Degree: 16):` ts.js, ts.performance.js
  * `Imported By (In-Degree: 141):` (Excluded from Brief to save tokens)

### `src/compiler/factory/nodeFactory.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 15.495)
- **Top Global Matches:** file_cluster_0: 15.495, file_cluster_15: 15.519, file_cluster_4: 15.523
- **Magnitude:** 7616.24 | **LOC:** 7543 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **123** in-repo importer(s); it depends on **1**; blast radius 0.419; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.5%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 95.315% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createNodeFactory` **(Many-Argument Workhorses)** (Impact: 2125.7)
    * *Intent:* /** * Creates a `NodeFactory` that can be used to create and update a syntax tree. * @param flags Fl...
  * `getTransformFlagsSubtreeExclusions` **(Compute Cores)** (Impact: 74.3)
    * *Intent:* /** * Gets the transform flags to exclude when unioning the transform flags of a subtree. */
  * `replaceModifiers` **(Compute Cores)** (Impact: 53.7)
  * `createToken` **(Compute Cores)** (Impact: 49.8)
  * `createCallBinding` **(Many-Argument Workhorses)** (Impact: 43.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 329 instances
* *State Mutation (weighted view):* 1705
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 815`, Structural Keywords (return/def/void/export) `structural_boundaries: 1114`, Calls & Signatures With Arguments `args: 647`, Function Declarations `func_start: 615`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 1047`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 69`
* *Architecture:* Public / Exported Surface `api: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 25`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 255`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.419
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.005615
  * `Imports (Out-Degree: 14):` ts.js
  * `Imported By (In-Degree: 123):` (Excluded from Brief to save tokens)

### `src/services/completions.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.09)
- **Top Global Matches:** file_cluster_6: 8.09, file_cluster_4: 12.765, file_cluster_8: 14.835
- **Magnitude:** 7582.44 | **LOC:** 6174 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.027; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%), Complexity Load (formerly Cognitive Load) (53.0%)
- **Documentation Coverage:** 77.3585% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCompletionData` **(Many-Argument Workhorses)** (Impact: 2369.5)
  * `createCompletionEntry` **(Many-Argument Workhorses)** (Impact: 522.9)
  * `getCompletionEntriesFromSymbols` **(Many-Argument Workhorses)** (Impact: 352.0)
    * *Intent:* /** @internal */
  * `isSolelyIdentifierDefinitionLocation` **(Compute Cores)** (Impact: 146.3)
    * *Intent:* /** * @returns true if we are certain that the currently edited location must define a new location;...
  * `getCompletionEntryCodeActionsAndSourceDisplay` **(Many-Argument Workhorses)** (Impact: 129.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 230 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 741
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1098`, Structural Keywords (return/def/void/export) `structural_boundaries: 859`, Calls & Signatures With Arguments `args: 288`, Function Declarations `func_start: 197`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 281`, Commented-Out Code `dead_code: 17`, TODO / Stub Markers `planned_debt: 13`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 78`, Immutability (const/readonly/final) `immutability_locks: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.027
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002875
  * `Imports (Out-Degree: 21):` ts.Completions.js, ts.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/compiler/emitter.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.394)
- **Top Global Matches:** file_cluster_4: 11.394, file_cluster_15: 13.82, file_cluster_12: 14.062
- **Magnitude:** 6871.58 | **LOC:** 6379 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **48** in-repo importer(s); it depends on **2**; blast radius 0.188; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (81.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.8%), Connectivity (formerly Api Exposure) (42.3%)
- **Documentation Coverage:** 86.637% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createPrinter` **(Many-Argument Workhorses)** (Impact: 2335.9)
  * `pipelineEmitWithHintWorker` **(Many-Argument Workhorses)** (Impact: 467.8)
  * `emitFiles` **(Many-Argument Workhorses)** (Impact: 304.1)
    * *Intent:* /** @internal */ // targetSourceFile is when users only want one file in entire project to be emitte...
  * `emitNodeListItems` **(Many-Argument Workhorses)** (Impact: 145.6)
    * *Intent:* /** * Emits a list without brackets or raising events. * * NOTE: You probably don't want to call thi...
  * `emitNodeList` **(Many-Argument Workhorses)** (Impact: 81.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 156 instances
* *State Mutation (weighted view):* 520
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1063`, Structural Keywords (return/def/void/export) `structural_boundaries: 750`, Calls & Signatures With Arguments `args: 459`, Function Declarations `func_start: 429`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 208`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 25`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 46`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.188
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.005432
  * `Imports (Out-Degree: 19):` ts.js, ts.performance.js
  * `Imported By (In-Degree: 48):` (Excluded from Brief to save tokens)

### `src/compiler/scanner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.072)
- **Top Global Matches:** file_cluster_4: 8.072, file_cluster_6: 12.04, file_cluster_15: 13.192
- **Magnitude:** 6858.26 | **LOC:** 4102 | **CtrlFlow:** 33.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **78** in-repo importer(s); it depends on **1**; blast radius 0.365; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%)
- **Documentation Coverage:** 61.9048% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createScanner` **(Many-Argument Workhorses)** (Impact: 2696.1)
    * *Intent:* // Creates a scanner over a (possibly unspecified) range of a piece of text.
  * `scanRegularExpressionWorker` **(Many-Argument Workhorses)** (Impact: 711.9)
  * `scan` **(I/O & Config Routines)** (Impact: 207.9)
  * `iterateCommentRanges` **(Many-Argument Workhorses)** (Impact: 109.9)
    * *Intent:* * * @param reduce If true, accumulates the result of calling the callback in a fashion similar * to ...
  * `scanEscapeSequence` **(Compute Cores)** (Impact: 108.6)
    * *Intent:* // Extract from Section A.1 // EscapeSequence ::= // | CharacterEscapeSequence // | 0 (?![0-9]) // |...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 435 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1386
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 910`, Structural Keywords (return/def/void/export) `structural_boundaries: 597`, Calls & Signatures With Arguments `args: 220`, Function Declarations `func_start: 211`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 516`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.365
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005927
  * `Imports (Out-Degree: 3):` ts.js
  * `Imported By (In-Degree: 78):` (Excluded from Brief to save tokens)

### `src/compiler/program.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.056)
- **Top Global Matches:** file_cluster_4: 10.056, file_cluster_12: 12.848, file_cluster_15: 13.778
- **Magnitude:** 6399.4 | **LOC:** 5202 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **131** in-repo importer(s); it depends on **2**; blast radius 0.509; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.8%), Guard Balance (formerly Safety Score) (58.4%)
- **Documentation Coverage:** 72.4936% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createProgram` **(Many-Argument Workhorses)** (Impact: 2451.7)
  * `verifyCompilerOptions` **(I/O & Config Routines)** (Impact: 186.8)
  * `getJSSyntacticDiagnosticsForFile` **(Compute Cores)** (Impact: 162.5)
  * `findSourceFileWorker` **(Many-Argument Workhorses)** (Impact: 117.7)
  * `walkArray` **(Many-Argument Workhorses)** (Impact: 88.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 256 instances
* *State Mutation (weighted view):* 852
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 949`, Structural Keywords (return/def/void/export) `structural_boundaries: 701`, Calls & Signatures With Arguments `args: 399`, Function Declarations `func_start: 301`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 340`, TODO / Stub Markers `planned_debt: 12`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 70`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 136`, Documentation Blocks `doc: 63`, Immutability (const/readonly/final) `immutability_locks: 70`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.509
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.006354
  * `Imports (Out-Degree: 29):` ts.js, ts.performance.js
  * `Imported By (In-Degree: 131):` (Excluded from Brief to save tokens)

### `src/harness/fourslashImpl.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.675)
- **Top Global Matches:** file_cluster_4: 8.675, file_cluster_12: 8.825, file_cluster_16: 10.784
- **Magnitude:** 4137.72 | **LOC:** 5216 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.054; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.1%), Guard Balance (formerly Safety Score) (61.2%)
- **Documentation Coverage:** 98.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getBaselineContentForFile` **(Many-Argument Workhorses)** (Impact: 219.5)
  * `parseFileContent` **(Many-Argument Workhorses)** (Impact: 112.5)
  * `verifyCompletionsWorker` **(Defensive Guards)** (Impact: 94.1)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 82.2)
  * `formatCallHierarchyItem` **(Many-Argument Workhorses)** (Impact: 76.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 278 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 938
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 931`, Structural Keywords (return/def/void/export) `structural_boundaries: 715`, Calls & Signatures With Arguments `args: 542`, Function Declarations `func_start: 327`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 89`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 382`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 183`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 9`, Test Assertions `test: 20`, Immutability (const/readonly/final) `immutability_locks: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.054
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001255
  * `Imports (Out-Degree: 33):` FourSlashInterface.js, Harness.js, Utils.js, fakes.js, ts.js, vfs.js, vpath.js, harnessLanguageService.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/compiler/binder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.805)
- **Top Global Matches:** file_cluster_4: 8.805, file_cluster_6: 11.223, file_cluster_12: 14.136
- **Magnitude:** 4039.62 | **LOC:** 3917 | **CtrlFlow:** 33.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **2**; blast radius 0.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.3%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 90.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createBinder` **(Compute Cores)** (Impact: 1110.9)
  * `bindWorker` **(Compute Cores)** (Impact: 183.6)
  * `declareSymbol` **(Many-Argument Workhorses)** (Impact: 139.8)
    * *Intent:* /** * Declares a Symbol for the node and adds it to symbols. Reports errors for conflicting identifi...
  * `bindChildren` **(Type Conversions)** (Impact: 78.0)
  * `bindContainer` **(Many-Argument Workhorses)** (Impact: 75.5)
    * *Intent:* // All container nodes are kept on a linked list in declaration order. This list is used by // the g...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 202 instances
* *State Mutation (weighted view):* 721
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 811`, Structural Keywords (return/def/void/export) `structural_boundaries: 413`, Calls & Signatures With Arguments `args: 191`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 317`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.097
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005086
  * `Imports (Out-Degree: 13):` ts.js, ts.performance.js
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `src/server/editorServices.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.85)
- **Top Global Matches:** file_cluster_4: 6.85, file_cluster_12: 10.581, file_cluster_6: 11.476
- **Magnitude:** 3846.94 | **LOC:** 5728 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **3**; blast radius 0.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.6%), Connectivity (formerly Api Exposure) (35.0%)
- **Documentation Coverage:** 54.9254% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `forEachResolvedProjectReferenceProjectLoad` **(Many-Argument Workhorses)** (Impact: 106.6)
    * *Intent:* /** * Goes through parentConfig's project references and finds, creates or reloads project per kind ...
  * `findCreateOrReloadConfiguredProject` **(Many-Argument Workhorses)** (Impact: 98.3)
    * *Intent:* /** * Depending on kind * - Find the configuedProject and return it - if allowDeferredClosed is set ...
  * `tryFindDefaultConfiguredProjectForOpenScriptInfoOrClosedFileInfo` **(Many-Argument Workhorses)** (Impact: 90.3)
  * `onWildCardDirectoryWatcherInvoke` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `applySafeListWorker` **(Many-Argument Workhorses)** (Impact: 63.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 267 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 865
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 863`, Structural Keywords (return/def/void/export) `structural_boundaries: 736`, Calls & Signatures With Arguments `args: 426`, Function Declarations `func_start: 275`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 100`, State Mutation `state_mutation: 331`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 8`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 132`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 131`, Documentation Blocks `doc: 195`, Immutability (const/readonly/final) `immutability_locks: 100`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.03
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00256
  * `Imports (Out-Degree: 29):` ts.js, ts.server.js, protocol.js
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/compiler/moduleNameResolver.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.163)
- **Top Global Matches:** file_cluster_4: 6.163, file_cluster_6: 10.39, file_cluster_15: 12.188
- **Magnitude:** 3819.82 | **LOC:** 3429 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **1**; blast radius 0.108; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.8%), Guard Balance (formerly Safety Score) (54.7%)
- **Documentation Coverage:** 51.1278% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLoadModuleFromTargetExportOrImport` **(Many-Argument Workhorses)** (Impact: 263.5)
    * *Intent:* /** * Gets the self-recursive function specialized to retrieving the targeted import/export element ...
  * `loadModuleFromTargetExportOrImport` **(Many-Argument Workhorses)** (Impact: 210.7)
  * `nodeModuleNameResolverWorker` **(Many-Argument Workhorses)** (Impact: 210.2)
  * `resolveTypeReferenceDirective` **(Many-Argument Workhorses)** (Impact: 187.5)
    * *Intent:* /** * @param {string | undefined} containingFile - file that contains type reference directive, can ...
  * `tryAddingExtensions` **(Many-Argument Workhorses)** (Impact: 162.0)
    * *Intent:* /** Try to return an existing file that adds one of the `extensions` to `candidate`. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 396
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 685`, Structural Keywords (return/def/void/export) `structural_boundaries: 500`, Calls & Signatures With Arguments `args: 249`, Function Declarations `func_start: 217`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 150`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 11`
* *Architecture:* Public / Exported Surface `api: 71`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 102`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.108
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00516
  * `Imports (Out-Degree: 9):` ts.js
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `src/services/utilities.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.922)
- **Top Global Matches:** file_cluster_4: 6.922, file_cluster_15: 10.472, file_cluster_12: 11.367
- **Magnitude:** 3523.86 | **LOC:** 4237 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **141** in-repo importer(s); it depends on **1**; blast radius 0.323; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.6%), Connectivity (formerly Api Exposure) (83.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.0%)
- **Documentation Coverage:** 21.7557% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getAdjustedLocation` **(Compute Cores)** (Impact: 191.8)
  * `isCompletedNode` **(Compute Cores)** (Impact: 129.7)
  * `getNodeKind` **(Compute Cores)** (Impact: 95.8)
    * *Intent:* /** @internal */
  * `getTokenAtPositionWorker` **(Many-Argument Workhorses)** (Impact: 83.1)
    * *Intent:* /** Get the token whose text contains the position */
  * `createPackageJsonImportFilter` **(Many-Argument Workhorses)** (Impact: 77.2)
    * *Intent:* /** @internal */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 379
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 819`, Structural Keywords (return/def/void/export) `structural_boundaries: 934`, Calls & Signatures With Arguments `args: 351`, Function Declarations `func_start: 307`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 135`, Commented-Out Code `dead_code: 23`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 229`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 251`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.323
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.00423
  * `Imports (Out-Degree: 20):` ts.js
  * `Imported By (In-Degree: 141):` (Excluded from Brief to save tokens)

### `src/compiler/transformers/es2015.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.671)
- **Top Global Matches:** file_cluster_4: 7.671, file_cluster_15: 11.454, file_cluster_12: 11.809
- **Magnitude:** 3446.3 | **LOC:** 5066 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.7%), Complexity Load (formerly Cognitive Load) (34.7%)
- **Documentation Coverage:** 47.486% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transformES2015` **(Many-Argument Workhorses)** (Impact: 1206.1)
    * *Intent:* /** @internal */
  * `visitorWorker` **(Type Conversions)** (Impact: 100.9)
  * `convertIterationStatementBodyIfNecessary` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `addExtraDeclarationsForConvertedLoop` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `processLoopVariableDeclaration` **(Many-Argument Workhorses)** (Impact: 38.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 155 instances
* *State Mutation (weighted view):* 520
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 494`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 181`, Function Declarations `func_start: 174`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 210`, Commented-Out Code `dead_code: 89`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 92`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004165
  * `Imports (Out-Degree: 19):` ts.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/services/services.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.284)
- **Top Global Matches:** file_cluster_4: 10.284, file_cluster_12: 10.667, file_cluster_15: 12.122
- **Magnitude:** 3141.72 | **LOC:** 3623 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **6**; blast radius 0.099; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.3%), Guard Balance (formerly Safety Score) (57.3%)
- **Documentation Coverage:** 92.4581% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createLanguageService` **(Many-Argument Workhorses)** (Impact: 832.6)
  * `toggleMultilineComment` **(Many-Argument Workhorses)** (Impact: 77.6)
  * `visit` **(Compute Cores)** (Impact: 75.2)
  * `computeNamedDeclarations` **(I/O & Config Routines)** (Impact: 62.4)
  * `synchronizeHostDataWorker` **(I/O & Config Routines)** (Impact: 56.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 100 instances
* *State Mutation (weighted view):* 365
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 496`, Structural Keywords (return/def/void/export) `structural_boundaries: 515`, Calls & Signatures With Arguments `args: 320`, Function Declarations `func_start: 270`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 165`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 23`, FIXME / HACK Markers `fragile_debt: 9`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 116`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 24`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.003996
  * `Imports (Out-Degree: 31):` ts.NavigateTo.js, ts.NavigationBar.js, ts.js, ts.refactor.js, classifier.js, classifier2020.js
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `tests/baselines/reference/tsserver/projectReferences/solution-with-its-own-files-and-project-is-indirectly-referenced-by-solution.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.116)
- **Top Global Matches:** file_cluster_2: 3.116, file_cluster_17: 5.416, file_cluster_15: 6.586
- **Magnitude:** 3104.88 | **LOC:** 5168 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.017; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.7%), Complexity Load (formerly Cognitive Load) (6.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 88`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` functions, main
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/compiler/transformers/classFields.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.002)
- **Top Global Matches:** file_cluster_4: 7.002, file_cluster_6: 9.809, file_cluster_15: 13.457
- **Magnitude:** 2852.76 | **LOC:** 3361 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 0.046; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.3%), Complexity Load (formerly Cognitive Load) (42.5%)
- **Documentation Coverage:** 84.4828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transformClassFields` **(Many-Argument Workhorses)** (Impact: 1066.0)
    * *Intent:* /** * Transforms ECMAScript Class Syntax. * TypeScript parameter property syntax is transformed in t...
  * `getClassFacts` **(Compute Cores)** (Impact: 67.0)
  * `transformConstructorBody` **(Many-Argument Workhorses)** (Impact: 63.8)
  * `transformPropertyWorker` **(Many-Argument Workhorses)** (Impact: 63.8)
  * `visitClassExpressionInNewClassLexicalEnvironment` **(Many-Argument Workhorses)** (Impact: 63.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 99 instances
* *State Mutation (weighted view):* 351
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 481`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 153`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.046
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004746
  * `Imports (Out-Degree: 19):` ts.js
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `tests/baselines/reference/enumLiteralsSubtypeReduction.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 6.604)
- **Top Global Matches:** file_cluster_1: 6.604, file_cluster_3: 48.34, file_cluster_8: 70.144
- **Magnitude:** 2672.8 | **LOC:** 4117 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (62.3%), Complexity Load (formerly Cognitive Load) (25.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Compute Cores)** (Impact: 778.3)
  * `run` **(Compute Cores)** (Impact: 778.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 1034
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1026`, Structural Keywords (return/def/void/export) `structural_boundaries: 1025`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1024`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/baselines/reference/binaryArithmeticControlFlowGraphNotTooLarge.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.765)
- **Top Global Matches:** file_cluster_2: 5.765, file_cluster_15: 7.688, file_cluster_17: 7.823
- **Magnitude:** 2665.02 | **LOC:** 2565 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (88.5%), Complexity Load (formerly Cognitive Load) (25.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `foo` **(I/O & Config Routines)** (Impact: 10.6)
    * *Intent:* //// [tests/cases/compiler/binaryArithmeticControlFlowGraphNotTooLarge.ts] //// //// [binaryArithmet...
  * `foo` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* // Repro from #29926 (expanded 10x for good measure)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 2596
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2500`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/baselines/reference/parserharness.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.671)
- **Top Global Matches:** file_cluster_12: 7.671, file_cluster_15: 8.691, file_cluster_10: 9.109
- **Magnitude:** 2589.94 | **LOC:** 3820 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.017; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.5%), Concurrency Surface (formerly Concurrency) (64.1%), Complexity Load (formerly Cognitive Load) (38.4%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 43.4375% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Compute Cores)** (Impact: 54.0)
  * `generateDeclFile` **(Many-Argument Workhorses)** (Impact: 39.8)
    * *Intent:* /** Generates a .d.ts file for the given code */
  * `getTypeInfoName` **(Compute Cores)** (Impact: 39.2)
  * `makeUnitsFromTest` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `makeUnitsFromTest` **(Compute Cores)** (Impact: 33.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 305 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 100
* *State Mutation (weighted view):* 1182
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 469`, Structural Keywords (return/def/void/export) `structural_boundaries: 867`, Calls & Signatures With Arguments `args: 349`, Function Declarations `func_start: 268`, Class / Struct Declarations `class_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 572`, Commented-Out Code `dead_code: 34`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 17`, Duplicated Logic `duplicate_logic: 24`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 85`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 56`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` vm
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/compiler/commandLineParser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.034)
- **Top Global Matches:** file_cluster_4: 6.034, file_cluster_6: 8.554, file_cluster_12: 12.716
- **Magnitude:** 2577.22 | **LOC:** 4301 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **1**; blast radius 0.155; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.9%), Connectivity (formerly Api Exposure) (58.6%)
- **Documentation Coverage:** 51.4793% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseJsonConfigFileContentWorker` **(Many-Argument Workhorses)** (Impact: 168.8)
    * *Intent:* /** * Parse the contents of a config file from json or json source file (tsconfig.json). * @param js...
  * `parseConfig` **(Many-Argument Workhorses)** (Impact: 103.5)
    * *Intent:* /** * This *just* extracts options/include/exclude/files out of a config file. * It does *not* resol...
  * `convertToJson` **(Many-Argument Workhorses)** (Impact: 89.2)
    * *Intent:* /** * Convert the json syntax tree into the json value and report errors * This returns the json val...
  * `parseOwnConfigOfJsonSourceFile` **(Many-Argument Workhorses)** (Impact: 79.8)
  * `parseOptionValue` **(Many-Argument Workhorses)** (Impact: 78.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 153 instances
* *State Mutation (weighted view):* 473
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 464`, Structural Keywords (return/def/void/export) `structural_boundaries: 603`, Calls & Signatures With Arguments `args: 199`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 167`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 73`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 76`, Immutability (const/readonly/final) `immutability_locks: 48`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.155
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.005319
  * `Imports (Out-Degree: 12):` ts.js
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `src/server/session.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.818)
- **Top Global Matches:** file_cluster_12: 7.818, file_cluster_5: 9.618, file_cluster_16: 10.468
- **Magnitude:** 2386.24 | **LOC:** 4084 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (75.7%), Guard Balance (formerly Safety Score) (57.2%), Connectivity (formerly Api Exposure) (32.4%)
- **Documentation Coverage:** 93.8735% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPerProjectReferences` **(Many-Argument Workhorses)** (Impact: 82.9)
    * *Intent:* /** * @param initialLocation Where the search operation was triggered * @param getResultsForPosition...
  * `findSourceDefinition` **(Defensive Guards)** (Impact: 72.8)
  * `getReferencesWorker` **(Many-Argument Workhorses)** (Impact: 69.7)
  * `updateErrorCheck` **(Many-Argument Workhorses)** (Impact: 45.0)
    * *Intent:* /** It is the caller's responsibility to verify that `!this.suppressDiagnosticEvents`. */
  * `onMessage` **(Defensive Guards)** (Impact: 39.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 104 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 348
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 462`, Structural Keywords (return/def/void/export) `structural_boundaries: 834`, Calls & Signatures With Arguments `args: 514`, Function Declarations `func_start: 352`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, State Mutation `state_mutation: 140`, TODO / Stub Markers `planned_debt: 35`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 140`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 77`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002643
  * `Imports (Out-Degree: 26):` ts.js, ts.server.js, protocol.js
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tests/cases/compiler/sourceMapValidationDestructuringForObjectBindingPattern2.ts` (TYPESCRIPT) | Magnitude: 87.78 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), State Mutation (state_mutation: 28), Branches & Conditionals (branch: 24), Print / Console Output (debug_prints: 24)
- `src/compiler/factory/nodeFactory.ts` (TYPESCRIPT) | Magnitude: 7616.24 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6042), Structural Keywords (return/def/void/export) (structural_boundaries: 1114), State Mutation (state_mutation: 1047), Branches & Conditionals (branch: 815)
- `tests/cases/fourslash/jsFileJsdocTypedefTagTypeExpressionCompletion2.ts` (TYPESCRIPT) | Magnitude: 5.14 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Branches & Conditionals (branch: 2)
- `tests/cases/compiler/narrowingTypeofDiscriminant.ts` (TYPESCRIPT) | Magnitude: 24.9 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Branches & Conditionals (branch: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 5)
- `tests/cases/conformance/interfaces/declarationMerging/twoGenericInterfacesWithDifferentConstraints.ts` (TYPESCRIPT) | Magnitude: 17.98 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 31), Space Indentation (indent_spaces: 26), Generics & Type Parameters (generics: 15), Class / Struct Declarations (class_start: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/baselines/reference/exportStar-amd(target=es2015).js` (JAVASCRIPT) | Magnitude: 80.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 37), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 22)
- `tests/baselines/reference/exportStar-amd(target=es5).js` (JAVASCRIPT) | Magnitude: 80.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 37), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 22)
- `tests/baselines/reference/es5-declaration-amd(target=es5).js` (JAVASCRIPT) | Magnitude: 4.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 3)
- `tests/baselines/reference/decoratorOnClassMethod13.js` (JAVASCRIPT) | Magnitude: 24.44 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Branches & Conditionals (branch: 8), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 7), Short-Circuit Boolean Operators (short_circuit: 6)
- `tests/baselines/reference/decoratorReferences.js` (JAVASCRIPT) | Magnitude: 15.66 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 8), Short-Circuit Boolean Operators (short_circuit: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/baselines/reference/tscWatch/emitAndErrorUpdates/assumeChangesOnlyAffectDirectDependencies/transitive-exports/no-circular-import/export-with-incremental.js` (JAVASCRIPT) | Magnitude: 36.58 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 612), Bitwise Operations (bitwise_ops: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Public / Exported Surface (api: 15)
- `tests/baselines/reference/project/declarationsIndirectImportShouldResultInError/amd/m5.js` (JAVASCRIPT) | Magnitude: 3.26 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Function Declarations (func_start: 1)
- `tests/baselines/reference/project/declarationsMultipleTimesMultipleImport/amd/m5.js` (JAVASCRIPT) | Magnitude: 3.26 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Function Declarations (func_start: 1)
- `tests/baselines/reference/project/nonRelative/amd/decl.js` (JAVASCRIPT) | Magnitude: 3.26 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Function Declarations (func_start: 1)
- `tests/baselines/reference/accessorWithRestParam(target=es5).js` (JAVASCRIPT) | Magnitude: 21.3 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/baselines/reference/es6ImportNameSpaceImport.js` (JAVASCRIPT) | Magnitude: 42.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 13), Branches & Conditionals (branch: 12)
- `tests/baselines/reference/es6ImportNameSpaceImportInEs5(target=es2015).js` (JAVASCRIPT) | Magnitude: 42.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 13), Branches & Conditionals (branch: 12)
- `tests/cases/compiler/capturedLetConstInLoop9_ES6.ts` (TYPESCRIPT) | Magnitude: 48.36 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 30), Calls & Signatures With Arguments (args: 10)
- `src/testRunner/unittests/tsserver/symlinkCache.ts` (TYPESCRIPT) | Magnitude: 17.64 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Variable Declarations (core_var_decl: 13), PascalCase Names (design_pascal_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `tests/cases/compiler/capturedLetConstInLoop9.ts` (TYPESCRIPT) | Magnitude: 48.36 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 30), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/baselines/reference/decoratorOnClassAccessor1.es6.js` (JAVASCRIPT) | Magnitude: 13.52 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Branches & Conditionals (branch: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 7), Short-Circuit Boolean Operators (short_circuit: 6)
- `tests/cases/compiler/declarationImportTypeAliasInferredAndEmittable.ts` (TYPESCRIPT) | Magnitude: 9.08 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 7), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `tests/cases/compiler/scopeCheckExtendedClassInsideStaticMethod1.ts` (TYPESCRIPT) | Magnitude: 5.36 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), State Mutation (state_mutation: 3), Class / Struct Declarations (class_start: 2)
- `tests/cases/compiler/declFileTypeAnnotationVisibilityErrorParameterOfFunction.ts` (TYPESCRIPT) | Magnitude: 26.68 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 12)
- `tests/cases/conformance/importDefer/exportDeferInvalid.ts` (TYPESCRIPT) | Magnitude: 3.18 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 2), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `tests/cases/compiler/intersectionConstraintReduction.ts` (TYPESCRIPT) | Magnitude: 17.6 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 46), Space Indentation (indent_spaces: 21), Generics & Type Parameters (generics: 15), Branches & Conditionals (branch: 10)
- `tests/cases/compiler/jsxExcessPropsAndAssignability.tsx` (TYPESCRIPT) | Magnitude: 2.2 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Generics & Type Parameters (generics: 5), Variable Declarations (core_var_decl: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `tests/baselines/reference/importHelpersWithImportStarAs(esmoduleinterop=false,module=commonjs).js` (JAVASCRIPT) | Magnitude: 11.84 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Public / Exported Surface (api: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3)
- `tests/baselines/reference/exponentiationOperatorSyntaxError2(target=es2015).js` (JAVASCRIPT) | Magnitude: 105.18 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: State Mutation (state_mutation: 88), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 20), Bitwise Operations (bitwise_ops: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `tests/baselines/reference/exponentiationOperatorSyntaxError2(target=es5).js` (JAVASCRIPT) | Magnitude: 105.18 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: State Mutation (state_mutation: 88), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 20), Bitwise Operations (bitwise_ops: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/cases/conformance/jsdoc/declarations/jsDeclarationsFunctionLikeClasses2.ts` (TYPESCRIPT) | Magnitude: 49.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), State Mutation (state_mutation: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 8)
- `tests/baselines/reference/tsbuildWatch/programUpdates/should-not-trigger-recompilation-because-of-program-emit-with-outDir-specified.js` (JAVASCRIPT) | Magnitude: 36.5 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Calls & Signatures With Arguments (args: 31), Function Declarations (func_start: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 28)
- `tests/cases/conformance/parser/ecmascript5/parserRealSource13.ts` (TYPESCRIPT) | Magnitude: 232.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Function Declarations (func_start: 111), Branches & Conditionals (branch: 109), Unreferenced Definitions (unreferenced_by_name: 107)
- `tests/baselines/reference/destructuringParameterDeclaration1ES6.js` (JAVASCRIPT) | Magnitude: 89.84 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 59), Function Declarations (func_start: 58), Duplicated Logic (duplicate_logic: 22), Space Indentation (indent_spaces: 19)
- `tests/baselines/reference/tsbuildWatch/programUpdates/should-not-trigger-recompilation-because-of-program-emit.js` (JAVASCRIPT) | Magnitude: 36.76 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Calls & Signatures With Arguments (args: 31), Function Declarations (func_start: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `tests/cases/compiler/derivedClassOverridesPrivateFunction1.ts` (TYPESCRIPT) | Magnitude: 4.7 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `tests/cases/conformance/classes/members/privateNames/privateNameInObjectLiteral-2.ts` (TYPESCRIPT) | Magnitude: 1.18 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Private Scope (private/static/_name) (encapsulation: 1)
- `tests/cases/conformance/classes/constructorDeclarations/classConstructorAccessibility5.ts` (TYPESCRIPT) | Magnitude: 3.48 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3), Class / Struct Declarations (class_start: 3)
- `tests/cases/fourslash/codeFixClassPropertyInitialization.ts` (TYPESCRIPT) | Magnitude: 10.7 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2)
- `tests/cases/compiler/subSubClassCanAccessProtectedConstructor.ts` (TYPESCRIPT) | Magnitude: 7.36 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Public / Exported Surface (api: 6), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/services/_namespaces/ts.formatting.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `tests/cases/compiler/constantEnumAssert.ts` (TYPESCRIPT) | Magnitude: 16.66 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 17), Space Indentation (indent_spaces: 11), Immutability (const/readonly/final) (immutability_locks: 10)
- `tests/cases/conformance/types/intersection/intersectionTypeReadonly.ts` (TYPESCRIPT) | Magnitude: 20.5 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Class / Struct Declarations (class_start: 5), State Mutation (state_mutation: 5), Space Indentation (indent_spaces: 5)
- `tests/cases/conformance/types/union/unionTypeReadonly.ts` (TYPESCRIPT) | Magnitude: 20.5 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Class / Struct Declarations (class_start: 5), State Mutation (state_mutation: 5), Space Indentation (indent_spaces: 5)
- `src/services/_namespaces/ts.codefix.ts` (TYPESCRIPT) | Magnitude: 90.48 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 74), Public / Exported Surface (api: 74), Imports & Includes (import: 74)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/cases/compiler/mergedModuleDeclarationCodeGen5.ts` (TYPESCRIPT) | Magnitude: 12.72 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 8), Variable Declarations (core_var_decl: 6)
- `tests/cases/conformance/dynamicImport/importCallExpressionGrammarError.ts` (TYPESCRIPT) | Magnitude: 1.24 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `src/compiler/builderStatePublic.ts` (TYPESCRIPT) | Magnitude: 17.3 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Class / Struct Declarations (class_start: 2), Public / Exported Surface (api: 2)
- `tests/cases/compiler/unusedImports2.ts` (TYPESCRIPT) | Magnitude: 4.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Public / Exported Surface (api: 2)
- `.github/workflows/twoslash-repros.yaml` (YAML) | Magnitude: 13.76 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Calls & Signatures With Arguments (args: 12), Documentation Blocks (doc: 7), Branches & Conditionals (branch: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `tests/baselines/reference/awaitUsingDeclarations.2(target=es5).js` (JAVASCRIPT) | Magnitude: 265.06 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Branches & Conditionals (branch: 46), State Mutation (state_mutation: 32)
- `tests/baselines/reference/awaitUsingDeclarations.3(target=es5).js` (JAVASCRIPT) | Magnitude: 259.02 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Branches & Conditionals (branch: 46), State Mutation (state_mutation: 32)
- `src/compiler/utilitiesPublic.ts` (TYPESCRIPT) | Magnitude: 1877.46 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1466), Structural Keywords (return/def/void/export) (structural_boundaries: 613), Branches & Conditionals (branch: 448), Short-Circuit Boolean Operators (short_circuit: 295)
- `src/compiler/transformers/jsx.ts` (TYPESCRIPT) | Magnitude: 639.1 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 799), Branches & Conditionals (branch: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Variable Declarations (core_var_decl: 72)
- `src/testRunner/unittests/helpers/tsserver.ts` (TYPESCRIPT) | Magnitude: 442.46 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 485), Structural Keywords (return/def/void/export) (structural_boundaries: 152), Branches & Conditionals (branch: 96), Calls & Signatures With Arguments (args: 72)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/cases/compiler/classNonUniqueSymbolMethodHasSymbolIndexer.ts` (TYPESCRIPT) | Magnitude: 5.9 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)
- `tests/cases/compiler/declarationEmitMappedPrivateTypeTypeParameter.ts` (TYPESCRIPT) | Magnitude: 14.08 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Generics & Type Parameters (generics: 4), Public / Exported Surface (api: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `tests/cases/conformance/types/typeRelationships/subtypesAndSuperTypes/subtypingWithConstructSignatures4.ts` (TYPESCRIPT) | Magnitude: 35.24 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 132), Calls & Signatures With Arguments (args: 42), Generics & Type Parameters (generics: 35), Closures & Lambdas (closures: 31)
- `tests/cases/conformance/jsx/tsxOpeningClosingNames.tsx` (TYPESCRIPT) | Magnitude: 13.64 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Generics & Type Parameters (generics: 1)
- `tests/cases/compiler/externalModuleExportingGenericClass.ts` (TYPESCRIPT) | Magnitude: 16.16 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4), Class / Struct Declarations (class_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/services/goToDefinition.ts` (TYPESCRIPT) | Magnitude: 642.66 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 559), Structural Keywords (return/def/void/export) (structural_boundaries: 153), Branches & Conditionals (branch: 143), Variable Declarations (core_var_decl: 105)
- `src/compiler/checker.ts` (TYPESCRIPT) | Magnitude: 59416.44 | Delta: **0.168** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44361), Branches & Conditionals (branch: 12375), Structural Keywords (return/def/void/export) (structural_boundaries: 11286), Variable Declarations (core_var_decl: 7657)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/baselines/reference/tscWatch/programUpdates/should-not-trigger-recompilation-because-of-program-emit/without-outDir-or-outFile-is-specified.js` (JAVASCRIPT) | Magnitude: 32.86 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Bitwise Operations (bitwise_ops: 12), Public / Exported Surface (api: 9), State Mutation (state_mutation: 6)
- `tests/baselines/reference/esDecorators-classDeclaration-fields-static(target=es2022,usedefineforclassfields=false).js` (JAVASCRIPT) | Magnitude: 117.68 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 12), Closures & Lambdas (closures: 10)
- `tests/baselines/reference/esDecorators-classDeclaration-fields-static(target=esnext,usedefineforclassfields=false).js` (JAVASCRIPT) | Magnitude: 117.68 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 12), Closures & Lambdas (closures: 10)
- `tests/baselines/reference/declarationEmitClassPrivateConstructor2(target=es2015).js` (JAVASCRIPT) | Magnitude: 16.72 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 9), Space Indentation (indent_spaces: 9), Class / Struct Declarations (class_start: 4)
- `tests/baselines/reference/esDecorators-classDeclaration-methods-static(target=es2015).js` (JAVASCRIPT) | Magnitude: 2.82 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 9), Closures & Lambdas (closures: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/testRunner/unittests/tsserver/symLinks.ts` (TYPESCRIPT) | Magnitude: 18.7 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 239), Variable Declarations (core_var_decl: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 21), snake_case Names (design_snake_case: 21)
- `tests/baselines/reference/logicalAssignment2(target=es2015).js` (JAVASCRIPT) | Magnitude: 30.08 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Short-Circuit Boolean Operators (short_circuit: 15), Bitwise Operations (bitwise_ops: 12), Space Indentation (indent_spaces: 7), Branches & Conditionals (branch: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/compiler/checker.ts` -> Churn: **69.52%** | Cog Load: 71.9492% | Debt: 9.4023%
- `src/compiler/binder.ts` -> Churn: **56.46%** | Cog Load: 76.3437% | Debt: 8.2729%
- `src/compiler/types.ts` -> Churn: **53.22%** | Cog Load: 5.6302% | Debt: 96.0109%
- `src/compiler/program.ts` -> Churn: **51.6%** | Cog Load: 63.7627% | Debt: 12.602%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/compiler/moduleNameResolver.ts` -> **Ryan Cavanaugh** (100.0% isolated ownership) | Magnitude: 3819.82
- `src/compiler/core.ts` -> **Jake Bailey** (100.0% isolated ownership) | Magnitude: 2263.22
- `src/compiler/resolutionCache.ts` -> **Ryan Cavanaugh** (100.0% isolated ownership) | Magnitude: 1944.38
- `src/compiler/utilitiesPublic.ts` -> **Kenta Moriuchi** (100.0% isolated ownership) | Magnitude: 1877.46
- `src/compiler/transformers/ts.ts` -> **Ryan Cavanaugh** (100.0% isolated ownership) | Magnitude: 1767.94

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/harness/fakesHosts.ts` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.8174%)
- `src/testRunner/runner.ts` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.9999%)
- `src/compiler/program.ts` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 99.489%)
- `src/testRunner/unittests/helpers/tsc.ts` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 100.0%)
- `src/testRunner/unittests/helpers/tsserver.ts` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 94.2314%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `tests/cases/fourslash/fourslash.ts` -> **Severity: 6.621** (Embedded: 0.1257 * Error Risk: 52.676%)
- `src/compiler/core.ts` -> **Severity: 0.473** (Embedded: 0.0072 * Error Risk: 65.505%)
- `src/compiler/scanner.ts` -> **Severity: 0.412** (Embedded: 0.0059 * Error Risk: 69.4702%)
- `src/compiler/path.ts` -> **Severity: 0.384** (Embedded: 0.0061 * Error Risk: 62.6389%)
- `src/compiler/program.ts` -> **Severity: 0.371** (Embedded: 0.0064 * Error Risk: 58.4395%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tests/cases/fourslash/fourslash.ts` -> **Severity: 8155.421** (Blast Radius: 92.993 * Doc Risk: 87.6993%)
- `src/testRunner/unittests/helpers/virtualFileSystemWithWatch.ts` -> **Severity: 60.5** (Blast Radius: 0.605 * Doc Risk: 100.0%)
- `src/compiler/parser.ts` -> **Severity: 50.198** (Blast Radius: 0.53 * Doc Risk: 94.7126%)
- `src/testRunner/unittests/helpers.ts` -> **Severity: 47.9** (Blast Radius: 0.479 * Doc Risk: 100.0%)
- `src/compiler/factory/nodeFactory.ts` -> **Severity: 39.937** (Blast Radius: 0.419 * Doc Risk: 95.315%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 4310 literal sites + 27 sites through wrappers = 4337
- **`panics_and_aborts`:** 2821 literal sites + 99 sites through wrappers = 2920

- `notImplemented` (function, panics_and_aborts, primitive): 25 call sites in 2 files -- `src/compiler/core.ts`
- `throwAssertError` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `tests/cases/conformance/parser/ecmascript5/RealWorld/parserharness.ts`
- `reportError` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `src/harness/fourslashImpl.ts`
- `error` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `tests/cases/conformance/types/never/neverType.ts`
- `report` (function, debug_prints, primitive): 4 call sites in 1 files -- `tests/cases/compiler/APISample_linter.ts`
- `check` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `tests/cases/conformance/types/union/discriminatedUnionTypes4.ts`
- `a` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/baselines/reference/tsserver/fourslashServer/pasteEdits_multiplePastesConsistentlyLargerInSize.js`
- `a` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/baselines/reference/tsserver/fourslashServer/pasteEdits_multiplePastesConsistentlySmallerInSize.js`
- `a` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/baselines/reference/tsserver/fourslashServer/pasteEdits_multiplePastesEqualInSize.js`
- `a` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/baselines/reference/tsserver/fourslashServer/pasteEdits_multiplePastesGrowingAndShrinkingInSize.js`
- `a` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/baselines/reference/tsserver/fourslashServer/pasteEdits_multiplePastesGrowingInSize.js`
- `a` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/baselines/reference/tsserver/fourslashServer/pasteEdits_multiplePastesShrinkingInSize.js`
*(+37 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 145581 call pairs -- scoped 48.1%, unique 0.0%, ambiguous 28.6%, external 23.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 94277 | 62.7% | 0.0% | 27.1% | 10.2% |
| javascript | 51302 | 21.4% | 0.0% | 31.5% | 47.1% |
| shell | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 17910 source files by call graph, 0 headers by include count, 32826 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/harness/fourslashInterfaceImpl.ts` | 3571 (+1715 possible) | 27 | 7 |
| `src/compiler/utilities.ts` | 188 (+8 possible) | 2264 | 4030 |
| `src/testRunner/unittests/helpers/virtualFileSystemWithWatch.ts` | 183 (+17 possible) | 1036 | 688 |
| `src/compiler/core.ts` | 178 (+60 possible) | 1029 | 1646 |
| `src/compiler/utilitiesPublic.ts` | 153 (+7 possible) | 1365 | 2619 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| react | 366 | 379 | 0 |
| tslib | 106 | 106 | 0 |
| inner | 91 | 271 | 0 |
| pkg | 88 | 88 | 0 |
| file1 | 55 | 55 | 0 |
| file2 | 41 | 41 | 0 |
| lib1 | 30 | 30 | 0 |
| lib2 | 30 | 30 | 0 |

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
