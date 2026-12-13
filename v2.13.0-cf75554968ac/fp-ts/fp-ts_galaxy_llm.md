# ARCHITECTURAL_BRIEF: fp-ts
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/gcanti/fp-ts.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 424 analyzed artifact(s), 46881 LOC.
- **Load-bearing artifact:** `src/function.ts` -- 177 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/index.ts` -- pulls in 121 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/pipeable.ts` at magnitude 1021.74 (structural weight, not risk).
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
| Total Artifacts | 431 |
| Analyzed Artifacts (Scanned) | 424 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7 |
| Total LOC | 46881 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 98.4% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2662 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2678 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 15.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9822 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 271 | 46735 | 63.9% |
| MARKDOWN | 139 | 0 | 32.8% |
| JSON | 8 | 84 | 1.9% |
| YAML | 3 | 32 | 0.7% |
| HTML | 1 | 26 | 0.2% |
| CSS | 1 | 4 | 0.2% |
| PLAINTEXT | 1 | 0 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 424 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 42%, Declarative / Non-Code 20%, Generic / Templated Code Files 20%, Callbacks & Closures Files 15%, Parameter Forwarders Files 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 284 | 67.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 140 | 33.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 11222 LOC)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 50.0 | 3.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 21.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.0 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 35.1 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 7.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 98.4 | 7.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 29.3 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 32.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 164 | 32 | 0 | `src/ReadonlyArray.ts` |
| cleanup | 2 | 2 | 0 | `examples/fp-ts-to-the-max-I.ts` |
| guards | 1901 | 162 | 11 | `src/pipeable.ts` |
| danger | 406 | 74 | 2 | `src/Apply.ts` |
| concurrency | 1355 | 48 | 1 | `test/ReaderTaskEither.ts` |
| connectivity | 5518 | 147 | 40 | `src/pipeable.ts` |
| io | 20 | 4 | 0 | `scripts/FileSystem.ts` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 1 | 0 | `scripts/release.ts` |
| time | 38 | 4 | 0 | `test/Date.ts` |
| serialization | 17 | 10 | 0 | `scripts/build.ts` |
| regex | 40 | 24 | 0 | `src/EitherT.ts` |
| events | 56 | 14 | 0 | `perf/Either/sequenceArray.ts` |
| tests | 2018 | 81 | 8 | `test/ReadonlyArray.ts` |
| docs | 4342 | 126 | 32 | `src/ReaderTaskEither.ts` |
| debt | 368 | 72 | 2 | `test/ReaderTaskEither.ts` |
| mutation | 4709 | 203 | 37 | `src/ReadonlyArray.ts` |
| dead_code | 6 | 4 | 0 | `dtslint/Apply.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 28 | 9 | 0 | `src/Random.ts` |
| ui | 3 | 1 | 0 | `code2comment.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `scripts/FileSystem.ts` (Hits: 12)
- `scripts/build.ts` (Hits: 4)
- `scripts/release.ts` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **function.ts** (`src/function.ts`) — 177 inbound connections
2. **Either.ts** (`src/Either.ts`) — 92 inbound connections
3. **util.ts** (`test/util.ts`) — 78 inbound connections
4. **Option.ts** (`src/Option.ts`) — 74 inbound connections
5. **HKT.ts** (`src/HKT.ts`) — 71 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`src/index.ts`) — 121 outbound dependencies
2. **ReadonlyArray.ts** (`src/ReadonlyArray.ts`) — 39 outbound dependencies
3. **Array.ts** (`src/Array.ts`) — 38 outbound dependencies
4. **ReaderTaskEither.ts** (`src/ReaderTaskEither.ts`) — 35 outbound dependencies
5. **StateReaderTaskEither.ts** (`src/StateReaderTaskEither.ts`) — 34 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `pipe` **(Many-Argument Workhorses)** (@ `src/function.ts`) -> Impact: **68.4** | LOC: 39
- `flow` **(Many-Argument Workhorses)** (@ `src/function.ts`) -> Impact: **62.5** | LOC: 49
- `parseType` **(Compute Cores)** (@ `scripts/linter.ts`) -> Impact: **35.6** | LOC: 89
- `pipeable` **(Generic / Templated Code)** (@ `src/pipeable.ts`) -> Impact: **33.9** | LOC: 84
  * *Intent:* /** @deprecated */
- `getTypeArguments` **(Callbacks & Closures)** (@ `scripts/linter.ts`) -> Impact: **27.3** | LOC: 66
- `lintType` **(Compute Cores)** (@ `scripts/linter.ts`) -> Impact: **26.5** | LOC: 45
- `pipeable` **(Generic / Templated Code)** (@ `src/pipeable.ts`) -> Impact: **25.6** | LOC: 31
  * *Intent:* /** * @category zone of death * @since 2.0.0 * @deprecated */
- `pipeable` **(Generic / Templated Code)** (@ `src/pipeable.ts`) -> Impact: **25.6** | LOC: 31
  * *Intent:* /** @deprecated */
- `pipeable` **(Generic / Templated Code)** (@ `src/pipeable.ts`) -> Impact: **25.6** | LOC: 31
  * *Intent:* /** @deprecated */
