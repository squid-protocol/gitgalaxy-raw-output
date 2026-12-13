# ARCHITECTURAL_BRIEF: @mergeapi_merge-node-client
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
- **Scope:** 6284 analyzed artifact(s), 61095 LOC.
- **Load-bearing artifact:** `package/api/index.js` -- 3416 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/api/resources/accounting/types/index.d.ts` -- pulls in 601 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/core/pagination/Page.js` at magnitude 121.76 (structural weight, not risk).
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
| Total Artifacts | 10921 |
| Analyzed Artifacts (Scanned) | 6284 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4637 |
| Total LOC | 61095 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 57.5% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5535 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.354 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.8993 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 722 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 5447 | 46688 | 86.7% |
| JAVASCRIPT | 833 | 14407 | 13.3% |
| MARKDOWN | 3 | 0 | 0.0% |
| PLAINTEXT | 1 | 0 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 6284 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 51%, Declarative / Non-Code 45%, Generic / Templated Code Files 2%, State Mutators Files 1%, Callbacks & Closures Files 0%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 6280 | 99.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4637*

**Composition by Extension & Reason:**
- `.js`: 1727x Excluded (Machine-Generated Source Code Signature: 4 LOC), 641x Excluded (Machine-Generated Source Code Signature: 41 LOC), 295x Excluded (Machine-Generated Source Code Signature: 40 LOC)
- `.ts`: 11x Excluded (Saturation: Line 6 exceeds 500 chars)
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 38958 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.2 | 7.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 2.3 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 5.0 | 3.5 | 5.6 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 11.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 2.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1 | 1 | 0 | `package/core/fetcher/RawResponse.d.ts` |
| cleanup | 6 | 5 | 0 | `package/core/pagination/Page.js` |
| guards | 4316 | 582 | 0 | `package/api/resources/accounting/types/TransactionCurrencyEnum.d.ts` |
| danger | 219 | 144 | 0 | `package/core/schemas/builders/object/types.d.ts` |
| concurrency | 245 | 142 | 0 | `package/core/pagination/Page.js` |
| connectivity | 13007 | 5574 | 2 | `package/api/resources/accounting/types/index.d.ts` |
| io | 4 | 2 | 0 | `package/core/fetcher/getFetchFn.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 6369 | 1551 | 2 | `package/api/resources/ticketing/resources/tickets/client/requests/TicketsListRequest.d.ts` |
| debt | 159 | 145 | 0 | `package/core/logging/logger.d.ts` |
| mutation | 8894 | 3154 | 8 | `package/api/resources/filestorage/resources/index.js` |
| dead_code | 866 | 266 | 0 | `package/core/fetcher/stream-wrappers/Node18UniversalStreamWrapper.d.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 2 | 1 | 0 | `package/core/base64.js` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/core/fetcher/getFetchFn.js` (Hits: 3)
- `package/core/fetcher/stream-wrappers/chooseStreamWrapper.js` (Hits: 1)
- `package/BaseClient.d.ts` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.js** (`package/api/index.js`) — 3416 inbound connections
2. **index.js** (`package/core/index.js`) — 2023 inbound connections
3. **index.js** (`package/serialization/index.js`) — 1825 inbound connections
4. **BaseClient.d.ts** (`package/BaseClient.d.ts`) — 205 inbound connections
5. **CompanyInfo.d.ts** (`package/serialization/resources/accounting/types/CompanyInfo.d.ts`) — 45 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.d.ts** (`package/api/resources/accounting/types/index.d.ts`) — 601 outbound dependencies
2. **index.d.ts** (`package/serialization/resources/accounting/types/index.d.ts`) — 601 outbound dependencies
3. **index.d.ts** (`package/api/resources/crm/types/index.d.ts`) — 224 outbound dependencies
4. **index.d.ts** (`package/serialization/resources/crm/types/index.d.ts`) — 224 outbound dependencies
5. **index.d.ts** (`package/api/resources/ats/types/index.d.ts`) — 220 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `chooseStreamWrapper` **(Callbacks & Closures)** (@ `package/core/fetcher/stream-wrappers/chooseStreamWrapper.js`) -> Impact: **12.0** | LOC: 13
- `customObjectClassesCustomObjectsAssociationsUpdate` **(Generic / Templated Code)** (@ `package/api/resources/crm/resources/associations/client/Client.d.ts`) -> Impact: **8.5** | LOC: 1
  * *Intent:* * @param {string} source_class_id * @param {string} source_object_id * @param {string} target_class_id * @param {string} target_object_id * @param {st...
- `constructor` **(Compute Cores)** (@ `package/errors/MergeError.d.ts`) -> Impact: **7.4** | LOC: 6
- `getFetchFn` **(Callbacks & Closures)** (@ `package/core/fetcher/getFetchFn.js`) -> Impact: **7.0** | LOC: 19
  * *Intent:* /** * Returns a fetch function based on the runtime */
- `verb` **(Compute Cores)** (@ `package/core/pagination/Page.js`) -> Impact: **7.0** | LOC: 1
- `_a` **(Defensive Guards)** (@ `package/core/pagination/Page.js`) -> Impact: **6.9** | LOC: 18
- `customObjectClassesAssociationTypesRetrieve` **(Generic / Templated Code)** (@ `package/api/resources/crm/resources/associationTypes/client/Client.d.ts`) -> Impact: **6.8** | LOC: 1
  * *Intent:* /** * Returns an `AssociationType` object with the given `id`. * * @param {string} custom_object_class_id * @param {string} id * @param {Merge.crm.Cus...
- `customObjectClassesCustomObjectsAssociationsList` **(Generic / Templated Code)** (@ `package/api/resources/crm/resources/associations/client/Client.d.ts`) -> Impact: **6.8** | LOC: 1
  * *Intent:* * await client.crm.associations.customObjectClassesCustomObjectsAssociationsList("custom_object_class_id", "object_id", { * associationTypeId: "associ...
- `customObjectClassesCustomObjectsRetrieve` **(Generic / Templated Code)** (@ `package/api/resources/crm/resources/customObjects/client/Client.d.ts`) -> Impact: **6.8** | LOC: 1
  * *Intent:* * Returns a `CustomObject` object with the given `id`. * * @param {string} custom_object_class_id * @param {string} id * @param {Merge.crm.CustomObjec...
- `getRequestBody` **(Callbacks & Closures)** (@ `package/core/fetcher/getRequestBody.js`) -> Impact: **6.3** | LOC: 13

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/serialization/resources/accounting/types` | 599 | 525.7 | 2.59% | 0.0% |
| `package/api/resources/accounting/types` | 602 | 432.21 | 1.66% | 8.7% |
| `package/serialization/resources/crm/types` | 223 | 197.66 | 3.11% | 0.0% |
| `package/serialization/resources/ats/types` | 220 | 193.76 | 2.87% | 0.0% |
| `package/serialization/resources/hris/types` | 199 | 174.82 | 2.84% | 0.0% |
| `package/api/resources/crm/types` | 225 | 169.05 | 2.25% | 2.35% |
| `package/api/resources/ats/types` | 221 | 165.7 | 2.06% | 0.41% |
| `package/core/fetcher` | 24 | 160.3 | 11.68% | 25.14% |
| `package/serialization/resources/ticketing/types` | 177 | 156.08 | 2.92% | 0.0% |
| `package/api/resources/hris/types` | 202 | 152.84 | 2.05% | 0.79% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/api/resources/accounting/resources/expenses/client/Client.d.ts` -> **100.0%** Exposure
- `package/api/resources/accounting/resources/invoices/client/Client.d.ts` -> **100.0%** Exposure
- `package/api/resources/accounting/resources/itemFulfillments/client/Client.d.ts` -> **100.0%** Exposure
- `package/api/resources/accounting/resources/payments/client/Client.d.ts` -> **100.0%** Exposure
- `package/api/resources/accounting/resources/salesOrders/client/Client.d.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/api/resources/filestorage/resources/index.js` -> **100.0%** Exposure
- `package/api/resources/index.js` -> **100.0%** Exposure
- `package/core/fetcher/stream-wrappers/chooseStreamWrapper.js` -> **100.0%** Exposure
- `package/core/index.js` -> **100.0%** Exposure
- `package/core/logging/exports.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/core/logging/logger.d.ts` -> **7** Orphaned Functions | **12** Duplicates
- `package/core/fetcher/stream-wrappers/Node18UniversalStreamWrapper.d.ts` -> **15** Orphaned Functions | **0** Duplicates
- `package/core/fetcher/stream-wrappers/NodePre18StreamWrapper.d.ts` -> **15** Orphaned Functions | **0** Duplicates
- `package/core/fetcher/stream-wrappers/UndiciStreamWrapper.d.ts` -> **15** Orphaned Functions | **0** Duplicates
- `package/core/fetcher/stream-wrappers/chooseStreamWrapper.d.ts` -> **15** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/core/pagination/Page.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.73)
- **Top Global Matches:** file_cluster_12: 8.73, file_cluster_7: 10.038, file_cluster_10: 10.85
- **Magnitude:** 121.76 | **LOC:** 102 | **CtrlFlow:** 37.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 1.566; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.7%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verb` **(Compute Cores)** (Impact: 7.0)
  * `_a` **(Defensive Guards)** (Impact: 6.9)
  * `iterMessages` **(Interface Declarations)** (Impact: 4.7)
  * `iterMessages_1` **(Interface Declarations)** (Impact: 4.5)
  * `settle` **(Compute Cores)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 20
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.566
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.116061
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/api/resources/filestorage/resources/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 20.839)
- **Top Global Matches:** file_cluster_12: 20.839, file_cluster_10: 21.038, file_cluster_15: 21.378
- **Magnitude:** 98.76 | **LOC:** 84 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **44**; blast radius 3.51; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 44`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.51
  * `Betweenness (structural):` 0.005947 | `Closeness (structural):` 0.143818
  * `Imports (Out-Degree: 44):` accountDetails, accountToken, asyncPassthrough, types, auditTrail, requests, availableActions, deleteAccount...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/serialization/resources/ats/resources/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 20.836)
- **Top Global Matches:** file_cluster_12: 20.836, file_cluster_10: 21.034, file_cluster_15: 21.375
- **Magnitude:** 92.76 | **LOC:** 84 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **44**; blast radius 1.567; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 44`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.567
  * `Betweenness (structural):` 0.002591 | `Closeness (structural):` 0.074564
  * `Imports (Out-Degree: 44):` activities, requests, types, applications, requests, types, asyncPassthrough, types...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/hris/resources/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 20.675)
