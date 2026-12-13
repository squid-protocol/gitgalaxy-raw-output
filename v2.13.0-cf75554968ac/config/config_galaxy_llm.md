# ARCHITECTURAL_BRIEF: config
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
- **Scope:** 18 analyzed artifact(s), 1400 LOC.
- **Load-bearing artifact:** `package/lib/util.js` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/util.js` -- pulls in 6 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/util.js` at magnitude 827.02 (structural weight, not risk).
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
| Total Artifacts | 20 |
| Analyzed Artifacts (Scanned) | 18 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2 |
| Total LOC | 1400 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 90.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4938 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4557 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 33.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7045 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 7 | 1226 | 38.9% |
| TYPESCRIPT | 7 | 159 | 38.9% |
| MARKDOWN | 2 | 0 | 11.1% |
| PLAINTEXT | 1 | 0 | 5.6% |
| JSON | 1 | 15 | 5.6% |

## 4.1 SOURCE ENCODINGS
All 18 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 56%, State Mutators Files 22%, Large Core Modules (3) 11%, Callbacks & Closures Files 6%, Parameter Forwarders Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 15 | 83.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 16.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tgz`: 1x Excluded (Explicitly Denied Extension: '.tgz')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 50.0 | 14.1 | 2.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 51.4 | 52.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 33.7 | 9.5 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 23.2 | 2.7 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 43.4 | 18.1 | 9.1 | 5.6 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 25.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 37.5 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.4 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 28.0 | 6.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4 | 4 | 1 | `package/async.js` |
| cleanup | 0 | 0 | 0 | - |
| guards | 49 | 5 | 8 | `package/lib/util.js` |
| danger | 65 | 9 | 6 | `package/types/lib/util.d.ts` |
| concurrency | 22 | 6 | 4 | `package/async.js` |
| connectivity | 76 | 14 | 10 | `package/types/parser.d.ts` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 1 | 1 | 0 | `package/lib/util.js` |
| serialization | 5 | 2 | 0 | `package/lib/config.js` |
| regex | 10 | 3 | 2 | `package/lib/util.js` |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 238 | 13 | 26 | `package/types/lib/util.d.ts` |
| debt | 27 | 4 | 7 | `package/lib/util.js` |
| mutation | 385 | 11 | 55 | `package/lib/util.js` |
| dead_code | 65 | 7 | 12 | `package/types/lib/util.d.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/History.md` (Hits: 0)
- `package/README.md` (Hits: 0)
- `package/async.js` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **util.js** (`package/lib/util.js`) — 4 inbound connections
2. **defer.js** (`package/lib/defer.js`) — 2 inbound connections
3. **config.d.ts** (`package/types/lib/config.d.ts`) — 2 inbound connections
4. **defer.d.ts** (`package/types/lib/defer.d.ts`) — 2 inbound connections
5. **util.d.ts** (`package/types/lib/util.d.ts`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **util.js** (`package/lib/util.js`) — 6 outbound dependencies
2. **async.js** (`package/async.js`) — 2 outbound dependencies
3. **defer.js** (`package/defer.js`) — 2 outbound dependencies
4. **config.js** (`package/lib/config.js`) — 2 outbound dependencies
5. **async.d.ts** (`package/types/async.d.ts`) — 2 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `cloneDeep` **(Many-Argument Workhorses)** (@ `package/lib/util.js`) -> Impact: **64.0** | LOC: 73
  * *Intent:* * * This method is copied from https://github.com/pvorb/node-clone/blob/17eea36140d61d97a9954c53417d0e04a00525d9/clone.js * * Copyright © 2011-2014 Pa...
- `_clone` **(Compute Cores)** (@ `package/lib/util.js`) -> Impact: **46.1** | LOC: 56
  * *Intent:* // recurse this function so we don't reset allParents and allChildren
- `extendDeep` **(Compute Cores)** (@ `package/lib/util.js`) -> Impact: **44.1** | LOC: 50
  * *Intent:* /** * Extend an object, and any object it contains. * * This does not replace deep objects, but dives into them * replacing individual elements instea...
- `makeImmutablePartial` **(Many-Argument Workhorses)** (@ `package/lib/config.js`) -> Impact: **42.5** | LOC: 90
  * *Intent:* * config.util.makeImmutable(myObject); * </pre> * * If not provided, the entire object is marked immutable. * the property to before making immutable....
- `equalsDeep` **(Many-Argument Workhorses)** (@ `package/lib/util.js`) -> Impact: **32.1** | LOC: 43
  * *Intent:* /** * Return true if two objects have equal contents. * */
- `makeImmutable` **(Compute Cores)** (@ `package/lib/util.js`) -> Impact: **30.5** | LOC: 72
  * *Intent:* * * This operation cannot be undone. * * <p>Example:</p> * <pre> * const config = require('config'); * const myObject = {hello:'world'}; * Util.makeIm...
- `_substituteVars` **(Defensive Guards)** (@ `package/lib/util.js`) -> Impact: **27.4** | LOC: 27
- `substituteDeep` **(Defensive Guards)** (@ `package/lib/util.js`) -> Impact: **24.2** | LOC: 34
  * *Intent:* /** * Create a new object patterned after substitutionMap, where: * 1. Terminal string values in substitutionMap are used as keys * 2. To look up valu...
- `loadFileConfigs` **(Compute Cores)** (@ `package/lib/util.js`) -> Impact: **20.0** | LOC: 60
  * *Intent:* * environment variable). Defaults to 'development'. * </p> * * <p> * If the $NODE_APP_INSTANCE environment variable (or --NODE_APP_INSTANCE * command ...
- `setPath` **(Many-Argument Workhorses)** (@ `package/lib/util.js`) -> Impact: **19.1** | LOC: 23
  * *Intent:* /** * Set objects given a path as a string list * */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib` | 3 | 1054.08 | 36.22% | 7.65% |