- `pipeable` **(Generic / Templated Code)** (@ `src/pipeable.ts`) -> Impact: **25.6** | LOC: 31
  * *Intent:* /** @deprecated */

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 123 | 15228.46 | 3.02% | 4.19% |
| `test` | 81 | 3495.2 | 5.47% | 0.0% |
| `docs/modules` | 123 | 1374.2 | 0.0% | 0.0% |
| `dtslint` | 44 | 673.51 | 0.5% | 4.43% |
| `scripts` | 6 | 263.5 | 3.78% | 0.0% |
| `__monolith__` | 12 | 180.56 | 0.34% | 0.0% |
| `examples` | 3 | 91.82 | 5.04% | 0.0% |
| `perf/Task` | 3 | 51.08 | 0.0% | 0.0% |
| `perf/function` | 2 | 34.2 | 27.61% | 0.0% |
| `docs/guides` | 6 | 21.3 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/Show.ts` -> **99.9996%** Exposure
- `src/Semigroup.ts` -> **96.9302%** Exposure
- `dtslint/index.ts` -> **81.7574%** Exposure
- `src/Applicative.ts` -> **66.9324%** Exposure
- `src/Ord.ts` -> **52.1538%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/Set.ts` -> **98.4137%** Exposure
- `src/NonEmptyArray.ts` -> **98.374%** Exposure
- `perf/function/flow.ts` -> **98.2014%** Exposure
- `perf/function/pipe.ts` -> **98.2014%** Exposure
- `src/Show.ts` -> **98.2014%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/ReaderTaskEither.ts` -> **0** Orphaned Functions | **24** Duplicates
- `test/StateReaderTaskEither.ts` -> **0** Orphaned Functions | **20** Duplicates
- `test/IOEither.ts` -> **0** Orphaned Functions | **17** Duplicates
- `test/ReaderTask.ts` -> **0** Orphaned Functions | **17** Duplicates
- `test/TaskOption.ts` -> **0** Orphaned Functions | **16** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `51` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/pipeable.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 11.747)
- **Top Global Matches:** file_cluster_0: 11.747, file_cluster_5: 12.974, file_cluster_10: 15.521
- **Magnitude:** 1021.74 | **LOC:** 2612 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **24**; blast radius 0.886; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.7%), Complexity Load (formerly Cognitive Load) (6.8%)
- **Documentation Coverage:** 75.7009% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pipeable` **(Generic / Templated Code)** (Impact: 33.9)
    * *Intent:* /** @deprecated */
  * `pipeable` **(Generic / Templated Code)** (Impact: 25.6)
    * *Intent:* /** * @category zone of death * @since 2.0.0 * @deprecated */
  * `pipeable` **(Generic / Templated Code)** (Impact: 25.6)
    * *Intent:* /** @deprecated */
  * `pipeable` **(Generic / Templated Code)** (Impact: 25.6)
    * *Intent:* /** @deprecated */
  * `pipeable` **(Generic / Templated Code)** (Impact: 25.6)
    * *Intent:* /** @deprecated */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 2247`, Calls & Signatures With Arguments `args: 1162`, Function Declarations `func_start: 224`, Class / Struct Declarations `class_start: 108`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 313`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 143`, Immutability (const/readonly/final) `immutability_locks: 255`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.886
  * `Betweenness (structural):` 0.000143 | `Closeness (structural):` 0.012158
  * `Imports (Out-Degree: 24):` Alt, Apply, Bifunctor, Chain, Compactable, Contravariant, Either, Extend...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/ReadonlyArray.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.178)
- **Top Global Matches:** file_cluster_0: 8.178, file_cluster_10: 11.963, file_cluster_5: 12.001
- **Magnitude:** 843.1 | **LOC:** 2665 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **46** in-repo importer(s); it depends on **39**; blast radius 4.627; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.1%)
- **Documentation Coverage:** 11.4865% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `union` **(Generic / Templated Code)** (Impact: 10.5)
  * `elem` **(Generic / Templated Code)** (Impact: 9.3)
  * `takeLeftWhile` **(Generic / Templated Code)** (Impact: 7.7)
  * `unfold` **(Generic / Templated Code)** (Impact: 7.7)
    * *Intent:* /** * @since 2.6.6 */
  * `lookup` **(Generic / Templated Code)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 777`, Calls & Signatures With Arguments `args: 382`, Function Declarations `func_start: 162`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 15`
* *Architecture:* Public / Exported Surface `api: 202`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 170`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.627
  * `Betweenness (structural):` 0.005638 | `Closeness (structural):` 0.111207
  * `Imports (Out-Degree: 39):` Alt, Alternative, Applicative, Apply, Chain, ChainRec, Compactable, Either...
  * `Imported By (In-Degree: 46):` (Excluded from Brief to save tokens)