- **Top Global Matches:** file_cluster_12: 20.675, file_cluster_10: 20.877, file_cluster_15: 21.229
- **Magnitude:** 92.74 | **LOC:** 83 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **43**; blast radius 1.567; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 43`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.567
  * `Betweenness (structural):` 0.002452 | `Closeness (structural):` 0.074564
  * `Imports (Out-Degree: 43):` asyncPassthrough, types, bankInfo, types, employeePayrollRuns, types, employees, requests...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/crm/resources/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 20.835)
- **Top Global Matches:** file_cluster_12: 20.835, file_cluster_10: 21.032, file_cluster_15: 21.373
- **Magnitude:** 89.76 | **LOC:** 84 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **44**; blast radius 1.567; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 44`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.567
  * `Betweenness (structural):` 0.002776 | `Closeness (structural):` 0.074564
  * `Imports (Out-Degree: 44):` accounts, requests, associationTypes, requests, asyncPassthrough, types, contacts, requests...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/ticketing/resources/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 19.416)
- **Top Global Matches:** file_cluster_12: 19.416, file_cluster_10: 19.643, file_cluster_15: 20.087
- **Magnitude:** 83.6 | **LOC:** 76 | **CtrlFlow:** 36.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **36**; blast radius 1.567; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 36`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.567
  * `Betweenness (structural):` 0.002175 | `Closeness (structural):` 0.074564
  * `Imports (Out-Degree: 36):` asyncPassthrough, types, attachments, requests, collections, types, comments, requests...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/filestorage/resources/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 17.635)
- **Top Global Matches:** file_cluster_12: 17.635, file_cluster_10: 17.896, file_cluster_15: 18.49
- **Magnitude:** 71.44 | **LOC:** 68 | **CtrlFlow:** 40.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **28**; blast radius 1.567; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 28`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.567
  * `Betweenness (structural):` 0.001712 | `Closeness (structural):` 0.074564
  * `Imports (Out-Degree: 28):` asyncPassthrough, types, fieldMapping, requests, files, requests, types, folders...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/core/fetcher/stream-wrappers/chooseStreamWrapper.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.669)