| `package` | 8 | 349.32 | 10.28% | 1.19% |
| `package/types/lib` | 3 | 7.84 | 5.79% | 99.02% |
| `package/types` | 4 | 4.53 | 0.63% | 43.88% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/types/lib/config.d.ts` -> **100.0%** Exposure
- `package/types/lib/util.d.ts` -> **100.0%** Exposure
- `package/types/parser.d.ts` -> **100.0%** Exposure
- `package/types/lib/defer.d.ts` -> **97.0688%** Exposure
- `package/types/async.d.ts` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/parser.js` -> **100.0%** Exposure
- `package/lib/util.js` -> **99.9988%** Exposure
- `package/async.js` -> **99.9982%** Exposure
- `package/lib/defer.js` -> **99.9665%** Exposure
- `package/lib/config.js` -> **84.4574%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/types/lib/util.d.ts` -> **26** Orphaned Functions | **8** Duplicates
- `package/types/parser.d.ts` -> **20** Orphaned Functions | **0** Duplicates
- `package/types/lib/config.d.ts` -> **12** Orphaned Functions | **0** Duplicates
- `package/types/lib/defer.d.ts` -> **3** Orphaned Functions | **0** Duplicates
- `package/types/async.d.ts` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/util.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.534)
- **Top Global Matches:** file_cluster_4: 5.534, file_cluster_15: 10.602, file_cluster_6: 10.624
- **Magnitude:** 827.02 | **LOC:** 1473 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 110.997; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (73.3%), Guard Balance (formerly Safety Score) (62.3%)
- **Documentation Coverage:** 17.5824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cloneDeep` **(Many-Argument Workhorses)** (Impact: 64.0)
    * *Intent:* * * This method is copied from https://github.com/pvorb/node-clone/blob/17eea36140d61d97a9954c53417d...
  * `_clone` **(Compute Cores)** (Impact: 46.1)
    * *Intent:* // recurse this function so we don't reset allParents and allChildren
  * `extendDeep` **(Compute Cores)** (Impact: 44.1)
    * *Intent:* /** * Extend an object, and any object it contains. * * This does not replace deep objects, but dive...
  * `equalsDeep` **(Many-Argument Workhorses)** (Impact: 32.1)
    * *Intent:* /** * Return true if two objects have equal contents. * */
  * `makeImmutable` **(Compute Cores)** (Impact: 30.5)
    * *Intent:* * * This operation cannot be undone. * * <p>Example:</p> * <pre> * const config = require('config');...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 72 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 85`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 60`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 110.997
  * `Betweenness (structural):` 0.042279 | `Closeness (structural):` 0.235294
  * `Imports (Out-Degree: 3):` async, parser.js, defer.js, fs, os, path
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/parser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.475)
- **Top Global Matches:** file_cluster_15: 6.475, file_cluster_10: 7.41, file_cluster_12: 7.743
- **Magnitude:** 207.42 | **LOC:** 385 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 56.097; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 1.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `yamlParser` **(Defensive Guards)** (Impact: 13.1)
    * *Intent:* /** */
  * `setFilesOrder` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* /** */
  * `coffeeParser` **(Defensive Guards)** (Impact: 6.7)
    * *Intent:* /** */
  * `tsParser` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* /** */
  * `xmlParser` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 37`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 56.097
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.163399
  * `Imports (Out-Degree: 0):` json5
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/config.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.778)
- **Top Global Matches:** file_cluster_4: 6.778, file_cluster_15: 7.817, file_cluster_10: 9.35
- **Magnitude:** 189.38 | **LOC:** 720 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 24.648; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 22.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeImmutablePartial` **(Many-Argument Workhorses)** (Impact: 42.5)
    * *Intent:* * config.util.makeImmutable(myObject); * </pre> * * If not provided, the entire object is marked imm...
  * `runStrictnessChecks` **(Callbacks & Closures)** (Impact: 18.3)
    * *Intent:* /** * Run strictness checks on NODE_ENV and NODE_APP_INSTANCE and throw an error if there's a proble...
  * `attachProtoDeep` **(Compute Cores)** (Impact: 13.5)
    * *Intent:* * This allows you to do anything with CONFIG sub-objects as you can do with * the top-level CONFIG o...
  * `get` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* /** * <p>Get a configuration value</p> * * <p> * This will return the specified property value, thro...
  * `get` **(Many-Argument Workhorses)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.648
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` util.js, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/async.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.458)
- **Top Global Matches:** file_cluster_10: 7.458, file_cluster_11: 9.325, file_cluster_15: 9.536
- **Magnitude:** 94.84 | **LOC:** 92 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 56.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 22.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveAsyncConfigs` **(Callbacks & Closures)** (Impact: 11.2)
    * *Intent:* /** * Do not use `config.get` before executing this method, it will freeze the config object. */
  * `iterate` **(Callbacks & Closures)** (Impact: 10.8)
  * `asyncConfig` **(Callbacks & Closures)** (Impact: 5.6)
    * *Intent:* /** */ /** * the promise will determine a property's value once resolved * can also be a function to...
  * `prepare` **(Callbacks & Closures)** (Impact: 4.5)
  * `registerRelease` **(State Mutators)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 37
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 56.097
  * `Betweenness (structural):` 0.011029 | `Closeness (structural):` 0.134454
  * `Imports (Out-Degree: 2):` defer, util.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/defer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.039)
- **Top Global Matches:** file_cluster_10: 7.039, file_cluster_11: 8.865, file_cluster_15: 9.832
- **Magnitude:** 37.68 | **LOC:** 71 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 76.705; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.3%), Concurrency Surface (formerly Concurrency) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 28.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare` **(Callbacks & Closures)** (Impact: 7.3)
  * `deferConfig` **(Callbacks & Closures)** (Impact: 5.8)
    * *Intent:* /** * Accept a function that we will execute later and return a deferred placeholder. * */
  * `prepare` **(State Mutators)** (Impact: 2.0)
    * *Intent:* /** * Prepare this deferred value for lazy resolution. * */
  * `resolve` **(Interface Declarations)** (Impact: 1.4)
  * `resolve` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 76.705
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.183824
  * `Imports (Out-Degree: 0):` types
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/tsconfig.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.068)
- **Top Global Matches:** file_cluster_2: 2.068, file_cluster_17: 4.915, file_cluster_13: 6.253
- **Magnitude:** 15.3 | **LOC:** 16 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.648
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/History.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 14.22 | **LOC:** 711 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.648
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/defer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.457)
- **Top Global Matches:** file_cluster_10: 4.457, file_cluster_2: 7.737, file_cluster_13: 8.077
- **Magnitude:** 5.84 | **LOC:** 20 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 48.489; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (36.9%), Mutation Surface (formerly State Flux) (31.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deferConfig` **(Callbacks & Closures)** (Impact: 1.7)
    * *Intent:* /** */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.489
  * `Betweenness (structural):` 0.001838 | `Closeness (structural):` 0.104575
  * `Imports (Out-Degree: 2):` defer.js, util.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/raw.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.735)
- **Top Global Matches:** file_cluster_15: 4.735, file_cluster_2: 5.732, file_cluster_11: 6.292
- **Magnitude:** 5.84 | **LOC:** 17 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 24.648; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `raw` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* /** */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.648
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/types/lib/util.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.667)
- **Top Global Matches:** file_cluster_14: 9.667, file_cluster_5: 12.228, file_cluster_7: 12.63
- **Magnitude:** 5.21 | **LOC:** 649 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 94.762; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cloneDeep` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* * @param {object=} prototype Optional prototype for the new object * @return {object} A new object w...
  * `addConfig` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * Add a set of configurations and record the source * * @param {string=} name an entry will be a...
  * `constructor` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* /** * @constructor * @param {LoadOptions=} options - defaults to reading from environment variables ...
  * `makeHidden` **(Compute Cores)** (Impact: 4.0)
    * *Intent:* * const Util = require('config/lib/util.js'); * ... * * // Hide the Amazon S3 credentials * Util.mak...
  * `initParam` **(Generic / Templated Code)** (Impact: 3.5)
    * *Intent:* * <p>Initialize a parameter from the command line or process environment</p> * * <p> * This method l...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 63`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 94.762
  * `Betweenness (structural):` 0.014706 | `Closeness (structural):` 0.163399
  * `Imports (Out-Degree: 2):` parser, defer.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 3.66 | **LOC:** 183 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.648
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/types/parser.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.153)
- **Top Global Matches:** file_cluster_5: 8.153, file_cluster_12: 8.676, file_cluster_7: 8.967
- **Magnitude:** 2.98 | **LOC:** 133 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 114.087; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.8%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setFilesOrder` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* /** * @param {string|string[]} name * @param {number=} newIndex * @returns {string[]} */
  * `getFilesOrder` **(Compute Cores)** (Impact: 2.9)
    * *Intent:* /** * @param {string=} name * @returns {string[] | number} */
  * `parse` **(State Mutators)** (Impact: 1.8)
    * *Intent:* /** * @param {string} filename * @param {string} content * @returns {object | undefined} */
  * `xmlParser` **(State Mutators)** (Impact: 1.8)
    * *Intent:* /** * @param {string} filename * @param {string} content * @returns {object} */
  * `jsParser` **(State Mutators)** (Impact: 1.8)
    * *Intent:* /** * @param {string} filename * @param {string} content * @returns {object} */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 21`
* *Defense:* Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 114.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.192513
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/package.json` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 2.2 | **LOC:** 110 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.648
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/types/lib/config.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 8.811)
- **Top Global Matches:** file_cluster_14: 8.811, file_cluster_5: 12.199, file_cluster_7: 12.27
- **Magnitude:** 2.09 | **LOC:** 369 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 115.683; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeImmutable` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* * const myObject = {hello:'world'}; * config.util.makeImmutable(myObject); * </pre> * * @method make...
  * `loadFileConfigs` **(Generic / Templated Code)** (Impact: 5.2)
    * *Intent:* * * <p> * If the $NODE_APP_INSTANCE environment variable (or --NODE_APP_INSTANCE * command line para...
  * `makeImmutablePartial` **(Encapsulated Accessors)** (Impact: 4.0)
    * *Intent:* * config.util.makeImmutable(myObject); * </pre> * * @method makeImmutable * @protected * @deprecated...
  * `attachProtoDeep` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* * This allows you to do anything with CONFIG sub-objects as you can do with * the top-level CONFIG o...
  * `toObject` **(Compute Cores)** (Impact: 2.9)
    * *Intent:* /** * Returns a new deep copy of the current config object, or any part of the config if provided. *...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 115.683
  * `Betweenness (structural):` 0.022059 | `Closeness (structural):` 0.163399
  * `Imports (Out-Degree: 2):` parser, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/types/async.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.535)
- **Top Global Matches:** file_cluster_5: 11.535, file_cluster_14: 14.123, file_cluster_7: 14.818
- **Magnitude:** 0.68 | **LOC:** 24 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 24.648; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (90.6%), Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asyncConfig` **(Generic / Templated Code)** (Impact: 1.5)
    * *Intent:* /** * @template T * @overload * @param {Promise<T>} promiseOrFunc * @returns {Promise<T>} */
  * `asyncConfig` **(Generic / Templated Code)** (Impact: 1.5)
    * *Intent:* /** * @template T * @overload * @param {(config: Config, original: any) => Promise<T>} promiseOrFunc...
  * `resolveAsyncConfigs` **(Generic / Templated Code)** (Impact: 1.5)
    * *Intent:* /** * Do not use `config.get` before executing this method, it will freeze the config object. * @par...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.648
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` defer, config
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/types/defer.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.393)
- **Top Global Matches:** file_cluster_2: 4.393, file_cluster_17: 5.169, file_cluster_13: 5.666
- **Magnitude:** 0.68 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 35.123; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.123
  * `Betweenness (structural):` 0.003676 | `Closeness (structural):` 0.058824
  * `Imports (Out-Degree: 1):` defer, defer.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/types/lib/defer.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 11.489)
- **Top Global Matches:** file_cluster_14: 11.489, file_cluster_5: 11.723, file_cluster_7: 13.213
- **Magnitude:** 0.54 | **LOC:** 34 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 94.777; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.1%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (28.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare` **(State Mutators)** (Impact: 2.0)
    * *Intent:* /** * Prepare this deferred value for lazy resolution. * * @param {Config} config * @param {any} pro...
  * `deferConfig` **(Generic / Templated Code)** (Impact: 1.5)
    * *Intent:* /** * Accept a function that we will execute later and return a deferred placeholder. * * @template ...
  * `DeferredConfig` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* /** @typedef {import('./config').Config} Config */ /** * Deferred config placeholder. * @constructor...
  * `resolve` **(State Mutators)** (Impact: 1.1)
    * *Intent:* /** * Resolve the deferred value. * * @returns {any} */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 94.777
  * `Betweenness (structural):` 0.018382 | `Closeness (structural):` 0.183824
  * `Imports (Out-Degree: 1):` config
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/types/raw.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.123)
- **Top Global Matches:** file_cluster_14: 7.123, file_cluster_7: 10.568, file_cluster_5: 13.784
- **Magnitude:** 0.19 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 24.648; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `raw` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * @param {any} rawObj * @returns {RawConfig & { resolve: () => any }} */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.648
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/lib/util.js` -> **Severity: 4.228** (Bridge: 0.0423 * Flux: 99.9988%)
- `package/async.js` -> **Severity: 1.103** (Bridge: 0.011 * Flux: 99.9982%)
- `package/types/lib/config.d.ts` -> **Severity: 0.371** (Bridge: 0.0221 * Flux: 16.7982%)
- `package/defer.js` -> **Severity: 0.057** (Bridge: 0.0018 * Flux: 31.0026%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/util.js` -> **Severity: 14.654** (Embedded: 0.2353 * Error Risk: 62.2802%)
- `package/types/lib/config.d.ts` -> **Severity: 13.072** (Embedded: 0.1634 * Error Risk: 80.0%)
- `package/types/lib/util.d.ts` -> **Severity: 13.072** (Embedded: 0.1634 * Error Risk: 80.0%)
- `package/parser.js` -> **Severity: 11.185** (Embedded: 0.1634 * Error Risk: 68.4528%)
- `package/lib/defer.js` -> **Severity: 10.726** (Embedded: 0.1838 * Error Risk: 58.3496%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/defer.js` -> **Severity: 2147.74** (Blast Radius: 76.705 * Doc Risk: 28.0%)
- `package/lib/util.js` -> **Severity: 1951.594** (Blast Radius: 110.997 * Doc Risk: 17.5824%)
- `package/async.js` -> **Severity: 1274.933** (Blast Radius: 56.097 * Doc Risk: 22.7273%)
- `package/lib/config.js` -> **Severity: 560.182** (Blast Radius: 24.648 * Doc Risk: 22.7273%)
- `package/parser.js` -> **Severity: 107.88** (Blast Radius: 56.097 * Doc Risk: 1.9231%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 290 call pairs -- scoped 34.1%, unique 0.0%, ambiguous 2.8%, external 63.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 290 | 34.1% | 0.0% | 2.8% | 63.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 13 source files by call graph, 0 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/lib/util.js` | 4 (+1 possible) | 16 | 23 |
| `package/parser.js` | 1 | 4 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| json5 | 1 | 1 | 0 |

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