### `src/ReadonlyRecord.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.648)
- **Top Global Matches:** file_cluster_0: 7.648, file_cluster_10: 11.098, file_cluster_5: 11.67
- **Magnitude:** 709.94 | **LOC:** 2297 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **27**; blast radius 19.364; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (62.4%), Guard Balance (formerly Safety Score) (53.0%)
- **Documentation Coverage:** 21.7391% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `union` **(Generic / Templated Code)** (Impact: 12.6)
    * *Intent:* * It uses the `concat` function of the provided `Magma` to * combine the elements with the same key....
  * `concat` **(Compute Cores)** (Impact: 11.1)
  * `difference` **(Generic / Templated Code)** (Impact: 11.0)
    * *Intent:* * Difference between two `ReadonlyRecord`s. * Takes two `ReadonlyRecord`s and produces a `ReadonlyRe...
  * `isSubrecord` **(Callbacks & Closures)** (Impact: 10.8)
  * `partitionMapWithIndex` **(Generic / Templated Code)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 780`, Calls & Signatures With Arguments `args: 382`, Function Declarations `func_start: 150`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 166`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 107`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.364
  * `Betweenness (structural):` 0.010459 | `Closeness (structural):` 0.239433
  * `Imports (Out-Degree: 27):` Applicative, Compactable, Either, Eq, Filterable, FilterableWithIndex, Foldable, FoldableWithIndex...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/Array.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.703)
- **Top Global Matches:** file_cluster_0: 8.703, file_cluster_5: 11.317, file_cluster_10: 12.557
- **Magnitude:** 665.94 | **LOC:** 3021 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **38**; blast radius 1.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (99.5%), Mutation Surface (formerly State Flux) (88.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.2%)
- **Documentation Coverage:** 13.6752% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `union` **(Generic / Templated Code)** (Impact: 10.6)
  * `unfold` **(Generic / Templated Code)** (Impact: 7.7)
    * *Intent:* * @example * import { unfold } from 'fp-ts/Array' * import { option } from 'fp-ts' * * const f = (n:...
  * `partitionMapWithIndex` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* * @example * import { partitionMapWithIndex } from 'fp-ts/Array' * import { Either, left, right } fr...
  * `separate` **(Generic / Templated Code)** (Impact: 6.3)
    * *Intent:* * one containing all the left values and one containing all the right values. * * @example * import ...
  * `intersection` **(Generic / Templated Code)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 715`, Calls & Signatures With Arguments `args: 351`, Function Declarations `func_start: 131`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 35`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 193`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 167`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.37
  * `Betweenness (structural):` 0.001142 | `Closeness (structural):` 0.03026
  * `Imports (Out-Degree: 38):` Alt, Alternative, Applicative, Apply, Chain, ChainRec, Compactable, Either...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/ReadonlyMap.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.723)
- **Top Global Matches:** file_cluster_0: 8.723, file_cluster_5: 9.155, file_cluster_12: 11.679
- **Magnitude:** 515.48 | **LOC:** 1217 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **26**; blast radius 0.891; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.3%), Connectivity (formerly Api Exposure) (82.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.8%)
- **Documentation Coverage:** 23.3533% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `union` **(Generic / Templated Code)** (Impact: 15.6)
    * *Intent:* // ------------------------------------------------------------------------------------- // utils //...
  * `isSubmap` **(Generic / Templated Code)** (Impact: 15.0)
  * `getMonoid` **(Generic / Templated Code)** (Impact: 11.7)
    * *Intent:* /** * Gets `Monoid` instance for Maps given `Semigroup` instance for their values * * @category inst...
  * `concat` **(Compute Cores)** (Impact: 11.4)
  * `difference` **(Generic / Templated Code)** (Impact: 11.4)
    * *Intent:* /** * @since 2.11.0 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 480`, Calls & Signatures With Arguments `args: 226`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 36`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 83`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 66`, Immutability (const/readonly/final) `immutability_locks: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.891
  * `Betweenness (structural):` 0.000154 | `Closeness (structural):` 0.011584
  * `Imports (Out-Degree: 26):` Applicative, Compactable, Either, Eq, Filterable, FilterableWithIndex, Foldable, FoldableWithIndex...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/EitherT.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 10.304)
- **Top Global Matches:** file_cluster_0: 10.304, file_cluster_10: 14.201, file_cluster_5: 14.29
- **Magnitude:** 508.56 | **LOC:** 949 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **10**; blast radius 1.086; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (2.4%)
- **Documentation Coverage:** 68.6275% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tapError` **(Generic / Templated Code)** (Impact: 3.3)
    * *Intent:* /** @internal */
  * `flatMap` **(Generic / Templated Code)** (Impact: 3.1)
    * *Intent:* /** @internal */
  * `alt` **(Generic / Templated Code)** (Impact: 3.1)
  * `orElse` **(Generic / Templated Code)** (Impact: 3.1)
  * `getEitherM` **(Generic / Templated Code)** (Impact: 2.8)
    * *Intent:* /** @deprecated */ /* istanbul ignore next */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 935`, Calls & Signatures With Arguments `args: 556`, Function Declarations `func_start: 183`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 180`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 49`, Immutability (const/readonly/final) `immutability_locks: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.086
  * `Betweenness (structural):` 4.7e-05 | `Closeness (structural):` 0.050856
  * `Imports (Out-Degree: 10):` Applicative, Apply, Chain, Either, Functor, HKT, Monad, Pointed...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/ReadonlyNonEmptyArray.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.895)