- **Top Global Matches:** file_cluster_12: 9.669, file_cluster_7: 10.885, file_cluster_10: 11.333
- **Magnitude:** 62.08 | **LOC:** 60 | **CtrlFlow:** 59.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 0.225; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.8%), Concurrency Surface (formerly Concurrency) (99.6%), Guard Balance (formerly Safety Score) (64.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chooseStreamWrapper` **(Callbacks & Closures)** (Impact: 12.0)
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
  * `adopt` **(Callbacks & Closures)** (Impact: 2.9)
  * `step` **(Compute Cores)** (Impact: 2.9)
  * `fulfilled` **(Defensive Guards)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.225
  * `Betweenness (structural):` 0.000168 | `Closeness (structural):` 0.071373
  * `Imports (Out-Degree: 4):` runtime, Node18UniversalStreamWrapper, NodePre18StreamWrapper, UndiciStreamWrapper
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/core/fetcher/getFetchFn.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.278)
- **Top Global Matches:** file_cluster_12: 9.278, file_cluster_7: 10.392, file_cluster_10: 10.839
- **Magnitude:** 55.1 | **LOC:** 69 | **CtrlFlow:** 55.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.092; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (97.5%), Complexity Load (formerly Cognitive Load) (83.1%), Guard Balance (formerly Safety Score) (63.9%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFetchFn` **(Callbacks & Closures)** (Impact: 7.0)
    * *Intent:* /** * Returns a fetch function based on the runtime */
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
  * `adopt` **(Callbacks & Closures)** (Impact: 2.9)
  * `step` **(Compute Cores)** (Impact: 2.9)
  * `fulfilled` **(Defensive Guards)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.088226
  * `Imports (Out-Degree: 1):` index, node-fetch
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/api/resources/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.778)
- **Top Global Matches:** file_cluster_12: 9.778, file_cluster_10: 10.31, file_cluster_7: 10.877
- **Magnitude:** 49.94 | **LOC:** 43 | **CtrlFlow:** 52.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 84.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.0%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 84.303
  * `Betweenness (structural):` 0.007649 | `Closeness (structural):` 0.278771
  * `Imports (Out-Degree: 6):` accounting, ats, crm, filestorage, hris, ticketing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.778)
