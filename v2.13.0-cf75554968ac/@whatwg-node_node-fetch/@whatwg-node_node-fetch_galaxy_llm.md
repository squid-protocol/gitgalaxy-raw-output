# ARCHITECTURAL_BRIEF: @whatwg-node_node-fetch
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
- **Scope:** 94 analyzed artifact(s), 6351 LOC.
- **Load-bearing artifact:** `package/cjs/utils.js` -- 12 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/cjs/index.js` -- pulls in 18 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/cjs/Body.js` at magnitude 376.72 (structural weight, not risk).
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
| Total Artifacts | 94 |
| Analyzed Artifacts (Scanned) | 94 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 0 |
| Total LOC | 6351 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 100.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7429 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4253 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.581 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 46 | 5551 | 48.9% |
| TYPESCRIPT | 46 | 800 | 48.9% |
| PLAINTEXT | 2 | 0 | 2.1% |

## 4.1 SOURCE ENCODINGS
All 94 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 21%, State Mutators Files 19%, Large Core Modules (3) 15%, Compute Cores Files 13%, Large Core Modules (2) 13%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 92 | 97.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 2.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 0*


## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.1 | 26.4 | 9.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 40.9 | 51.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 36.1 | 12.9 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 16.0 | 2.5 | 80.0 |
| Connectivity (formerly API Exposure) | 1.8 | 91.9 | 28.8 | 14.0 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 25.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 38.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 91.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 10 | 6 | 0 | `package/cjs/fetchCurl.js` |
| cleanup | 60 | 18 | 3 | `package/cjs/ReadableStream.js` |
| guards | 316 | 48 | 10 | `package/cjs/Headers.js` |
| danger | 152 | 59 | 4 | `package/typings/Blob.d.cts` |
| concurrency | 222 | 40 | 8 | `package/cjs/Headers.js` |
| connectivity | 452 | 92 | 12 | `package/cjs/index.js` |
| io | 1 | 1 | 0 | `package/esm/index.js` |
| crypto | 4 | 4 | 0 | `package/cjs/URL.js` |
| ipc | 0 | 0 | 0 | - |
| time | 4 | 4 | 0 | `package/cjs/File.js` |
| serialization | 6 | 6 | 0 | `package/cjs/Blob.js` |
| regex | 4 | 2 | 0 | `package/cjs/fetchCurl.js` |
| events | 70 | 12 | 2 | `package/cjs/Body.js` |
| tests | 0 | 0 | 0 | - |
| docs | 12 | 6 | 0 | `package/typings/Blob.d.cts` |
| debt | 26 | 6 | 0 | `package/typings/Blob.d.cts` |
| mutation | 1255 | 55 | 47 | `package/cjs/Body.js` |
| dead_code | 236 | 46 | 11 | `package/typings/Headers.d.cts` |
| credential | 0 | 0 | 0 | - |
| threat | 5 | 4 | 0 | `package/cjs/index.js` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.2857**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/esm/index.js` (Hits: 1)
- `package/cjs/AbortError.js` (Hits: 0)
- `package/cjs/Blob.js` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **utils.js** (`package/cjs/utils.js`) — 12 inbound connections
2. **utils.js** (`package/esm/utils.js`) — 12 inbound connections
3. **ReadableStream.js** (`package/cjs/ReadableStream.js`) — 5 inbound connections
4. **ReadableStream.js** (`package/esm/ReadableStream.js`) — 5 inbound connections
5. **Blob.d.cts** (`package/typings/Blob.d.cts`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.js** (`package/cjs/index.js`) — 18 outbound dependencies
2. **index.js** (`package/esm/index.js`) — 18 outbound dependencies
3. **index.d.cts** (`package/typings/index.d.cts`) — 18 outbound dependencies
4. **index.d.ts** (`package/typings/index.d.ts`) — 18 outbound dependencies
5. **fetchNodeHttp.js** (`package/cjs/fetchNodeHttp.js`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `constructor` **(Defensive Guards)** (@ `package/cjs/Request.js`) -> Impact: **65.6** | LOC: 64
- `constructor` **(Defensive Guards)** (@ `package/esm/Request.js`) -> Impact: **65.6** | LOC: 64
- `fetchNodeHttp` **(Compute Cores)** (@ `package/cjs/fetchNodeHttp.js`) -> Impact: **64.6** | LOC: 133
- `fetchNodeHttp` **(Compute Cores)** (@ `package/esm/fetchNodeHttp.js`) -> Impact: **64.6** | LOC: 133
- `fetchCurl` **(Defensive Guards)** (@ `package/cjs/fetchCurl.js`) -> Impact: **49.1** | LOC: 134
- `fetchCurl` **(Defensive Guards)** (@ `package/esm/fetchCurl.js`) -> Impact: **49.1** | LOC: 134
- `json` **(Compute Cores)** (@ `package/cjs/Response.js`) -> Impact: **44.3** | LOC: 55
- `json` **(Compute Cores)** (@ `package/esm/Response.js`) -> Impact: **44.3** | LOC: 55
- `processBodyInit` **(Compute Cores)** (@ `package/cjs/Body.js`) -> Impact: **28.2** | LOC: 140
- `processBodyInit` **(Compute Cores)** (@ `package/esm/Body.js`) -> Impact: **28.2** | LOC: 140

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/cjs` | 24 | 2426.06 | 43.83% | 2.64% |
| `package/esm` | 23 | 2323.86 | 40.0% | 2.77% |
| `package/typings` | 46 | 420.94 | 9.84% | 69.49% |
| `package` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/typings/Blob.d.cts` -> **100.0%** Exposure
- `package/typings/Blob.d.ts` -> **100.0%** Exposure
- `package/typings/Body.d.cts` -> **100.0%** Exposure
- `package/typings/Body.d.ts` -> **100.0%** Exposure
- `package/typings/FormData.d.cts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/cjs/Request.js` -> **100.0%** Exposure
- `package/esm/Request.js` -> **100.0%** Exposure
- `package/cjs/Response.js` -> **99.9999%** Exposure
- `package/cjs/TextEncoderDecoder.js` -> **99.9999%** Exposure
- `package/esm/Response.js` -> **99.9999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/typings/Blob.d.cts` -> **12** Orphaned Functions | **8** Duplicates
- `package/typings/Blob.d.ts` -> **12** Orphaned Functions | **8** Duplicates
- `package/typings/Headers.d.cts` -> **16** Orphaned Functions | **0** Duplicates
- `package/typings/Headers.d.ts` -> **16** Orphaned Functions | **0** Duplicates
- `package/typings/IteratorObject.d.cts` -> **15** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `111` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/cjs/Body.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.71)
- **Top Global Matches:** file_cluster_10: 7.71, file_cluster_12: 8.039, file_cluster_11: 8.381
- **Magnitude:** 376.72 | **LOC:** 530 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 11.651; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.7%), Complexity Load (formerly Cognitive Load) (89.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processBodyInit` **(Compute Cores)** (Impact: 28.2)
  * `formData` **(Defensive Guards)** (Impact: 27.9)
  * `handleContentLengthHeader` **(Compute Cores)** (Impact: 15.3)
  * `buffer` **(Callbacks & Closures)** (Impact: 11.2)
  * `get` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 67`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.651
  * `Betweenness (structural):` 0.002583 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 5):` Blob.js, File.js, FormData.js, ReadableStream.js, utils.js, busboy, promise-helpers, node:buffer...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/esm/Body.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.498)
- **Top Global Matches:** file_cluster_10: 7.498, file_cluster_11: 8.19, file_cluster_15: 8.206
- **Magnitude:** 371.64 | **LOC:** 526 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 11.651; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.7%), Complexity Load (formerly Cognitive Load) (89.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processBodyInit` **(Compute Cores)** (Impact: 28.2)
  * `formData` **(Defensive Guards)** (Impact: 27.9)
  * `handleContentLengthHeader` **(Compute Cores)** (Impact: 15.3)
  * `buffer` **(Callbacks & Closures)** (Impact: 11.2)
  * `get` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 65`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.651
  * `Betweenness (structural):` 0.002583 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 5):` Blob.js, File.js, FormData.js, ReadableStream.js, utils.js, busboy, promise-helpers, node:buffer...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/cjs/Blob.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.945)