- **Top Global Matches:** file_cluster_0: 7.895, file_cluster_5: 11.401, file_cluster_10: 11.901
- **Magnitude:** 484.6 | **LOC:** 1498 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **53** in-repo importer(s); it depends on **27**; blast radius 11.637; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (96.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.1%)
- **Documentation Coverage:** 10.8108% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `group` **(Generic / Templated Code)** (Impact: 8.2)
  * `rotate` **(Generic / Templated Code)** (Impact: 7.8)
    * *Intent:* /** * Rotate a `ReadonlyNonEmptyArray` by `n` steps. * * @example * import { rotate } from 'fp-ts/Re...
  * `unsafeUpdateAt` **(Generic / Templated Code)** (Impact: 6.5)
    * *Intent:* /** * @internal */
  * `uniq` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /** * Remove duplicates from a `ReadonlyNonEmptyArray`, keeping the first occurrence of an element. ...
  * `groupBy` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /** * Splits an array into sub-non-empty-arrays stored in an object, based on the result of calling ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 444`, Calls & Signatures With Arguments `args: 205`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 128`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 116`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.637
  * `Betweenness (structural):` 0.008882 | `Closeness (structural):` 0.274133
  * `Imports (Out-Degree: 27):` Alt, Applicative, Apply, Chain, Comonad, Endomorphism, Eq, Extend...
  * `Imported By (In-Degree: 53):` (Excluded from Brief to save tokens)

### `src/NonEmptyArray.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.11)
- **Top Global Matches:** file_cluster_0: 8.11, file_cluster_5: 11.504, file_cluster_10: 12.071
- **Magnitude:** 447.58 | **LOC:** 1408 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **26**; blast radius 6.8; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (98.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.2%)
- **Documentation Coverage:** 7.362% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `group` **(Generic / Templated Code)** (Impact: 8.2)
  * `rotate` **(Generic / Templated Code)** (Impact: 7.8)
    * *Intent:* /** * Rotate a `NonEmptyArray` by `n` steps. * * @example * import { rotate } from 'fp-ts/NonEmptyAr...
  * `uniq` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /** * Remove duplicates from a `NonEmptyArray`, keeping the first occurrence of an element. * * @exa...
  * `groupBy` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /** * Splits an array into sub-non-empty-arrays stored in an object, based on the result of calling ...
  * `zip` **(Generic / Templated Code)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 433`, Calls & Signatures With Arguments `args: 204`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 127`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 116`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.8
  * `Betweenness (structural):` 0.003043 | `Closeness (structural):` 0.252624
  * `Imports (Out-Degree: 26):` Alt, Applicative, Apply, Chain, Comonad, Endomorphism, Eq, Extend...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `test/ReaderTaskEither.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.87)
- **Top Global Matches:** file_cluster_10: 5.87, file_cluster_15: 9.975, file_cluster_13: 9.976
- **Magnitude:** 439.46 | **LOC:** 841 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.697; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.8%), Guard Balance (formerly Safety Score) (42.8%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Async & Concurrency (weighted view):* 345
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 445`, Calls & Signatures With Arguments `args: 225`, Function Declarations `func_start: 148`
* *Risk/State:* State Mutation `state_mutation: 12`, Duplicated Logic `duplicate_logic: 24`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 285`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 116`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.697
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` Apply, Either, IO, IOEither, Option, Reader, ReaderEither, ReaderIO...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/TaskEither.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.475)
- **Top Global Matches:** file_cluster_10: 5.475, file_cluster_13: 9.751, file_cluster_15: 9.805
- **Magnitude:** 412.22 | **LOC:** 920 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.697; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.7%), Guard Balance (formerly Safety Score) (44.0%), Connectivity (formerly Api Exposure) (13.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `api1` **(Callbacks & Closures)** (Impact: 3.6)
  * `api2` **(Callbacks & Closures)** (Impact: 3.6)
  * `api3` **(Callbacks & Closures)** (Impact: 3.6)
  * `api` **(Callbacks & Closures)** (Impact: 3.0)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Async & Concurrency (weighted view):* 330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 122`
* *Risk/State:* State Mutation `state_mutation: 12`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 270`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 103`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.697
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` Apply, Either, IO, IOEither, Monoid, Option, ReadonlyArray, ReadonlyNonEmptyArray...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/OptionT.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.968)
- **Top Global Matches:** file_cluster_0: 9.968, file_cluster_10: 14.089, file_cluster_5: 14.222
- **Magnitude:** 410.92 | **LOC:** 696 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 0.927; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (16.8%)
- **Documentation Coverage:** 71.7172% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getOptionM` **(Generic / Templated Code)** (Impact: 2.5)
    * *Intent:* /** @deprecated */
  * `fold` **(Parameter Forwarders)** (Impact: 2.0)
  * `fromPredicate` **(Generic / Templated Code)** (Impact: 1.9)
  * `flatMap` **(Generic / Templated Code)** (Impact: 1.9)
    * *Intent:* /** @internal */
  * `fromNullableK` **(Generic / Templated Code)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 763`, Calls & Signatures With Arguments `args: 439`, Function Declarations `func_start: 152`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 152`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.927
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.030706
  * `Imports (Out-Degree: 12):` Applicative, Apply, Chain, Either, Functor, HKT, Monad, Option...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/Apply.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.114)
