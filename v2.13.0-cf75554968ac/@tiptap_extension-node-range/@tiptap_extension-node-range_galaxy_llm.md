# ARCHITECTURAL_BRIEF: @tiptap_extension-node-range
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
- **Scope:** 9 analyzed artifact(s), 308 LOC.
- **Load-bearing artifact:** `package/src/helpers/NodeRangeSelection.ts` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/src/node-range.ts` -- pulls in 6 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/src/node-range.ts` at magnitude 108.48 (structural weight, not risk).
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
| Total Artifacts | 9 |
| Analyzed Artifacts (Scanned) | 9 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 0 |
| Total LOC | 308 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 100.0% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0521 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3155 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 22.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2778 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 7 | 308 | 77.8% |
| MARKDOWN | 1 | 0 | 11.1% |
| PLAINTEXT | 1 | 0 | 11.1% |

## 4.1 SOURCE ENCODINGS
All 9 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 44%, Large Core Modules (3) 22%, Callbacks & Closures Files 11%, Many-Argument Workhorses Files 11%, Parameter Forwarders Files 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 7 | 77.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 22.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 0*


## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 30.8 | 12.5 | 9.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 55.0 | 38.1 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 37.8 | 10.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 24.6 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 3.5 | 61.4 | 27.7 | 20.1 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 46.6 | 47.6 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 85.7 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1 | 1 | 0 | `package/src/node-range.ts` |
| cleanup | 0 | 0 | 0 | - |
| guards | 1 | 1 | 0 | `package/src/helpers/isNodeRangeSelection.ts` |
| danger | 1 | 1 | 0 | `package/src/helpers/NodeRangeSelection.ts` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 32 | 7 | 9 | `package/src/helpers/NodeRangeSelection.ts` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 2 | 1 | 0 | `package/src/node-range.ts` |
| events | 1 | 1 | 0 | `package/src/node-range.ts` |
| tests | 0 | 0 | 0 | - |
| docs | 0 | 0 | 0 | - |
| debt | 0 | 0 | 0 | - |
| mutation | 56 | 5 | 11 | `package/src/node-range.ts` |
| dead_code | 2 | 2 | 1 | `package/src/helpers/getNodeRangeDecorations.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 3 | 2 | 1 | `package/src/helpers/NodeRangeSelection.ts` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/LICENSE.md` (Hits: 0)
- `package/package.json` (Hits: 0)
- `package/src/helpers/NodeRangeBookmark.ts` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **NodeRangeSelection.ts** (`package/src/helpers/NodeRangeSelection.ts`) — 4 inbound connections
2. **getSelectionRanges.ts** (`package/src/helpers/getSelectionRanges.ts`) — 3 inbound connections
3. **getNodeRangeDecorations.ts** (`package/src/helpers/getNodeRangeDecorations.ts`) — 2 inbound connections
4. **isNodeRangeSelection.ts** (`package/src/helpers/isNodeRangeSelection.ts`) — 2 inbound connections
5. **NodeRangeBookmark.ts** (`package/src/helpers/NodeRangeBookmark.ts`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **node-range.ts** (`package/src/node-range.ts`) — 6 outbound dependencies
2. **NodeRangeSelection.ts** (`package/src/helpers/NodeRangeSelection.ts`) — 5 outbound dependencies
3. **index.ts** (`package/src/index.ts`) — 5 outbound dependencies
4. **NodeRangeBookmark.ts** (`package/src/helpers/NodeRangeBookmark.ts`) — 3 outbound dependencies
5. **getNodeRangeDecorations.ts** (`package/src/helpers/getNodeRangeDecorations.ts`) — 2 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `mousedown` **(Compute Cores)** (@ `package/src/node-range.ts`) -> Impact: **30.1** | LOC: 48
- `addProseMirrorPlugins` **(I/O & Config Routines)** (@ `package/src/node-range.ts`) -> Impact: **27.6** | LOC: 112
- `constructor` **(Many-Argument Workhorses)** (@ `package/src/helpers/NodeRangeSelection.ts`) -> Impact: **25.7** | LOC: 23
- `getSelectionRanges` **(Many-Argument Workhorses)** (@ `package/src/helpers/getSelectionRanges.ts`) -> Impact: **21.6** | LOC: 31
- `decorations` **(Compute Cores)** (@ `package/src/node-range.ts`) -> Impact: **10.3** | LOC: 36
  * *Intent:* // when selecting some text we want to render some decorations // to preview a `NodeRangeSelection`
- `addKeyboardShortcuts` **(I/O & Config Routines)** (@ `package/src/node-range.ts`) -> Impact: **6.2** | LOC: 64
- `getNodeRangeDecorations` **(Callbacks & Closures)** (@ `package/src/helpers/getNodeRangeDecorations.ts`) -> Impact: **5.5** | LOC: 25
- `create` **(Parameter Forwarders)** (@ `package/src/helpers/NodeRangeSelection.ts`) -> Impact: **5.0** | LOC: 3
- `eq` **(Compute Cores)** (@ `package/src/helpers/NodeRangeSelection.ts`) -> Impact: **4.4** | LOC: 3
- `extendBackwards` **(I/O & Config Routines)** (@ `package/src/helpers/NodeRangeSelection.ts`) -> Impact: **3.8** | LOC: 16

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Parameter Forwarders**: thin, many-argument glue that forwards to other code

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/src` | 2 | 128.12 | 11.35% | 0.0% |
| `package/src/helpers` | 5 | 122.24 | 12.99% | 15.1% |
| `package` | 2 | 2.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/src/helpers/getNodeRangeDecorations.ts` -> **37.7541%** Exposure
- `package/src/helpers/isNodeRangeSelection.ts` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/src/helpers/getSelectionRanges.ts` -> **100.0%** Exposure
- `package/src/node-range.ts` -> **85.2688%** Exposure
- `package/src/helpers/getNodeRangeDecorations.ts` -> **57.5%** Exposure
- `package/src/helpers/NodeRangeSelection.ts` -> **47.5747%** Exposure
- `package/src/helpers/NodeRangeBookmark.ts` -> **35.6529%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/src/helpers/getNodeRangeDecorations.ts` -> **1** Orphaned Functions | **0** Duplicates
- `package/src/helpers/isNodeRangeSelection.ts` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `11` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/src/node-range.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.839)
- **Top Global Matches:** file_cluster_8: 6.839, file_cluster_6: 13.09, file_cluster_4: 21.458
- **Magnitude:** 108.48 | **LOC:** 211 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 60.034; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mousedown` **(Compute Cores)** (Impact: 30.1)
  * `addProseMirrorPlugins` **(I/O & Config Routines)** (Impact: 27.6)
  * `decorations` **(Compute Cores)** (Impact: 10.3)
    * *Intent:* // when selecting some text we want to render some decorations // to preview a `NodeRangeSelection`
  * `addKeyboardShortcuts` **(I/O & Config Routines)** (Impact: 6.2)
  * `attributes` **(Interface Declarations)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 60.034
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.125
  * `Imports (Out-Degree: 4):` NodeRangeSelection.js, getNodeRangeDecorations.js, getSelectionRanges.js, isNodeRangeSelection.js, core, state
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/helpers/NodeRangeSelection.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.563)
- **Top Global Matches:** file_cluster_12: 6.563, file_cluster_15: 7.179, file_cluster_11: 7.604
- **Magnitude:** 67.96 | **LOC:** 116 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 279.107; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (61.4%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `create` **(Parameter Forwarders)** (Impact: 5.0)
  * `eq` **(Compute Cores)** (Impact: 4.4)
  * `extendBackwards` **(I/O & Config Routines)** (Impact: 3.8)
  * `extendForwards` **(I/O & Config Routines)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 279.107
  * `Betweenness (structural):` 0.089286 | `Closeness (structural):` 0.5
  * `Imports (Out-Degree: 2):` NodeRangeBookmark.js, getSelectionRanges.js, model, state, transform
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/src/helpers/getSelectionRanges.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.575)
- **Top Global Matches:** file_cluster_9: 6.575, file_cluster_16: 12.716, file_cluster_15: 12.854
- **Magnitude:** 30.08 | **LOC:** 35 | **CtrlFlow:** 37.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 191.411; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getSelectionRanges` **(Many-Argument Workhorses)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 191.411
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.446429
  * `Imports (Out-Degree: 0):` model, state
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/src/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.011)
- **Top Global Matches:** file_cluster_2: 6.011, file_cluster_17: 6.209, file_cluster_13: 6.638
- **Magnitude:** 19.64 | **LOC:** 10 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 51.311; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.9%), Complexity Load (formerly Cognitive Load) (5.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 51.311
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` NodeRangeSelection.js, getNodeRangeDecorations.js, getSelectionRanges.js, isNodeRangeSelection.js, node-range.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/helpers/NodeRangeBookmark.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.447)
- **Top Global Matches:** file_cluster_15: 6.447, file_cluster_11: 7.541, file_cluster_2: 7.565
- **Magnitude:** 11.58 | **LOC:** 27 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 169.931; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (46.6%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(State Mutators)** (Impact: 1.9)
  * `resolve` **(Parameter Forwarders)** (Impact: 1.7)
  * `map` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 169.931
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.285714
  * `Imports (Out-Degree: 1):` NodeRangeSelection.js, model, transform
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/helpers/getNodeRangeDecorations.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.369)
- **Top Global Matches:** file_cluster_10: 4.369, file_cluster_2: 6.786, file_cluster_15: 7.25
- **Magnitude:** 9.94 | **LOC:** 29 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 72.792; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (57.5%), Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getNodeRangeDecorations` **(Callbacks & Closures)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 72.792
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.25
  * `Imports (Out-Degree: 0):` state, view
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/helpers/isNodeRangeSelection.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.147)
- **Top Global Matches:** file_cluster_15: 7.147, file_cluster_11: 7.362, file_cluster_2: 7.384
- **Magnitude:** 2.68 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 72.792; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%), Connectivity (formerly Api Exposure) (3.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isNodeRangeSelection` **(Defensive Guards)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 72.792
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.25
  * `Imports (Out-Degree: 1):` NodeRangeSelection.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/LICENSE.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 22 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 51.311
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/package.json` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 50 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 51.311
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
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

- `package/src/helpers/NodeRangeSelection.ts` -> **Severity: 4.248** (Bridge: 0.0893 * Flux: 47.5747%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/src/helpers/NodeRangeSelection.ts` -> **Severity: 26.783** (Embedded: 0.5 * Error Risk: 53.5654%)
- `package/src/helpers/getSelectionRanges.ts` -> **Severity: 24.546** (Embedded: 0.4464 * Error Risk: 54.9834%)
- `package/src/helpers/NodeRangeBookmark.ts` -> **Severity: 14.694** (Embedded: 0.2857 * Error Risk: 51.4282%)
- `package/src/helpers/getNodeRangeDecorations.ts` -> **Severity: 13.035** (Embedded: 0.25 * Error Risk: 52.1415%)
- `package/src/node-range.ts` -> **Severity: 6.823** (Embedded: 0.125 * Error Risk: 54.5848%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/src/helpers/NodeRangeSelection.ts` -> **Severity: 27910.7** (Blast Radius: 279.107 * Doc Risk: 100.0%)
- `package/src/helpers/getSelectionRanges.ts` -> **Severity: 19141.1** (Blast Radius: 191.411 * Doc Risk: 100.0%)
- `package/src/helpers/NodeRangeBookmark.ts` -> **Severity: 16993.1** (Blast Radius: 169.931 * Doc Risk: 100.0%)
- `package/src/helpers/getNodeRangeDecorations.ts` -> **Severity: 7279.2** (Blast Radius: 72.792 * Doc Risk: 100.0%)
- `package/src/helpers/isNodeRangeSelection.ts` -> **Severity: 7279.2** (Blast Radius: 72.792 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 56 call pairs -- scoped 42.9%, unique 0.0%, ambiguous 3.6%, external 53.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 56 | 42.9% | 0.0% | 3.6% | 53.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 6 source files by call graph, 0 headers by include count, 3 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/src/helpers/NodeRangeSelection.ts` | 3 | 4 | 9 |
| `package/src/helpers/NodeRangeBookmark.ts` | 2 | 8 | 10 |
| `package/src/helpers/getSelectionRanges.ts` | 2 | 2 | 5 |
| `package/src/helpers/getNodeRangeDecorations.ts` | 1 | 1 | 0 |
| `package/src/helpers/isNodeRangeSelection.ts` | 1 | 3 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @tiptap/pm | 5 | 10 | 0 |
| @tiptap/core | 1 | 1 | 0 |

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