- **Top Global Matches:** file_cluster_12: 6.945, file_cluster_10: 8.868, file_cluster_15: 8.873
- **Magnitude:** 305.5 | **LOC:** 292 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 13.588; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.2963% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buffer` **(Callbacks & Closures)** (Impact: 17.8)
  * `stream` **(Callbacks & Closures)** (Impact: 13.1)
  * `constructor` **(Defensive Guards)** (Impact: 10.8)
  * `getBlobPartAsBuffer` **(Compute Cores)** (Impact: 10.6)
  * `pull` **(Callbacks & Closures)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.588
  * `Betweenness (structural):` 0.000245 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 2):` ReadableStream.js, utils.js, node:buffer
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/esm/Blob.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.084)
- **Top Global Matches:** file_cluster_12: 7.084, file_cluster_10: 8.548, file_cluster_15: 8.573
- **Magnitude:** 294.26 | **LOC:** 280 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 13.588; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buffer` **(Callbacks & Closures)** (Impact: 17.8)
  * `stream` **(Callbacks & Closures)** (Impact: 13.1)
  * `constructor` **(Defensive Guards)** (Impact: 10.8)
  * `getBlobPartAsBuffer` **(Compute Cores)** (Impact: 10.6)
  * `pull` **(Callbacks & Closures)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.588
  * `Betweenness (structural):` 0.000245 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 2):` ReadableStream.js, utils.js, node:buffer
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/cjs/Headers.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.659)
- **Top Global Matches:** file_cluster_4: 7.659, file_cluster_6: 8.819, file_cluster_15: 14.026
- **Magnitude:** 237.98 | **LOC:** 310 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.651; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.7%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getMap` **(I/O & Config Routines)** (Impact: 27.1)
    * *Intent:* // perf: Build the map of headers lazily, only when we need to access all headers or write to it. //...
  * `_get` **(Defensive Guards)** (Impact: 24.9)
    * *Intent:* // perf: we don't need to build `this.map` for Requests, as we can access the headers directly
  * `set` **(Compute Cores)** (Impact: 18.7)
  * `forEach` **(Callbacks & Closures)** (Impact: 9.9)
  * `append` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.651
  * `Betweenness (structural):` 0.000584 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 1):` IteratorObject.js, node:util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/esm/Headers.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.862)