- **Top Global Matches:** file_cluster_5: 11.114, file_cluster_7: 15.314, file_cluster_12: 15.93
- **Magnitude:** 370.46 | **LOC:** 714 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **5**; blast radius 13.228; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (22.2%)
- **Documentation Coverage:** 89.5833% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getRecordConstructor` **(Callbacks & Closures)** (Impact: 14.6)
  * `curried` **(Callbacks & Closures)** (Impact: 6.5)
  * `apS` **(Generic / Templated Code)** (Impact: 3.5)
  * `sequenceT` **(Generic / Templated Code)** (Impact: 3.4)
  * `sequenceS` **(Generic / Templated Code)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 598`, Calls & Signatures With Arguments `args: 317`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 100`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.228
  * `Betweenness (structural):` 0.001518 | `Closeness (structural):` 0.269735
  * `Imports (Out-Degree: 5):` Functor, HKT, Semigroup, function, internal
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `src/function.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.032)
- **Top Global Matches:** file_cluster_5: 8.032, file_cluster_12: 10.107, file_cluster_0: 10.746
- **Magnitude:** 365.88 | **LOC:** 806 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **177** in-repo importer(s); it depends on **5**; blast radius 108.641; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.6%), Mutation Surface (formerly State Flux) (13.6%)
- **Documentation Coverage:** 50.8197% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pipe` **(Many-Argument Workhorses)** (Impact: 68.4)
  * `flow` **(Many-Argument Workhorses)** (Impact: 62.5)
  * `pipe` **(Many-Argument Workhorses)** (Impact: 5.7)
  * `pipe` **(Many-Argument Workhorses)** (Impact: 5.6)
  * `pipe` **(Many-Argument Workhorses)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 479`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 108.641
  * `Betweenness (structural):` 0.021651 | `Closeness (structural):` 0.446376
  * `Imports (Out-Degree: 5):` BooleanAlgebra, Monoid, Ring, Semigroup, Semiring
  * `Imported By (In-Degree: 177):` (Excluded from Brief to save tokens)

### `src/Map.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.995)
- **Top Global Matches:** file_cluster_0: 8.995, file_cluster_5: 9.605, file_cluster_12: 12.356
- **Magnitude:** 358.06 | **LOC:** 925 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **25**; blast radius 0.864; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.0%), Connectivity (formerly Api Exposure) (80.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.3%)
- **Documentation Coverage:** 22.4138% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getMonoid` **(Generic / Templated Code)** (Impact: 11.7)
    * *Intent:* /** * Gets `Monoid` instance for Maps given `Semigroup` instance for their values * * @category inst...
  * `concat` **(Compute Cores)** (Impact: 11.4)
  * `lookupWithKey` **(Generic / Templated Code)** (Impact: 9.4)
  * `fromFoldable` **(Generic / Templated Code)** (Impact: 6.7)
  * `upsertAt` **(Generic / Templated Code)** (Impact: 6.6)
    * *Intent:* /** * Insert or replace a key/value pair in a `Map`. * * @since 2.0.0 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 399`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 74`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 62`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.864
  * `Betweenness (structural):` 0.000153 | `Closeness (structural):` 0.007565
  * `Imports (Out-Degree: 25):` Applicative, Compactable, Either, Eq, Filterable, FilterableWithIndex, Foldable, FoldableWithIndex...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Record.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.234)
- **Top Global Matches:** file_cluster_0: 8.234, file_cluster_5: 11.856, file_cluster_10: 12.497
- **Magnitude:** 355.04 | **LOC:** 1805 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **29**; blast radius 0.811; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (83.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.8%), Mutation Surface (formerly State Flux) (16.0%)
- **Documentation Coverage:** 31.7204% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_traverseWithIndex` **(Generic / Templated Code)** (Impact: 5.4)
  * `collect` **(Generic / Templated Code)** (Impact: 5.1)
  * `union` **(Generic / Templated Code)** (Impact: 4.9)
    * *Intent:* * It uses the `concat` function of the provided `Magma` to * combine the elements with the same key....
  * `difference` **(Generic / Templated Code)** (Impact: 4.8)
    * *Intent:* * Difference between two `Record`s. * Takes two `Record`s and produces a `Record` composed by the * ...
  * `intersection` **(Generic / Templated Code)** (Impact: 4.7)
    * *Intent:* * It uses the `concat` function of the provided `Magma` to * combine the elements. * * @example * im...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 575`, Calls & Signatures With Arguments `args: 273`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 131`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 86`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.811
  * `Betweenness (structural):` 9e-05 | `Closeness (structural):` 0.007565
  * `Imports (Out-Degree: 29):` Applicative, Array, Compactable, Either, Eq, Filterable, FilterableWithIndex, Foldable...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Either.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.437)
