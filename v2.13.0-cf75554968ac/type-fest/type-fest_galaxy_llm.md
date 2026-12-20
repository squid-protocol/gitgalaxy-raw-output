# ARCHITECTURAL_BRIEF: type-fest
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/sindresorhus/type-fest.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 445 analyzed artifact(s), 19343 LOC.
- **Load-bearing artifact:** `index.d.ts` -- 151 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `index.d.ts` -- pulls in 190 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 453 |
| Analyzed Artifacts (Scanned) | 445 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 8 |
| Total LOC | 19343 |
| Volatility Index | 0.007 |
| % Scanned of codebase = | 98.2% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3882 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4337 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2915 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 38 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 409 | 14941 | 91.9% |
| JAVASCRIPT | 15 | 4170 | 3.4% |
| YAML | 8 | 205 | 1.8% |
| MARKDOWN | 7 | 0 | 1.6% |
| PLAINTEXT | 4 | 1 | 0.9% |
| XML | 1 | 14 | 0.2% |
| JSON | 1 | 12 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 444 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 66%, Data / Markup / Trivial 22%, Generic / Templated Code Files 3%, Interface Declarations Files 2%, Parameter Forwarders Files 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 433 | 97.3% |
| Unknown | 1 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 10 | 2.2% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 8*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.ts`: 1x Excluded (Saturation: Line 37 exceeds 500 chars), 1x Excluded (Saturation: Line 19 exceeds 500 chars)
- `.sketch`: 1x Excluded (Explicitly Denied Extension: '.sketch')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 55.5 | 4.1 | 3.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 83.6 | 17.7 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 2.5 | 2.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 18.3 | 3.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 97.6 | 0.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 2.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 85.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.3 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 91.4 | 9.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 11.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1261 | 99 | 8 | `test-d/object-merge.ts` |
| cleanup | 1 | 1 | 0 | `lint-processors/jsdoc-codeblocks.test.js` |
| guards | 1041 | 144 | 7 | `test-d/set-required.ts` |
| danger | 552 | 117 | 4 | `test-d/all-union-fields.ts` |
| concurrency | 32 | 10 | 0 | `test-d/iterable-element.ts` |
| connectivity | 767 | 219 | 3 | `index.d.ts` |
| io | 15 | 5 | 0 | `lint-processors/jsdoc-codeblocks.test.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 48 | 17 | 0 | `test-d/jsonify.ts` |
| serialization | 4 | 4 | 0 | `test-d/opaque.ts` |
| regex | 31 | 13 | 0 | `lint-rules/validate-jsdoc-codeblocks.js` |
| events | 9 | 4 | 0 | `test-d/observable-like.ts` |
| tests | 24 | 6 | 0 | `test-d/require-at-least-one.ts` |
| docs | 745 | 243 | 3 | `source/tsconfig-json.d.ts` |
| debt | 41 | 22 | 0 | `test-d/exact.ts` |
| mutation | 1809 | 245 | 7 | `lint-rules/validate-jsdoc-codeblocks.test.js` |
| dead_code | 22 | 12 | 0 | `test-d/simplify.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 19 | 3 | 0 | `lint-rules/test-utils.js` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 15 | 3 | 0 | `lint-processors/jsdoc-codeblocks.test.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lint-processors/jsdoc-codeblocks.test.js` (Hits: 4)
- `lint-rules/test-utils.js` (Hits: 4)
- `.github/workflows/main.yml` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.d.ts** (`index.d.ts`) — 151 inbound connections
2. **index.d.ts** (`source/internal/index.d.ts`) — 78 inbound connections
3. **unknown-array.d.ts** (`source/unknown-array.d.ts`) — 37 inbound connections
4. **is-never.d.ts** (`source/is-never.d.ts`) — 32 inbound connections
5. **is-any.d.ts** (`source/is-any.d.ts`) — 25 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.d.ts** (`index.d.ts`) — 190 outbound dependencies
2. **readme.md** (`readme.md`) — 189 outbound dependencies
3. **object.d.ts** (`source/internal/object.d.ts`) — 12 outbound dependencies
4. **array-slice.d.ts** (`source/array-slice.d.ts`) — 10 outbound dependencies
5. **merge-deep.d.ts** (`source/merge-deep.d.ts`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `create` **(Compute Cores)** (@ `lint-rules/validate-jsdoc-codeblocks.js`) -> Impact: **34.4** | LOC: 95
- `TSTypeAliasDeclaration` **(Compute Cores)** (@ `lint-rules/validate-jsdoc-codeblocks.js`) -> Impact: **32.2** | LOC: 78
- `create` **(Compute Cores)** (@ `lint-rules/require-exported-types.js`) -> Impact: **31.0** | LOC: 111
- `validateTwoslashTypes` **(Many-Argument Workhorses)** (@ `lint-rules/validate-jsdoc-codeblocks.js`) -> Impact: **28.8** | LOC: 84
- `createTypeAwareRuleTester` **(Defensive Guards)** (@ `lint-rules/test-utils.js`) -> Impact: **25.1** | LOC: 51
- `postprocess` **(Many-Argument Workhorses)** (@ `lint-processors/jsdoc-codeblocks.js`) -> Impact: **23.8** | LOC: 61
  * *Intent:* /** */
- `extractTypeFromQuickInfo` **(Callbacks & Closures)** (@ `lint-rules/validate-jsdoc-codeblocks.js`) -> Impact: **21.4** | LOC: 32
- `normalizeType` **(Callbacks & Closures)** (@ `lint-rules/validate-jsdoc-codeblocks.js`) -> Impact: **20.4** | LOC: 62
- `preprocess` **(Compute Cores)** (@ `lint-processors/jsdoc-codeblocks.js`) -> Impact: **20.0** | LOC: 54
  * *Intent:* /** */
- `visit` **(Callbacks & Closures)** (@ `lint-rules/validate-jsdoc-codeblocks.js`) -> Impact: **14.7** | LOC: 40

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 9 | 5073.37 | 0.5% | 0.0% |
| `test-d` | 183 | 2610.97 | 5.05% | 4.58% |
| `lint-rules` | 11 | 471.02 | 5.81% | 0.0% |
| `lint-processors` | 2 | 424.93 | 19.05% | 0.0% |
| `test-d/internal` | 22 | 334.0 | 3.3% | 1.66% |
| `source` | 191 | 158.33 | 3.2% | 0.94% |
| `.github/workflows` | 4 | 44.82 | 2.96% | 0.0% |
| `.github/ISSUE_TEMPLATE` | 3 | 31.8 | 0.99% | 33.28% |
| `.github` | 5 | 28.88 | 0.0% | 0.0% |
| `source/internal` | 10 | 11.55 | 4.71% | 1.65% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `test-d/observable-like.ts` -> **99.9925%** Exposure
- `test-d/abstract-class.ts` -> **99.9237%** Exposure
- `.github/ISSUE_TEMPLATE/2 bug report.yml` -> **99.8499%** Exposure
- `test-d/exact.ts` -> **99.4814%** Exposure
- `test-d/set-parameter-type.ts` -> **88.0797%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lint-processors/jsdoc-codeblocks.js` -> **99.9997%** Exposure
- `test-d/multidimensional-readonly-array.ts` -> **99.8341%** Exposure
- `test-d/multidimensional-array.ts` -> **99.6316%** Exposure
- `lint-rules/validate-jsdoc-codeblocks.js` -> **96.934%** Exposure
- `test-d/empty-object.ts` -> **91.6827%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test-d/exact.ts` -> **0** Orphaned Functions | **13** Duplicates
- `test-d/abstract-class.ts` -> **1** Orphaned Functions | **2** Duplicates
- `test-d/observable-like.ts` -> **1** Orphaned Functions | **2** Duplicates
- `test-d/require-all-or-none.ts` -> **3** Orphaned Functions | **0** Duplicates
- `test-d/require-exactly-one.ts` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `423` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lint-processors/jsdoc-codeblocks.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.414)
- **Top Global Matches:** file_cluster_2: 2.414, file_cluster_17: 4.885, file_cluster_10: 5.728
- **Magnitude:** 327.99 | **LOC:** 1482 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.3%), Concurrency Surface (formerly Concurrency) (16.9%), Complexity Load (formerly Cognitive Load) (2.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 15`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test-utils.js, eslint, promises, node:path, node:test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lint-rules/validate-jsdoc-codeblocks.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.94)
- **Top Global Matches:** file_cluster_6: 6.94, file_cluster_4: 9.019, file_cluster_9: 16.049
- **Magnitude:** 246.36 | **LOC:** 421 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.264; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.0%), Guard Balance (formerly Safety Score) (54.4%), Connectivity (formerly Api Exposure) (28.0%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Compute Cores)** (Impact: 34.4)
  * `TSTypeAliasDeclaration` **(Compute Cores)** (Impact: 32.2)
  * `validateTwoslashTypes` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `extractTypeFromQuickInfo` **(Callbacks & Closures)** (Impact: 21.4)
  * `normalizeType` **(Callbacks & Closures)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.264
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004505
  * `Imports (Out-Degree: 0):` vfs, node:path, typescript
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lint-processors/jsdoc-codeblocks.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.555)
- **Top Global Matches:** file_cluster_9: 5.555, file_cluster_15: 9.285, file_cluster_16: 9.824
- **Magnitude:** 96.94 | **LOC:** 173 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 1.607; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.7%), Complexity Load (formerly Cognitive Load) (35.6%), Connectivity (formerly Api Exposure) (32.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `postprocess` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* /** */
  * `preprocess` **(Compute Cores)** (Impact: 20.0)
    * *Intent:* /** */
  * `indentsUptoIndex` **(Compute Cores)** (Impact: 9.1)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.607
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004505
  * `Imports (Out-Degree: 0):` parser
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lint-rules/test-utils.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.583)
- **Top Global Matches:** file_cluster_10: 5.583, file_cluster_15: 7.857, file_cluster_2: 8.152
- **Magnitude:** 63.5 | **LOC:** 314 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 3.206; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (60.0%), Dead Code Surface (formerly Dead Code) (6.2%), Complexity Load (formerly Cognitive Load) (5.0%), Test Surface (formerly Verification) (2.5%)
- **Documentation Coverage:** 11.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createTypeAwareRuleTester` **(Defensive Guards)** (Impact: 25.1)
  * `errorAt` **(Callbacks & Closures)** (Impact: 7.9)
    * *Intent:* */
  * `writeFixture` **(Defensive Guards)** (Impact: 3.7)
  * `createRuleTester` **(Callbacks & Closures)** (Impact: 2.6)
  * `fence` **(Callbacks & Closures)** (Impact: 2.0)
    * *Intent:* */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 11`