- **Top Global Matches:** file_cluster_12: 9.778, file_cluster_10: 10.31, file_cluster_7: 10.877
- **Magnitude:** 49.94 | **LOC:** 43 | **CtrlFlow:** 52.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 24.291; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.0%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.291
  * `Betweenness (structural):` 0.012466 | `Closeness (structural):` 0.145674
  * `Imports (Out-Degree: 6):` accounting, ats, crm, filestorage, hris, ticketing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.914)
- **Top Global Matches:** file_cluster_10: 8.914, file_cluster_12: 9.601, file_cluster_7: 11.171
- **Magnitude:** 48.32 | **LOC:** 63 | **CtrlFlow:** 44.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.053; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Guard Balance (formerly Safety Score) (67.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.053
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Client, api, Client, Client, Client, Client, Client, Client...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/core/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 11.113)
- **Top Global Matches:** file_cluster_12: 11.113, file_cluster_10: 11.477, file_cluster_7: 12.408
- **Magnitude:** 41.06 | **LOC:** 49 | **CtrlFlow:** 56.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2023** in-repo importer(s); it depends on **9**; blast radius 35.256; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.6%), Connectivity (formerly Api Exposure) (99.0%), Guard Balance (formerly Safety Score) (70.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 35.256
  * `Betweenness (structural):` 0.005118 | `Closeness (structural):` 0.314977
  * `Imports (Out-Degree: 9):` auth, base64, fetcher, logging, pagination, runtime, schemas, url...
  * `Imported By (In-Degree: 2023):` (Excluded from Brief to save tokens)

### `package/core/logging/exports.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.881)
- **Top Global Matches:** file_cluster_12: 8.881, file_cluster_10: 9.077, file_cluster_7: 9.808
- **Magnitude:** 35.94 | **LOC:** 46 | **CtrlFlow:** 54.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.141; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.2%), Guard Balance (formerly Safety Score) (70.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.141
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000456
  * `Imports (Out-Degree: 1):` logger
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/accounting/resources/webhookReceivers/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.171)
- **Top Global Matches:** file_cluster_12: 9.171, file_cluster_10: 9.483, file_cluster_7: 10.062
- **Magnitude:** 34.92 | **LOC:** 42 | **CtrlFlow:** 65.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.143; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.143
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000348
  * `Imports (Out-Degree: 2):` list, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/ats/resources/webhookReceivers/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.171)