- **Top Global Matches:** file_cluster_5: 9.437, file_cluster_0: 9.805, file_cluster_12: 12.385
- **Magnitude:** 350.66 | **LOC:** 1854 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **92** in-repo importer(s); it depends on **30**; blast radius 15.96; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Mutation Surface (formerly State Flux) (8.8%)
- **Documentation Coverage:** 16.5049% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFilterable` **(Generic / Templated Code)** (Impact: 14.7)
    * *Intent:* /** * Builds a `Filterable` instance for `Either` given `Monoid` for the left side * * @category fil...
  * `equals` **(Compute Cores)** (Impact: 8.8)
  * `getCompactable` **(Generic / Templated Code)** (Impact: 7.8)
    * *Intent:* /** * Builds a `Compactable` instance for `Either` given `Monoid` for the left side. * * @category f...
  * `elem` **(Generic / Templated Code)** (Impact: 7.5)
  * `ap` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 486`, Calls & Signatures With Arguments `args: 198`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 117`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 119`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.96
  * `Betweenness (structural):` 0.011227 | `Closeness (structural):` 0.275631
  * `Imports (Out-Degree: 30):` Alt, Applicative, Apply, Bifunctor, Chain, ChainRec, Compactable, Eq...
  * `Imported By (In-Degree: 92):` (Excluded from Brief to save tokens)

### `src/TheseT.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 10.163)
- **Top Global Matches:** file_cluster_0: 10.163, file_cluster_5: 13.113, file_cluster_10: 14.1
- **Magnitude:** 306.78 | **LOC:** 602 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 0.735; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (89.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%)
- **Documentation Coverage:** 66.0377% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getTheseM` **(Generic / Templated Code)** (Impact: 3.6)
    * *Intent:* /** @deprecated */ /* istanbul ignore next */
  * `chain` **(Generic / Templated Code)** (Impact: 2.7)
  * `toTuple` **(Callbacks & Closures)** (Impact: 2.4)
  * `fold` **(Parameter Forwarders)** (Impact: 2.3)
  * `ap` **(Generic / Templated Code)** (Impact: 2.1)
    * *Intent:* /** * @since 2.10.0 */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 595`, Calls & Signatures With Arguments `args: 335`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* Public / Exported Surface `api: 108`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.735
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007388
  * `Imports (Out-Degree: 9):` Apply, Chain, Functor, HKT, Monad, Pointed, Semigroup, These...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/These.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.953)
- **Top Global Matches:** file_cluster_0: 8.953, file_cluster_5: 9.279, file_cluster_12: 11.921
- **Magnitude:** 288.28 | **LOC:** 807 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **25**; blast radius 1.204; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.2%), Mutation Surface (formerly State Flux) (19.8%)
- **Documentation Coverage:** 8.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getSemigroup` **(Generic / Templated Code)** (Impact: 16.7)
    * *Intent:* /** * @category instances * @since 2.0.0 */
  * `concat` **(Compute Cores)** (Impact: 16.5)
  * `ap` **(Compute Cores)** (Impact: 16.5)
  * `getEq` **(Generic / Templated Code)** (Impact: 12.6)
    * *Intent:* /** * @category instances * @since 2.0.0 */
  * `traverseReadonlyNonEmptyArrayWithIndex` **(Generic / Templated Code)** (Impact: 12.6)
    * *Intent:* // ------------------------------------------------------------------------------------- // array ut...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 246`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 58`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.204
  * `Betweenness (structural):` 0.00061 | `Closeness (structural):` 0.017408
  * `Imports (Out-Degree: 25):` Applicative, Apply, Bifunctor, Chain, Either, Eq, Foldable, FromEither...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `test/StateReaderTaskEither.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.66)