- **Top Global Matches:** file_cluster_4: 7.862, file_cluster_6: 9.046, file_cluster_15: 13.947
- **Magnitude:** 231.88 | **LOC:** 305 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.651; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.4%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getMap` **(I/O & Config Routines)** (Impact: 27.1)
    * *Intent:* // perf: Build the map of headers lazily, only when we need to access all headers or write to it. //...
  * `_get` **(Defensive Guards)** (Impact: 24.9)
    * *Intent:* // perf: we don't need to build `this.map` for Requests, as we can access the headers directly
  * `set` **(Compute Cores)** (Impact: 18.7)
  * `forEach` **(Callbacks & Closures)** (Impact: 9.9)
  * `append` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.651
  * `Betweenness (structural):` 0.000584 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 1):` IteratorObject.js, node:util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/cjs/ReadableStream.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.369)
- **Top Global Matches:** file_cluster_10: 7.369, file_cluster_12: 7.513, file_cluster_15: 7.993
- **Magnitude:** 213.88 | **LOC:** 246 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 19.7; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (98.9%), Connectivity (formerly Api Exposure) (63.4%), Complexity Load (formerly Cognitive Load) (62.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 23.2)
  * `createController` **(Compute Cores)** (Impact: 15.9)
  * `getReader` **(Callbacks & Closures)** (Impact: 9.1)
  * `enqueue` **(State Mutators)** (Impact: 6.1)
  * `destroy` **(Defensive Guards)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 22
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.7
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.081059
  * `Imports (Out-Degree: 1):` utils.js, promise-helpers, node:buffer, node:events, node:stream, promises
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/esm/ReadableStream.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.943)
- **Top Global Matches:** file_cluster_10: 6.943, file_cluster_15: 7.601, file_cluster_12: 8.156
- **Magnitude:** 210.8 | **LOC:** 242 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 19.7; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Concurrency Surface (formerly Concurrency) (99.0%), Connectivity (formerly Api Exposure) (60.1%), Complexity Load (formerly Cognitive Load) (59.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 23.2)
  * `createController` **(Compute Cores)** (Impact: 15.9)
  * `getReader` **(Callbacks & Closures)** (Impact: 9.1)
  * `enqueue` **(State Mutators)** (Impact: 6.1)
  * `destroy` **(Defensive Guards)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 22
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.7
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.081059
  * `Imports (Out-Degree: 1):` utils.js, promise-helpers, node:buffer, node:events, node:stream, promises
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/cjs/Request.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.273)
- **Top Global Matches:** file_cluster_6: 8.273, file_cluster_4: 9.509, file_cluster_12: 15.857
- **Magnitude:** 169.66 | **LOC:** 129 | **CtrlFlow:** 32.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 7.374; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Guard Balance (formerly Safety Score) (65.4%), Connectivity (formerly Api Exposure) (61.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 65.6)
  * `url` **(I/O & Config Routines)** (Impact: 4.5)
  * `parsedUrl` **(I/O & Config Routines)** (Impact: 4.5)
  * `signal` **(Interface Declarations)** (Impact: 2.2)
  * `isRequest` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.374
  * `Betweenness (structural):` 0.000818 | `Closeness (structural):` 0.032258
  * `Imports (Out-Degree: 3):` Body.js, Headers.js, URL.js, node:http, node:https
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/esm/Request.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.53)
- **Top Global Matches:** file_cluster_6: 8.53, file_cluster_4: 9.63, file_cluster_15: 15.731
- **Magnitude:** 166.58 | **LOC:** 125 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 7.374; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Guard Balance (formerly Safety Score) (64.2%), Connectivity (formerly Api Exposure) (57.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 65.6)
  * `url` **(I/O & Config Routines)** (Impact: 4.5)
  * `parsedUrl` **(I/O & Config Routines)** (Impact: 4.5)
  * `signal` **(Interface Declarations)** (Impact: 2.2)
  * `isRequest` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.374
  * `Betweenness (structural):` 0.000818 | `Closeness (structural):` 0.032258
  * `Imports (Out-Degree: 3):` Body.js, Headers.js, URL.js, node:http, node:https
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/cjs/FormData.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.805)
- **Top Global Matches:** file_cluster_12: 5.805, file_cluster_15: 7.169, file_cluster_11: 7.917
- **Magnitude:** 145.98 | **LOC:** 151 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 7.345; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.4%), Connectivity (formerly Api Exposure) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getStreamFromFormData` **(Defensive Guards)** (Impact: 25.7)
  * `handleNextEntry` **(Compute Cores)** (Impact: 12.8)
  * `pull` **(Callbacks & Closures)** (Impact: 9.5)
  * `append` **(Compute Cores)** (Impact: 6.5)
  * `getNormalizedFile` **(Parameter Forwarders)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.345
  * `Betweenness (structural):` 0.000117 | `Closeness (structural):` 0.035125
  * `Imports (Out-Degree: 2):` IteratorObject.js, ReadableStream.js, node:buffer
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/esm/FormData.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.3)
- **Top Global Matches:** file_cluster_15: 6.3, file_cluster_12: 6.535, file_cluster_11: 7.118
- **Magnitude:** 139.88 | **LOC:** 146 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 7.345; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.6%), Concurrency Surface (formerly Concurrency) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getStreamFromFormData` **(Defensive Guards)** (Impact: 25.7)
  * `handleNextEntry` **(Compute Cores)** (Impact: 12.8)
  * `pull` **(Callbacks & Closures)** (Impact: 9.5)
  * `append` **(Compute Cores)** (Impact: 6.5)
  * `getNormalizedFile` **(Parameter Forwarders)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.345
  * `Betweenness (structural):` 0.000117 | `Closeness (structural):` 0.035125
  * `Imports (Out-Degree: 2):` IteratorObject.js, ReadableStream.js, node:buffer
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/cjs/fetchNodeHttp.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.763)
- **Top Global Matches:** file_cluster_8: 7.763, file_cluster_6: 17.613, file_cluster_3: 20.471
- **Magnitude:** 127.88 | **LOC:** 156 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 5.882; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (75.6%), Complexity Load (formerly Cognitive Load) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetchNodeHttp` **(Compute Cores)** (Impact: 64.6)
  * `getRequestFnForProtocol` **(Compute Cores)** (Impact: 7.5)
  * `onError` **(Callbacks & Closures)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.882
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014337
  * `Imports (Out-Degree: 4):` Request.js, Response.js, URL.js, utils.js, promise-helpers, node:http, node:https, node:stream...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/esm/fetchNodeHttp.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.597)
- **Top Global Matches:** file_cluster_8: 7.597, file_cluster_6: 17.558, file_cluster_3: 20.399
- **Magnitude:** 126.8 | **LOC:** 152 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 5.882; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (76.9%), Complexity Load (formerly Cognitive Load) (68.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetchNodeHttp` **(Compute Cores)** (Impact: 64.6)
  * `getRequestFnForProtocol` **(Compute Cores)** (Impact: 7.5)
  * `onError` **(Callbacks & Closures)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.882
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014337
  * `Imports (Out-Degree: 4):` Request.js, Response.js, URL.js, utils.js, promise-helpers, node:http, node:https, node:stream...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/cjs/Response.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.589)