* *Risk/State:* Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 11`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.206
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.013514
  * `Imports (Out-Degree: 0):` parser, dedent, eslint, node:fs, node:os, node:path
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `lint-rules/require-exported-types.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.788)
- **Top Global Matches:** file_cluster_3: 6.788, file_cluster_8: 21.017, file_cluster_6: 33.89
- **Magnitude:** 54.24 | **LOC:** 143 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 1.264; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (75.6%), Guard Balance (formerly Safety Score) (49.5%), Connectivity (formerly Api Exposure) (27.0%), Complexity Load (formerly Cognitive Load) (14.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Compute Cores)** (Impact: 31.0)
  * `checkExportedType` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* // Helper function to check exported type/interface
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.264
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004505
  * `Imports (Out-Degree: 0):` node:fs, node:path
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test-d/exact.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.573)
- **Top Global Matches:** file_cluster_0: 5.573, file_cluster_10: 7.326, file_cluster_2: 7.615
- **Magnitude:** 38.38 | **LOC:** 556 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.3%), Complexity Load (formerly Cognitive Load) (5.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `function_` **(Generic / Templated Code)** (Impact: 1.5)
  * `function_` **(Generic / Templated Code)** (Impact: 1.5)
  * `function_` **(Generic / Templated Code)** (Impact: 1.5)
  * `function_` **(Generic / Templated Code)** (Impact: 1.5)
  * `function_` **(Generic / Templated Code)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* Duplicated Logic `duplicate_logic: 13`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lint-rules/validate-jsdoc-codeblocks.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.653)