- **Top Global Matches:** file_cluster_10: 5.66, file_cluster_13: 9.662, file_cluster_15: 9.688
- **Magnitude:** 284.62 | **LOC:** 652 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.697; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.0%), Guard Balance (formerly Safety Score) (44.0%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `right` **(Callbacks & Closures)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Async & Concurrency (weighted view):* 217
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Duplicated Logic `duplicate_logic: 20`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 172`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 75`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.697
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` Array, Either, IO, IOEither, Option, Reader, ReaderEither, ReaderTaskEither...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ReadonlySet.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.692)
- **Top Global Matches:** file_cluster_0: 7.692, file_cluster_10: 11.593, file_cluster_5: 12.424
- **Magnitude:** 277.9 | **LOC:** 605 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 0.974; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.8%), Connectivity (formerly Api Exposure) (81.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.9%)
- **Documentation Coverage:** 4.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `partitionMap` **(Generic / Templated Code)** (Impact: 13.6)
    * *Intent:* /** * @since 2.5.0 */
  * `separate` **(Generic / Templated Code)** (Impact: 11.7)
    * *Intent:* /** * @since 2.5.0 */
  * `union` **(Generic / Templated Code)** (Impact: 11.1)
  * `intersection` **(Generic / Templated Code)** (Impact: 10.9)
  * `elem` **(Generic / Templated Code)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.974
  * `Betweenness (structural):` 5e-05 | `Closeness (structural):` 0.011584
  * `Imports (Out-Degree: 12):` Either, Eq, Magma, Monoid, Option, Ord, Predicate, Refinement...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/Option.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.674)
- **Top Global Matches:** file_cluster_0: 8.674, file_cluster_10: 12.311, file_cluster_5: 12.941
- **Magnitude:** 277.68 | **LOC:** 1527 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **74** in-repo importer(s); it depends on **31**; blast radius 13.1; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.3%), Mutation Surface (formerly State Flux) (11.1%)
- **Documentation Coverage:** 8.7379% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compare` **(Compute Cores)** (Impact: 8.7)
  * `elem` **(Generic / Templated Code)** (Impact: 7.5)
  * `equals` **(Compute Cores)** (Impact: 7.0)
  * `traverseReadonlyNonEmptyArrayWithIndex` **(Generic / Templated Code)** (Impact: 6.5)
    * *Intent:* // ------------------------------------------------------------------------------------- // array ut...
  * `concat` **(Compute Cores)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 382`, Calls & Signatures With Arguments `args: 169`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 112`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 106`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.1
  * `Betweenness (structural):` 0.00897 | `Closeness (structural):` 0.269255
  * `Imports (Out-Degree: 31):` Alt, Alternative, Applicative, Apply, Chain, Compactable, Either, Eq...
  * `Imported By (In-Degree: 74):` (Excluded from Brief to save tokens)

### `src/ReaderTaskEither.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.919)
- **Top Global Matches:** file_cluster_5: 9.919, file_cluster_0: 10.067, file_cluster_12: 13.028
- **Magnitude:** 266.76 | **LOC:** 2292 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **35**; blast radius 1.679; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.6%), Concurrency Surface (formerly Concurrency) (12.8%)
- **Documentation Coverage:** 17.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `traverseReadonlyArrayWithIndex` **(Generic / Templated Code)** (Impact: 3.1)
    * *Intent:* /** * Equivalent to `ReadonlyArray#traverseWithIndex(ApplicativePar)`. * * @category traversing * @s...
  * `traverseReadonlyArrayWithIndexSeq` **(Generic / Templated Code)** (Impact: 3.1)
    * *Intent:* /** * Equivalent to `ReadonlyArray#traverseWithIndex(ApplicativeSeq)`. * * @category traversing * @s...
  * `bracketW` **(Generic / Templated Code)** (Impact: 2.6)
    * *Intent:* /** * Less strict version of [`bracket`](#bracket). * * @since 2.12.0 */
  * `getFilterable` **(Generic / Templated Code)** (Impact: 2.4)
    * *Intent:* /** * @category filtering * @since 2.10.0 */
  * `bracket` **(Generic / Templated Code)** (Impact: 2.4)
    * *Intent:* // ------------------------------------------------------------------------------------- // utils //...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 784`, Calls & Signatures With Arguments `args: 320`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`