- **Top Global Matches:** file_cluster_12: 9.171, file_cluster_10: 9.483, file_cluster_7: 10.062
- **Magnitude:** 34.92 | **LOC:** 42 | **CtrlFlow:** 65.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.169; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.169
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 2):` list, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/crm/resources/webhookReceivers/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.171)
- **Top Global Matches:** file_cluster_12: 9.171, file_cluster_10: 9.483, file_cluster_7: 10.062
- **Magnitude:** 34.92 | **LOC:** 42 | **CtrlFlow:** 65.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.169; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.169
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 2):` list, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/filestorage/resources/webhookReceivers/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.171)
- **Top Global Matches:** file_cluster_12: 9.171, file_cluster_10: 9.483, file_cluster_7: 10.062
- **Magnitude:** 34.92 | **LOC:** 42 | **CtrlFlow:** 65.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.184; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 2):` list, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/hris/resources/webhookReceivers/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.171)
- **Top Global Matches:** file_cluster_12: 9.171, file_cluster_10: 9.483, file_cluster_7: 10.062
- **Magnitude:** 34.92 | **LOC:** 42 | **CtrlFlow:** 65.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.169; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.169
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 2):` list, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/ticketing/resources/webhookReceivers/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.171)
- **Top Global Matches:** file_cluster_12: 9.171, file_cluster_10: 9.483, file_cluster_7: 10.062
- **Magnitude:** 34.92 | **LOC:** 42 | **CtrlFlow:** 65.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.175; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.175
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 2):` list, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/accounting/resources/forceResync/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.099)
- **Top Global Matches:** file_cluster_12: 9.099, file_cluster_10: 9.527, file_cluster_7: 9.693
- **Magnitude:** 34.84 | **LOC:** 38 | **CtrlFlow:** 59.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.143; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000348
  * `Imports (Out-Degree: 0):` syncStatusResyncCreate
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/ats/resources/forceResync/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.099)
- **Top Global Matches:** file_cluster_12: 9.099, file_cluster_10: 9.527, file_cluster_7: 9.693
- **Magnitude:** 34.84 | **LOC:** 38 | **CtrlFlow:** 59.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.169; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 0):` syncStatusResyncCreate
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/crm/resources/forceResync/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.099)
- **Top Global Matches:** file_cluster_12: 9.099, file_cluster_10: 9.527, file_cluster_7: 9.693
- **Magnitude:** 34.84 | **LOC:** 38 | **CtrlFlow:** 59.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.169; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 0):` syncStatusResyncCreate
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/filestorage/resources/forceResync/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.099)
- **Top Global Matches:** file_cluster_12: 9.099, file_cluster_10: 9.527, file_cluster_7: 9.693
- **Magnitude:** 34.84 | **LOC:** 38 | **CtrlFlow:** 59.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.184; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 0):` syncStatusResyncCreate
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/serialization/resources/hris/resources/forceResync/client/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.099)
- **Top Global Matches:** file_cluster_12: 9.099, file_cluster_10: 9.527, file_cluster_7: 9.693
- **Magnitude:** 34.84 | **LOC:** 38 | **CtrlFlow:** 59.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.169; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Connectivity (formerly Api Exposure) (55.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ownKeys` **(Callbacks & Closures)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.050204
  * `Imports (Out-Degree: 0):` syncStatusResyncCreate
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `package/serialization/resources/accounting/types/Item.d.ts` (TYPESCRIPT) | Magnitude: 0.88 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Space Indentation (indent_spaces: 20), Branches & Conditionals (branch: 18), Imports & Includes (import: 11)
- `package/api/resources/hris/types/Employee.d.ts` (TYPESCRIPT) | Magnitude: 0.84 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 36), Space Indentation (indent_spaces: 36), Documentation Blocks (doc: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `package/serialization/resources/accounting/types/Contact.d.ts` (TYPESCRIPT) | Magnitude: 0.88 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Branches & Conditionals (branch: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 9)
- `package/api/resources/ats/resources/eeocs/types/EeocsListRequestRemoteFields.d.ts` (TYPESCRIPT) | Magnitude: 0.87 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 15), Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 2)
- `package/api/resources/ats/resources/eeocs/types/EeocsListRequestShowEnumOrigins.d.ts` (TYPESCRIPT) | Magnitude: 0.87 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 15), Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `package/serialization/resources/crm/resources/index.js` (JAVASCRIPT) | Magnitude: 89.76 | Delta: **0.197** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Imports & Includes (import: 44), Public / Exported Surface (api: 38), State Mutation (state_mutation: 28), Space Indentation (indent_spaces: 26)
- `package/serialization/resources/ats/resources/index.js` (JAVASCRIPT) | Magnitude: 92.76 | Delta: **0.198** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Imports & Includes (import: 44), Public / Exported Surface (api: 40), State Mutation (state_mutation: 29), Space Indentation (indent_spaces: 26)
- `package/api/resources/filestorage/resources/index.js` (JAVASCRIPT) | Magnitude: 98.76 | Delta: **0.199** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Public / Exported Surface (api: 44), Imports & Includes (import: 44), State Mutation (state_mutation: 31), Space Indentation (indent_spaces: 26)
- `package/serialization/resources/hris/resources/index.js` (JAVASCRIPT) | Magnitude: 92.74 | Delta: **0.202** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Imports & Includes (import: 43), Public / Exported Surface (api: 40), State Mutation (state_mutation: 29), Space Indentation (indent_spaces: 26)
- `package/serialization/resources/ticketing/resources/index.js` (JAVASCRIPT) | Magnitude: 83.6 | Delta: **0.227** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Imports & Includes (import: 36), Public / Exported Surface (api: 34), State Mutation (state_mutation: 26), Space Indentation (indent_spaces: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `package/core/schemas/builders/schema-utils/JsonError.d.ts` (TYPESCRIPT) | Magnitude: 0.13 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `package/core/schemas/builders/schema-utils/ParseError.d.ts` (TYPESCRIPT) | Magnitude: 0.13 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `package/api/resources/accounting/client/Client.d.ts` (TYPESCRIPT) | Magnitude: 3.03 | Delta: **0.235** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Imports & Includes (import: 51), Calls & Signatures With Arguments (args: 50)
- `package/api/resources/ats/client/Client.d.ts` (TYPESCRIPT) | Magnitude: 2.1 | Delta: **0.253** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Imports & Includes (import: 35), Calls & Signatures With Arguments (args: 34)
- `package/api/resources/hris/client/Client.d.ts` (TYPESCRIPT) | Magnitude: 2.1 | Delta: **0.253** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Imports & Includes (import: 35), Calls & Signatures With Arguments (args: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `package/serialization/resources/accounting/types/VendorCredit.d.ts` (TYPESCRIPT) | Magnitude: 0.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Branches & Conditionals (branch: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 10)
- `package/api/resources/accounting/resources/expenseReports/client/requests/index.d.ts` (TYPESCRIPT) | Magnitude: 0.96 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `package/api/resources/accounting/resources/expenses/client/requests/index.d.ts` (TYPESCRIPT) | Magnitude: 0.96 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `package/api/resources/accounting/resources/itemFulfillments/client/requests/index.d.ts` (TYPESCRIPT) | Magnitude: 0.96 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `package/api/resources/accounting/resources/payments/client/requests/index.d.ts` (TYPESCRIPT) | Magnitude: 0.96 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `package/api/resources/crm/types/Account.d.ts` (TYPESCRIPT) | Magnitude: 0.82 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Branches & Conditionals (branch: 19), Space Indentation (indent_spaces: 19), Documentation Blocks (doc: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `package/serialization/resources/ats/types/Candidate.d.ts` (TYPESCRIPT) | Magnitude: 0.89 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Branches & Conditionals (branch: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8)
- `package/serialization/resources/crm/types/RemoteFieldClassForCustomObjectClass.d.ts` (TYPESCRIPT) | Magnitude: 0.87 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 12), Branches & Conditionals (branch: 10), Imports & Includes (import: 7)
- `package/api/resources/accounting/types/IncomeStatement.d.ts` (TYPESCRIPT) | Magnitude: 0.82 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Branches & Conditionals (branch: 19), Space Indentation (indent_spaces: 19), Documentation Blocks (doc: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `package/api/resources/accounting/types/VendorCredit.d.ts` (TYPESCRIPT) | Magnitude: 0.82 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Branches & Conditionals (branch: 19), Space Indentation (indent_spaces: 19), Documentation Blocks (doc: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `package/auth/index.js` (JAVASCRIPT) | Magnitude: 14.6 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `package/serialization/resources/accounting/resources/accounts/client/requests/index.js` (JAVASCRIPT) | Magnitude: 14.6 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `package/serialization/resources/accounting/resources/attachments/client/requests/index.js` (JAVASCRIPT) | Magnitude: 14.6 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `package/serialization/resources/accounting/resources/bankFeedAccounts/client/requests/index.js` (JAVASCRIPT) | Magnitude: 14.6 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `package/serialization/resources/accounting/resources/bankFeedTransactions/client/requests/index.js` (JAVASCRIPT) | Magnitude: 14.6 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/serialization/index.js` -> **Severity: 1.249** (Bridge: 0.0125 * Flux: 99.9254%)
- `package/serialization/resources/index.js` -> **Severity: 1.247** (Bridge: 0.0125 * Flux: 100.0%)
- `package/api/index.js` -> **Severity: 0.773** (Bridge: 0.0077 * Flux: 99.9254%)
- `package/api/resources/index.js` -> **Severity: 0.765** (Bridge: 0.0076 * Flux: 100.0%)
- `package/api/resources/filestorage/index.js` -> **Severity: 0.621** (Bridge: 0.0062 * Flux: 99.9254%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/api/index.js` -> **Severity: 30.797** (Embedded: 0.5265 * Error Risk: 58.4884%)
- `package/core/index.js` -> **Severity: 22.301** (Embedded: 0.315 * Error Risk: 70.8005%)
- `package/api/resources/index.js` -> **Severity: 20.222** (Embedded: 0.2788 * Error Risk: 72.5404%)
- `package/serialization/index.js` -> **Severity: 16.353** (Embedded: 0.2796 * Error Risk: 58.4884%)
- `package/api/resources/accounting/index.js` -> **Severity: 11.093** (Embedded: 0.1897 * Error Risk: 58.4884%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/api/resources/index.js` -> **Severity: 8430.3** (Blast Radius: 84.303 * Doc Risk: 100.0%)
- `package/core/index.js` -> **Severity: 3525.6** (Blast Radius: 35.256 * Doc Risk: 100.0%)
- `package/serialization/resources/index.js` -> **Severity: 2429.1** (Blast Radius: 24.291 * Doc Risk: 100.0%)
- `package/core/base64.js` -> **Severity: 426.9** (Blast Radius: 4.269 * Doc Risk: 100.0%)
- `package/api/resources/filestorage/resources/index.js` -> **Severity: 351.0** (Blast Radius: 3.51 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 3 literal sites + 2 sites through wrappers = 5

- `reject` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `package/core/pagination/Page.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5057 call pairs -- scoped 5.1%, unique 0.0%, ambiguous 2.4%, external 92.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 5057 | 5.1% | 0.0% | 2.4% | 92.5% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| readable-stream | 2 | 2 | 0 |
| node-fetch | 1 | 1 | 0 |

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