- **Top Global Matches:** file_cluster_2: 5.653, file_cluster_10: 6.982, file_cluster_17: 7.437
- **Magnitude:** 35.04 | **LOC:** 1793 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (35.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `invalidCodeblockErrorAt` **(Callbacks & Closures)** (Impact: 1.5)
  * `incorrectTwoslashTypeErrorAt` **(Callbacks & Closures)** (Impact: 1.5)
  * `incorrectTwoslashFormatErrorAt` **(Callbacks & Closures)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` test-utils.js, validate-jsdoc-codeblocks.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/partial-deep.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.277)
- **Top Global Matches:** file_cluster_5: 9.277, file_cluster_14: 9.282, file_cluster_7: 9.962
- **Magnitude:** 28.28 | **LOC:** 138 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Mutation Surface (formerly State Flux) (42.7%), Complexity Load (formerly Cognitive Load) (17.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 5`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lint-rules/require-export.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.584)
- **Top Global Matches:** file_cluster_15: 5.584, file_cluster_16: 7.902, file_cluster_2: 7.904
- **Magnitude:** 26.8 | **LOC:** 47 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 1.264; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.0%), Mutation Surface (formerly State Flux) (50.0%), Connectivity (formerly Api Exposure) (49.9%), Complexity Load (formerly Cognitive Load) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Compute Cores)** (Impact: 11.4)
  * `ExportNamedDeclaration` **(State Mutators)** (Impact: 6.0)
  * `fix` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.264
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004505
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test-d/abstract-class.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.964)
- **Top Global Matches:** file_cluster_0: 5.964, file_cluster_11: 9.165, file_cluster_15: 10.07
- **Magnitude:** 24.54 | **LOC:** 92 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (51.0%), Mutation Surface (formerly State Flux) (24.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Parameter Forwarders)** (Impact: 2.0)
  * `withBar` **(Generic / Templated Code)** (Impact: 1.8)
  * `constructor` **(Parameter Forwarders)** (Impact: 1.6)
  * `functionReceivingAbsClass` **(Generic / Templated Code)** (Impact: 1.6)
  * `constructor` **(State Mutators)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/paths.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.274)