- **Top Global Matches:** file_cluster_6: 6.589, file_cluster_4: 10.8, file_cluster_8: 15.363
- **Magnitude:** 126.66 | **LOC:** 109 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 9.874; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `json` **(Compute Cores)** (Impact: 44.3)
  * `constructor` **(Defensive Guards)** (Impact: 18.0)
  * `redirect` **(Compute Cores)** (Impact: 5.7)
  * `ok` **(Interface Declarations)** (Impact: 2.1)
  * `error` **(Interface Declarations)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.874
  * `Betweenness (structural):` 0.001636 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 2):` Body.js, Headers.js, node:http
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/esm/Response.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.752)
- **Top Global Matches:** file_cluster_6: 6.752, file_cluster_4: 10.822, file_cluster_8: 15.366
- **Magnitude:** 123.58 | **LOC:** 105 | **CtrlFlow:** 33.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 9.874; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.3%), Connectivity (formerly Api Exposure) (65.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `json` **(Compute Cores)** (Impact: 44.3)
  * `constructor` **(Defensive Guards)** (Impact: 18.0)
  * `redirect` **(Compute Cores)** (Impact: 5.7)
  * `ok` **(Interface Declarations)** (Impact: 2.1)
  * `error` **(Interface Declarations)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.874
  * `Betweenness (structural):` 0.001636 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 2):` Body.js, Headers.js, node:http
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/cjs/IteratorObject.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.768)
- **Top Global Matches:** file_cluster_15: 5.768, file_cluster_12: 6.607, file_cluster_10: 7.303
- **Magnitude:** 110.28 | **LOC:** 135 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 18.39; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.3%), Guard Balance (formerly Safety Score) (63.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flatMap` **(Compute Cores)** (Impact: 9.4)
  * `take` **(Compute Cores)** (Impact: 4.8)
  * `filter` **(Compute Cores)** (Impact: 4.7)
  * `drop` **(Compute Cores)** (Impact: 4.7)
  * `some` **(Compute Cores)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.39
  * `Betweenness (structural):` 0.000187 | `Closeness (structural):` 0.048387
  * `Imports (Out-Degree: 1):` utils.js, disposablestack, node:util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/esm/IteratorObject.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.054)
- **Top Global Matches:** file_cluster_15: 5.054, file_cluster_10: 6.709, file_cluster_11: 7.745
- **Magnitude:** 107.2 | **LOC:** 131 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 18.39; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.6%), Guard Balance (formerly Safety Score) (62.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flatMap` **(Compute Cores)** (Impact: 9.4)
  * `take` **(Compute Cores)** (Impact: 4.8)
  * `filter` **(Compute Cores)** (Impact: 4.7)
  * `drop` **(Compute Cores)** (Impact: 4.7)
  * `some` **(Compute Cores)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.39
  * `Betweenness (structural):` 0.000187 | `Closeness (structural):` 0.048387
  * `Imports (Out-Degree: 1):` utils.js, disposablestack, node:util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/cjs/fetchCurl.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.738)