* *Architecture:* Public / Exported Surface `api: 188`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 35`
* *Defense:* Documentation Blocks `doc: 195`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.679
  * `Betweenness (structural):` 0.001203 | `Closeness (structural):` 0.02896
  * `Imports (Out-Degree: 35):` Alt, Applicative, Apply, Bifunctor, Chain, Compactable, Either, EitherT...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/TaskEither.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.59)
- **Top Global Matches:** file_cluster_5: 9.59, file_cluster_0: 10.651, file_cluster_12: 13.045
- **Magnitude:** 263.94 | **LOC:** 1882 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **31**; blast radius 3.729; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.2%), Concurrency Surface (formerly Concurrency) (21.4%)
- **Documentation Coverage:** 29.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `traverseReadonlyNonEmptyArrayWithIndexSeq` **(Callbacks & Closures)** (Impact: 5.2)
    * *Intent:* /** * Equivalent to `ReadonlyArray#traverseWithIndex(ApplicativeSeq)`. * * @category traversing * @s...
  * `cbResolver` **(Callbacks & Closures)** (Impact: 3.5)
  * `taskify` **(Callbacks & Closures)** (Impact: 3.3)
  * `traverseReadonlyArrayWithIndex` **(Generic / Templated Code)** (Impact: 3.1)
    * *Intent:* /** * Equivalent to `ReadonlyArray#traverseWithIndex(ApplicativePar)`. * * @category traversing * @s...
  * `traverseReadonlyArrayWithIndexSeq` **(Generic / Templated Code)** (Impact: 3.1)
    * *Intent:* /** * Equivalent to `ReadonlyArray#traverseWithIndex(ApplicativeSeq)`. * * @category traversing * @s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 637`, Calls & Signatures With Arguments `args: 256`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 152`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 152`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.729
  * `Betweenness (structural):` 0.002748 | `Closeness (structural):` 0.057504
  * `Imports (Out-Degree: 31):` Alt, Applicative, Apply, Bifunctor, Chain, Compactable, Either, EitherT...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `test/TaskOption.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.431)
- **Top Global Matches:** file_cluster_10: 6.431, file_cluster_13: 10.347, file_cluster_15: 10.374
- **Magnitude:** 258.02 | **LOC:** 429 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.697; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (45.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `f` **(Callbacks & Closures)** (Impact: 2.9)
  * `none` **(Callbacks & Closures)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Async & Concurrency (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 62`
* *Risk/State:* State Mutation `state_mutation: 10`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Async & Concurrency `concurrency: 149`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.697
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` Either, IO, Option, ReadonlyArray, ReadonlyNonEmptyArray, Task, TaskEither, TaskOption...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Set.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.236)
- **Top Global Matches:** file_cluster_0: 8.236, file_cluster_5: 11.582, file_cluster_10: 12.316
- **Magnitude:** 214.96 | **LOC:** 495 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 0.914; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.9%), Guard Balance (formerly Safety Score) (56.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `partitionMap` **(Generic / Templated Code)** (Impact: 13.6)
    * *Intent:* /** * @since 2.0.0 */
  * `separate` **(Generic / Templated Code)** (Impact: 11.5)
    * *Intent:* /** * @since 2.0.0 */
  * `union` **(Generic / Templated Code)** (Impact: 11.0)
  * `intersection` **(Generic / Templated Code)** (Impact: 10.8)
  * `partition` **(Generic / Templated Code)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.914
  * `Betweenness (structural):` 6.1e-05 | `Closeness (structural):` 0.007565
  * `Imports (Out-Degree: 13):` Either, Eq, Magma, Monoid, Option, Ord, Predicate, ReadonlySet...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `test/struct.ts` (TYPESCRIPT) | Magnitude: 7.72 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/Eq.ts` (TYPESCRIPT) | Magnitude: 17.58 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 14), Closures & Lambdas (closures: 14)
- `test/index.ts` (TYPESCRIPT) | Magnitude: 11.3 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 7), Closures & Lambdas (closures: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `dtslint/constrained.ts` (TYPESCRIPT) | Magnitude: 68.6 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 132), Public / Exported Surface (api: 52), Variable Declarations (core_var_decl: 52), Imports & Includes (import: 28)
- `src/index.ts` (TYPESCRIPT) | Magnitude: 20.88 | Delta: **0.2** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 123), Documentation Blocks (doc: 122), Imports & Includes (import: 121), Space Indentation (indent_spaces: 121)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `dtslint/pipeable.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 13), Comprehensions & Collection Pipelines (comprehensions: 8), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/ReaderTaskEither.ts` (TYPESCRIPT) | Magnitude: 266.76 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Generics & Type Parameters (generics: 856), Structural Keywords (return/def/void/export) (structural_boundaries: 784), Space Indentation (indent_spaces: 495), Calls & Signatures With Arguments (args: 320)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/Console.ts` (TYPESCRIPT) | Magnitude: 19.28 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), State Mutation (state_mutation: 12), Print / Console Output (debug_prints: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/ReadonlyNonEmptyArray.ts` -> **Severity: 0.859** (Bridge: 0.0089 * Flux: 96.7557%)
- `src/ReadonlyRecord.ts` -> **Severity: 0.652** (Bridge: 0.0105 * Flux: 62.3757%)
- `src/ReadonlyArray.ts` -> **Severity: 0.531** (Bridge: 0.0056 * Flux: 94.1685%)
- `src/Monoid.ts` -> **Severity: 0.303** (Bridge: 0.0101 * Flux: 30.1207%)
- `src/NonEmptyArray.ts` -> **Severity: 0.299** (Bridge: 0.003 * Flux: 98.374%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/HKT.ts` -> **Severity: 26.069** (Embedded: 0.3259 * Error Risk: 80.0%)
- `src/function.ts` -> **Severity: 24.372** (Embedded: 0.4464 * Error Risk: 54.5994%)
- `src/Monoid.ts` -> **Severity: 22.538** (Embedded: 0.3268 * Error Risk: 68.961%)
- `src/Apply.ts` -> **Severity: 21.579** (Embedded: 0.2697 * Error Risk: 80.0%)
- `src/Ring.ts` -> **Severity: 21.09** (Embedded: 0.2636 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/function.ts` -> **Severity: 5521.103** (Blast Radius: 108.641 * Doc Risk: 50.8197%)
- `src/Apply.ts` -> **Severity: 1185.008** (Blast Radius: 13.228 * Doc Risk: 89.5833%)
- `test/util.ts` -> **Severity: 1005.1** (Blast Radius: 10.051 * Doc Risk: 100.0%)
- `src/Functor.ts` -> **Severity: 713.663** (Blast Radius: 16.544 * Doc Risk: 43.1373%)
- `src/BooleanAlgebra.ts` -> **Severity: 657.933** (Blast Radius: 19.738 * Doc Risk: 33.3333%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 8975 call pairs -- scoped 50.9%, unique 0.0%, ambiguous 7.3%, external 41.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 8969 | 50.9% | 0.0% | 7.3% | 41.8% |
| html | 6 | 16.7% | 0.0% | 0.0% | 83.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 163 source files by call graph, 0 headers by include count, 261 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/function.ts` | 156 | 448 | 31 |
| `src/Functor.ts` | 41 (+1 possible) | 5 | 1 |
| `src/Apply.ts` | 36 (+1 possible) | 11 | 5 |
| `src/Chain.ts` | 28 | 6 | 6 |
| `src/Separated.ts` | 25 | 26 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| benchmark | 14 | 14 | 0 |
| fast-check | 3 | 3 | 0 |
| glob | 3 | 3 | 0 |
| ts-morph | 1 | 1 | 0 |
| vite | 1 | 1 | 0 |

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