- **Top Global Matches:** file_cluster_0: 6.274, file_cluster_5: 9.329, file_cluster_2: 9.717
- **Magnitude:** 22.84 | **LOC:** 583 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.5%), Complexity Load (formerly Cognitive Load) (7.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` index.d.ts, type.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/required-deep.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 10.354)
- **Top Global Matches:** file_cluster_0: 10.354, file_cluster_17: 13.835, file_cluster_15: 13.893
- **Magnitude:** 22.18 | **LOC:** 86 | **CtrlFlow:** 142.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.6%), Complexity Load (formerly Cognitive Load) (55.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 6`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` index.d.ts, type.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/fixed-length-array.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.269)
- **Top Global Matches:** file_cluster_0: 6.269, file_cluster_2: 9.743, file_cluster_17: 9.972
- **Magnitude:** 21.98 | **LOC:** 87 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (76.9%), Guard Balance (formerly Safety Score) (54.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `readme.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 21.5 | **LOC:** 1075 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **189**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 189):` contributing.md, license-cc0, license-mit, absolute.d.ts, all-extend.d.ts, all-union-fields.d.ts, and-all.d.ts, and.d.ts...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/empty-object.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 4.833)
- **Top Global Matches:** file_cluster_0: 4.833, file_cluster_2: 8.327, file_cluster_13: 8.682
- **Magnitude:** 21.42 | **LOC:** 37 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (54.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/array-reverse.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.997)
- **Top Global Matches:** file_cluster_12: 6.997, file_cluster_5: 8.033, file_cluster_7: 8.169
- **Magnitude:** 20.34 | **LOC:** 300 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.9%), Complexity Load (formerly Cognitive Load) (6.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (3.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` array-reverse.d.ts, int-range.d.ts, tuple-of.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/require-one-or-none.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.977)
- **Top Global Matches:** file_cluster_5: 8.977, file_cluster_7: 10.397, file_cluster_14: 11.112
- **Magnitude:** 19.86 | **LOC:** 133 | **CtrlFlow:** 33.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Debt Markers (formerly Tech Debt) (63.7%), Complexity Load (formerly Cognitive Load) (16.1%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `narrowingTest2` **(Compute Cores)** (Impact: 7.2)
  * `narrowingTest3` **(Compute Cores)** (Impact: 5.5)
  * `narrowingTest` **(Compute Cores)** (Impact: 5.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/conditional-pick-deep.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 4.321)
- **Top Global Matches:** file_cluster_0: 4.321, file_cluster_2: 7.442, file_cluster_13: 7.868
- **Magnitude:** 19.66 | **LOC:** 161 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (18.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.4%), Complexity Load (formerly Cognitive Load) (5.8%), Connectivity (formerly Api Exposure) (2.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/jsonify.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.653)
- **Top Global Matches:** file_cluster_5: 7.653, file_cluster_7: 10.101, file_cluster_12: 10.404
- **Magnitude:** 19.52 | **LOC:** 396 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.3%), Debt Markers (formerly Tech Debt) (10.5%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toJSON` **(Interface Declarations)** (Impact: 1.4)
  * `toJSON` **(Interface Declarations)** (Impact: 1.2)
  * `toJSON` **(Interface Declarations)** (Impact: 1.2)
  * `toJSON` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* // This is intentionally invalid `.toJSON()`. // It is invalid because the result is not assignable ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/object-merge.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.139)
- **Top Global Matches:** file_cluster_12: 7.139, file_cluster_7: 7.85, file_cluster_5: 7.962
- **Magnitude:** 19.42 | **LOC:** 293 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.7%), Complexity Load (formerly Cognitive Load) (11.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (9.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (3.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` object-merge.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/require-at-least-one.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 8.873)
- **Top Global Matches:** file_cluster_14: 8.873, file_cluster_7: 10.302, file_cluster_5: 10.352
- **Magnitude:** 18.98 | **LOC:** 69 | **CtrlFlow:** 51.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Mutation Surface (formerly State Flux) (50.0%), Complexity Load (formerly Cognitive Load) (37.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/multidimensional-readonly-array.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.984)
- **Top Global Matches:** file_cluster_0: 7.984, file_cluster_15: 10.642, file_cluster_2: 11.022
- **Magnitude:** 18.88 | **LOC:** 33 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (55.7%), Complexity Load (formerly Cognitive Load) (33.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createArray` **(Type Conversions)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `xo.config.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.227)
- **Top Global Matches:** file_cluster_2: 2.227, file_cluster_17: 4.259, file_cluster_13: 5.432
- **Magnitude:** 18.88 | **LOC:** 155 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.0%), Complexity Load (formerly Cognitive Load) (4.5%), Connectivity (formerly Api Exposure) (2.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` jsdoc-codeblocks.js, import-path.js, require-export.js, require-exported-types.js, source-files-extension.js, validate-jsdoc-codeblocks.js, typescript-eslint
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-d/structured-cloneable.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.707)
- **Top Global Matches:** file_cluster_0: 6.707, file_cluster_2: 11.073, file_cluster_13: 11.275
- **Magnitude:** 18.42 | **LOC:** 149 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.807; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.9%), Mutation Surface (formerly State Flux) (13.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.807
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` index.d.ts, tsd
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `test-d/exclude-strict.ts` (TYPESCRIPT) | Magnitude: 16.08 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 29), Generics & Type Parameters (generics: 18), Explicit Casts & Conversions (explicit_casts: 17), Variable Declarations (core_var_decl: 11)
- `test-d/numeric.ts` (TYPESCRIPT) | Magnitude: 16.16 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 32), Bitwise Operations (bitwise_ops: 22), Tab Indentation (indent_tabs: 10), Generics & Type Parameters (generics: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `lint-rules/require-export.test.js` (JAVASCRIPT) | Magnitude: 3.4 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 48), Variable Declarations (core_var_decl: 10), PascalCase Names (design_pascal_case: 4), Short Names (design_short_vars: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test-d/readonly-deep.ts` (TYPESCRIPT) | Magnitude: 6.86 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Immutability (const/readonly/final) (immutability_locks: 23), Generics & Type Parameters (generics: 14)
- `test-d/writable-deep.ts` (TYPESCRIPT) | Magnitude: 5.8 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Immutability (const/readonly/final) (immutability_locks: 15), Generics & Type Parameters (generics: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `test-d/is-any.ts` (TYPESCRIPT) | Magnitude: 15.34 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Generics & Type Parameters (generics: 11), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `index.d.ts` (TYPESCRIPT) | Magnitude: 10.51 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 381), Public / Exported Surface (api: 191), Imports & Includes (import: 190), Tab Indentation (indent_tabs: 16)
- `test-d/internal/readonly-keys-of-union.ts` (TYPESCRIPT) | Magnitude: 15.32 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Immutability (const/readonly/final) (immutability_locks: 11), Branches & Conditionals (branch: 6), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test-d/except.ts` (TYPESCRIPT) | Magnitude: 15.4 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Tab Indentation (indent_tabs: 5), Variable Declarations (core_var_decl: 5), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `test-d/partial-deep.ts` (TYPESCRIPT) | Magnitude: 28.28 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Generics & Type Parameters (generics: 24), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test-d/set-required-deep.ts` (TYPESCRIPT) | Magnitude: 16.96 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Branches & Conditionals (branch: 231), Immutability (const/readonly/final) (immutability_locks: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Explicit Casts & Conversions (explicit_casts: 26)
- `test-d/array-tail.ts` (TYPESCRIPT) | Magnitude: 15.64 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 33), Branches & Conditionals (branch: 32), Explicit Casts & Conversions (explicit_casts: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `test-d/pascal-cased-properties-deep.ts` (TYPESCRIPT) | Magnitude: 16.26 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6), Explicit Casts & Conversions (explicit_casts: 6)
- `test-d/partial-on-undefined-deep.ts` (TYPESCRIPT) | Magnitude: 16.72 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 66), Branches & Conditionals (branch: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Immutability (const/readonly/final) (immutability_locks: 4)
- `test-d/kebab-cased-properties-deep.ts` (TYPESCRIPT) | Magnitude: 16.14 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6), Explicit Casts & Conversions (explicit_casts: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lint-processors/jsdoc-codeblocks.test.js` -> **Som Shekhar Mukherjee** (100.0% isolated ownership) | Magnitude: 327.99
- `lint-rules/validate-jsdoc-codeblocks.js` -> **Som Shekhar Mukherjee** (100.0% isolated ownership) | Magnitude: 246.36
- `lint-processors/jsdoc-codeblocks.js` -> **Som Shekhar Mukherjee** (100.0% isolated ownership) | Magnitude: 96.94

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `source/array-splice.d.ts` -> **Severity: 0.003** (Bridge: 0.0001 * Flux: 27.98%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `source/jsonify.d.ts` -> **Severity: 13.874** (Embedded: 0.1734 * Error Risk: 80.0%)
- `source/internal/type.d.ts` -> **Severity: 13.106** (Embedded: 0.2688 * Error Risk: 48.7503%)
- `source/set-required.d.ts` -> **Severity: 12.259** (Embedded: 0.1751 * Error Risk: 70.0%)
- `source/is-literal.d.ts` -> **Severity: 12.088** (Embedded: 0.2469 * Error Risk: 48.9644%)
- `source/tagged.d.ts` -> **Severity: 10.632** (Embedded: 0.2143 * Error Risk: 49.6072%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lint-rules/import-path.js` -> **Severity: 126.4** (Blast Radius: 1.264 * Doc Risk: 100.0%)
- `lint-rules/require-export.js` -> **Severity: 126.4** (Blast Radius: 1.264 * Doc Risk: 100.0%)
- `lint-rules/require-exported-types.js` -> **Severity: 126.4** (Blast Radius: 1.264 * Doc Risk: 100.0%)
- `lint-rules/source-files-extension.js` -> **Severity: 126.4** (Blast Radius: 1.264 * Doc Risk: 100.0%)
- `lint-rules/validate-jsdoc-codeblocks.js` -> **Severity: 110.6** (Blast Radius: 1.264 * Doc Risk: 87.5%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 678 call pairs -- scoped 10.5%, unique 0.0%, ambiguous 1.3%, external 88.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 455 | 6.4% | 0.0% | 0.9% | 92.7% |
| javascript | 223 | 18.8% | 0.0% | 2.2% | 78.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 57 source files by call graph, 0 headers by include count, 388 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lint-rules/test-utils.js` | 6 | 3 | 0 |
| `test-d/single-key-object.ts` | 3 | 0 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| tsd | 203 | 203 | 0 |
| eslint | 3 | 3 | 0 |
| @typescript-eslint/parser | 2 | 2 | 0 |
| expect-type | 2 | 2 | 0 |
| typescript-eslint | 2 | 2 | 0 |
| @typescript/vfs | 1 | 1 | 0 |
| dedent | 1 | 1 | 0 |
| tagged-tag | 1 | 1 | 0 |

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