- **Top Global Matches:** file_cluster_6: 7.738, file_cluster_8: 12.364, file_cluster_4: 14.239
- **Magnitude:** 106.74 | **LOC:** 143 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 5.882; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.4%), Concurrency Surface (formerly Concurrency) (70.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetchCurl` **(Defensive Guards)** (Impact: 49.1)
  * `streamListener` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `errorListener` **(Defensive Guards)** (Impact: 9.3)
  * `onAbort` **(Defensive Guards)** (Impact: 2.5)
  * `endListener` **(Defensive Guards)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.882
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014337
  * `Imports (Out-Degree: 2):` Response.js, utils.js, promise-helpers, node:stream, node:tls
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/esm/fetchCurl.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.615)
- **Top Global Matches:** file_cluster_6: 7.615, file_cluster_8: 12.26, file_cluster_4: 14.193
- **Magnitude:** 105.68 | **LOC:** 140 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 5.882; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (79.3%), Concurrency Surface (formerly Concurrency) (71.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetchCurl` **(Defensive Guards)** (Impact: 49.1)
  * `streamListener` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `errorListener` **(Defensive Guards)** (Impact: 9.3)
  * `onAbort` **(Defensive Guards)** (Impact: 2.5)
  * `endListener` **(Defensive Guards)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.882
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014337
  * `Imports (Out-Degree: 2):` Response.js, utils.js, promise-helpers, node:stream, node:tls
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/cjs/utils.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.411)
- **Top Global Matches:** file_cluster_12: 6.411, file_cluster_7: 8.758, file_cluster_15: 9.161
- **Magnitude:** 93.2 | **LOC:** 126 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **4**; blast radius 71.779; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (91.9%), Guard Balance (formerly Safety Score) (54.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getHeadersObj` **(Compute Cores)** (Impact: 9.0)
  * `pipeThrough` **(Defensive Guards)** (Impact: 7.8)
  * `shouldRedirect` **(Compute Cores)** (Impact: 7.2)
  * `isArrayBufferView` **(Compute Cores)** (Impact: 5.8)
  * `defaultHeadersSerializer` **(Callbacks & Closures)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 71.779
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.149297
  * `Imports (Out-Degree: 0):` promise-helpers, node:events, node:zlib, tslib
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `package/cjs/WritableStream.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.026)
- **Top Global Matches:** file_cluster_10: 7.026, file_cluster_12: 7.303, file_cluster_15: 8.031
- **Magnitude:** 84.68 | **LOC:** 116 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 8.823; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (88.4%), Mutation Surface (formerly State Flux) (85.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 15.4)
  * `write` **(Defensive Guards)** (Impact: 6.9)
  * `getWriter` **(Callbacks & Closures)** (Impact: 6.8)
  * `final` **(Callbacks & Closures)** (Impact: 4.9)
  * `close` **(Callbacks & Closures)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.823
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.033602
  * `Imports (Out-Degree: 1):` utils.js, promise-helpers, node:events, node:stream
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/esm/WritableStream.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.261)
- **Top Global Matches:** file_cluster_10: 6.261, file_cluster_15: 7.435, file_cluster_11: 7.505
- **Magnitude:** 81.6 | **LOC:** 112 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 8.823; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (89.5%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.5%), Connectivity (formerly Api Exposure) (63.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 15.4)
  * `write` **(Defensive Guards)** (Impact: 6.9)
  * `getWriter` **(Callbacks & Closures)** (Impact: 6.8)
  * `final` **(Callbacks & Closures)** (Impact: 4.9)
  * `close` **(Callbacks & Closures)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.823
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.033602
  * `Imports (Out-Degree: 1):` utils.js, promise-helpers, node:events, node:stream
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/esm/utils.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.443)
- **Top Global Matches:** file_cluster_12: 6.443, file_cluster_15: 8.502, file_cluster_10: 9.282
- **Magnitude:** 79.9 | **LOC:** 111 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **3**; blast radius 71.779; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (91.9%), Mutation Surface (formerly State Flux) (85.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getHeadersObj` **(Compute Cores)** (Impact: 9.0)
  * `pipeThrough` **(Defensive Guards)** (Impact: 7.8)
  * `shouldRedirect` **(Compute Cores)** (Impact: 7.2)
  * `isArrayBufferView` **(Compute Cores)** (Impact: 5.8)
  * `defaultHeadersSerializer` **(Callbacks & Closures)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 71.779
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.149297
  * `Imports (Out-Degree: 0):` promise-helpers, node:events, node:zlib
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `package/cjs/TransformStream.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.702)
- **Top Global Matches:** file_cluster_12: 6.702, file_cluster_10: 8.225, file_cluster_11: 8.401
- **Magnitude:** 66.08 | **LOC:** 80 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 12.204; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Connectivity (formerly Api Exposure) (85.5%), Concurrency Surface (formerly Concurrency) (74.6%), Complexity Load (formerly Cognitive Load) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Defensive Guards)** (Impact: 16.0)
  * `write` **(Defensive Guards)** (Impact: 6.9)
  * `final` **(Defensive Guards)** (Impact: 5.1)
  * `enqueue` **(State Mutators)** (Impact: 1.6)
  * `error` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.204
  * `Betweenness (structural):` 0.000771 | `Closeness (structural):` 0.043011
  * `Imports (Out-Degree: 3):` ReadableStream.js, WritableStream.js, utils.js, node:stream
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `package/cjs/ReadableStream.js` (JAVASCRIPT) | Magnitude: 213.88 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Calls & Signatures With Arguments (args: 44), Variable Declarations (core_var_decl: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `package/esm/File.js` (JAVASCRIPT) | Magnitude: 9.42 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 3), Public / Exported Surface (api: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `package/esm/index.js` (JAVASCRIPT) | Magnitude: 33.36 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Public / Exported Surface (api: 18), Imports & Includes (import: 18), File & Network I/O (io: 1)
- `package/typings/index.d.cts` (TYPESCRIPT) | Magnitude: 33.36 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Public / Exported Surface (api: 18), Imports & Includes (import: 18), Explicit Casts & Conversions (explicit_casts: 2)
- `package/typings/index.d.ts` (TYPESCRIPT) | Magnitude: 1.67 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Public / Exported Surface (api: 18), Imports & Includes (import: 18), Explicit Casts & Conversions (explicit_casts: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `package/typings/Blob.d.cts` (TYPESCRIPT) | Magnitude: 56.64 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 23), Function Declarations (func_start: 23)
- `package/typings/Blob.d.ts` (TYPESCRIPT) | Magnitude: 2.83 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 23), Function Declarations (func_start: 23)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/cjs/Body.js` -> **Severity: 0.258** (Bridge: 0.0026 * Flux: 99.9839%)
- `package/esm/Body.js` -> **Severity: 0.258** (Bridge: 0.0026 * Flux: 99.9798%)
- `package/cjs/Response.js` -> **Severity: 0.164** (Bridge: 0.0016 * Flux: 99.9999%)
- `package/esm/Response.js` -> **Severity: 0.164** (Bridge: 0.0016 * Flux: 99.9999%)
- `package/cjs/Request.js` -> **Severity: 0.082** (Bridge: 0.0008 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/cjs/utils.js` -> **Severity: 8.095** (Embedded: 0.1493 * Error Risk: 54.2207%)
- `package/esm/utils.js` -> **Severity: 7.205** (Embedded: 0.1493 * Error Risk: 48.2616%)
- `package/typings/ReadableStream.d.cts` -> **Severity: 5.386** (Embedded: 0.0673 * Error Risk: 80.0%)
- `package/typings/Blob.d.cts` -> **Severity: 4.779** (Embedded: 0.0597 * Error Risk: 80.0%)
- `package/cjs/ReadableStream.js` -> **Severity: 4.466** (Embedded: 0.0811 * Error Risk: 55.0959%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/cjs/utils.js` -> **Severity: 7177.9** (Blast Radius: 71.779 * Doc Risk: 100.0%)
- `package/esm/utils.js` -> **Severity: 7177.9** (Blast Radius: 71.779 * Doc Risk: 100.0%)
- `package/typings/TransformStream.d.ts` -> **Severity: 2610.5** (Blast Radius: 26.105 * Doc Risk: 100.0%)
- `package/typings/ReadableStream.d.ts` -> **Severity: 2502.5** (Blast Radius: 25.025 * Doc Risk: 100.0%)
- `package/typings/ReadableStream.d.cts` -> **Severity: 2187.7** (Blast Radius: 21.877 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1065 call pairs -- scoped 34.4%, unique 0.0%, ambiguous 13.7%, external 51.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 1065 | 34.4% | 0.0% | 13.7% | 51.9% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @whatwg-node/promise-helpers | 16 | 16 | 0 |
| tslib | 5 | 5 | 0 |
| @whatwg-node/disposablestack | 4 | 4 | 0 |
| @fastify/busboy | 2 | 2 | 0 |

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
