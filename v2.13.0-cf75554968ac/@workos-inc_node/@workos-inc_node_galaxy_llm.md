# ARCHITECTURAL_BRIEF: @workos-inc_node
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
- **Scope:** 12 analyzed artifact(s), 23716 LOC.
- **Load-bearing artifact:** `package/lib/factory-BraleEZU.cjs` -- 2 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/factory-BraleEZU.cjs` -- pulls in 2 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/webapi-N7c2LUJd.cjs` at magnitude 3883.4 (structural weight, not risk).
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
| Total Artifacts | 25 |
| Analyzed Artifacts (Scanned) | 12 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 13 |
| Total LOC | 23716 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 48.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 8 | 15474 | 66.7% |
| TYPESCRIPT | 2 | 8242 | 16.7% |
| MARKDOWN | 1 | 0 | 8.3% |
| PLAINTEXT | 1 | 0 | 8.3% |

## 4.1 SOURCE ENCODINGS
All 12 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Interface Declarations Files 33%, Large Core Modules (3) 33%, Data / Markup / Trivial 17%, Generic / Templated Code Files 17%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 10 | 83.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 16.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 13*

**Composition by Extension & Reason:**
- `.map`: 8x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.cts`: 2x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.mts`: 2x Excluded (Saturation: Line 1 exceeds 500 chars)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 7.3 | 99.0 | 51.1 | 45.3 | 14.3 |
| Guard Balance (formerly Error & Exception Exposure) | 48.7 | 67.7 | 57.9 | 57.8 | 51.7 |
| Debt Markers (formerly Tech Debt Exposure) | 20.4 | 99.9 | 78.5 | 96.5 | 96.5 |
| Test Surface (formerly Testing Exposure) | 2.5 | 80.0 | 49.0 | 80.0 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 70.6 | 20.9 | 9.9 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 57.1 | 85.4 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 73.8 | 98.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 54.7 | 79.9 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 25.0 | 4.9 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 20 | 4 | 7 | `package/lib/factory-BraleEZU.cjs` |
| cleanup | 18 | 4 | 7 | `package/lib/factory-BraleEZU.cjs` |
| guards | 958 | 10 | 179 | `package/lib/webapi-CxKOxXjo.mjs` |
| danger | 1124 | 6 | 335 | `package/lib/webapi-CxKOxXjo.mjs` |
| concurrency | 1688 | 6 | 475 | `package/lib/factory-BraleEZU.cjs` |
| connectivity | 386 | 8 | 139 | `package/lib/factory-IqQiyE5J.mjs` |
| io | 6 | 4 | 2 | `package/lib/factory-BraleEZU.cjs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 56 | 4 | 18 | `package/lib/factory-BraleEZU.cjs` |
| serialization | 40 | 4 | 13 | `package/lib/webapi-CxKOxXjo.mjs` |
| regex | 48 | 4 | 12 | `package/lib/factory-BraleEZU.cjs` |
| events | 14 | 4 | 5 | `package/lib/factory-BraleEZU.cjs` |
| tests | 0 | 0 | 0 | - |
| docs | 362 | 8 | 134 | `package/lib/workos-COj1yMhR.d.cts` |
| debt | 200 | 8 | 46 | `package/lib/webapi-CxKOxXjo.mjs` |
| mutation | 3879 | 10 | 906 | `package/lib/factory-BraleEZU.cjs` |
| dead_code | 342 | 6 | 162 | `package/lib/workos-COj1yMhR.d.cts` |
| credential | 4 | 2 | 2 | `package/lib/webapi-CxKOxXjo.mjs` |
| threat | 18 | 4 | 7 | `package/lib/factory-BraleEZU.cjs` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.3579**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/lib/factory-BraleEZU.cjs` (Hits: 2)
- `package/lib/factory-IqQiyE5J.mjs` (Hits: 2)
- `package/lib/webapi-CxKOxXjo.mjs` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **factory-BraleEZU.cjs** (`package/lib/factory-BraleEZU.cjs`) — 2 inbound connections
2. **factory-IqQiyE5J.mjs** (`package/lib/factory-IqQiyE5J.mjs`) — 2 inbound connections
3. **webapi-CxKOxXjo.mjs** (`package/lib/webapi-CxKOxXjo.mjs`) — 1 inbound connections
4. **webapi-N7c2LUJd.cjs** (`package/lib/webapi-N7c2LUJd.cjs`) — 1 inbound connections
5. **README.md** (`package/README.md`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **factory-BraleEZU.cjs** (`package/lib/factory-BraleEZU.cjs`) — 2 outbound dependencies
2. **factory-IqQiyE5J.mjs** (`package/lib/factory-IqQiyE5J.mjs`) — 2 outbound dependencies
3. **index.cjs** (`package/lib/index.cjs`) — 1 outbound dependencies
4. **index.mjs** (`package/lib/index.mjs`) — 1 outbound dependencies
5. **index.worker.cjs** (`package/lib/index.worker.cjs`) — 1 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `flattenedDecrypt` **(Defensive Guards)** (@ `package/lib/webapi-CxKOxXjo.mjs`) -> Impact: **126.0** | LOC: 80
  * *Intent:* //#endregion //#region node_modules/jose/dist/webapi/jwe/flattened/decrypt.js
- `flattenedDecrypt` **(Defensive Guards)** (@ `package/lib/webapi-N7c2LUJd.cjs`) -> Impact: **126.0** | LOC: 80
  * *Intent:* //#endregion //#region node_modules/jose/dist/webapi/jwe/flattened/decrypt.js
- `deserializeEvent` **(Compute Cores)** (@ `package/lib/factory-BraleEZU.cjs`) -> Impact: **118.4** | LOC: 219
  * *Intent:* //#endregion //#region src/common/serializers/event.serializer.ts
- `deserializeEvent` **(Compute Cores)** (@ `package/lib/factory-IqQiyE5J.mjs`) -> Impact: **118.4** | LOC: 219
  * *Intent:* //#endregion //#region src/common/serializers/event.serializer.ts
- `decryptKeyManagement` **(Many-Argument Workhorses)** (@ `package/lib/webapi-CxKOxXjo.mjs`) -> Impact: **96.5** | LOC: 68
- `decryptKeyManagement` **(Many-Argument Workhorses)** (@ `package/lib/webapi-N7c2LUJd.cjs`) -> Impact: **96.5** | LOC: 68
- `encryptKeyManagement` **(Many-Argument Workhorses)** (@ `package/lib/webapi-CxKOxXjo.mjs`) -> Impact: **89.4** | LOC: 74
- `encryptKeyManagement` **(Many-Argument Workhorses)** (@ `package/lib/webapi-N7c2LUJd.cjs`) -> Impact: **89.4** | LOC: 74
- `handleKeyObject` **(Compute Cores)** (@ `package/lib/webapi-CxKOxXjo.mjs`) -> Impact: **89.2** | LOC: 86
- `handleKeyObject` **(Compute Cores)** (@ `package/lib/webapi-N7c2LUJd.cjs`) -> Impact: **89.2** | LOC: 86

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib` | 10 | 16938.92 | 51.14% | 78.53% |
| `package` | 2 | 4.36 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/lib/index.worker.mjs` -> **99.9447%** Exposure
- `package/lib/index.worker.cjs` -> **99.9188%** Exposure
- `package/lib/index.mjs` -> **99.593%** Exposure
- `package/lib/index.cjs` -> **98.6342%** Exposure
- `package/lib/workos-COj1yMhR.d.cts` -> **96.4828%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/lib/index.cjs` -> **100.0%** Exposure
- `package/lib/index.worker.cjs` -> **100.0%** Exposure
- `package/lib/webapi-N7c2LUJd.cjs` -> **99.9842%** Exposure
- `package/lib/webapi-CxKOxXjo.mjs` -> **99.977%** Exposure
- `package/lib/factory-IqQiyE5J.mjs` -> **98.2539%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/lib/workos-COj1yMhR.d.cts` -> **162** Orphaned Functions | **31** Duplicates
- `package/lib/workos-DluXltJr.d.mts` -> **162** Orphaned Functions | **31** Duplicates
- `package/lib/webapi-CxKOxXjo.mjs` -> **0** Orphaned Functions | **46** Duplicates
- `package/lib/webapi-N7c2LUJd.cjs` -> **0** Orphaned Functions | **46** Duplicates
- `package/lib/factory-BraleEZU.cjs` -> **0** Orphaned Functions | **21** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `package/lib/webapi-CxKOxXjo.mjs` -> **24.9728%** Exposure
- `package/lib/webapi-N7c2LUJd.cjs` -> **24.4544%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/webapi-N7c2LUJd.cjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.435)
- **Top Global Matches:** file_cluster_4: 8.435, file_cluster_12: 10.32, file_cluster_15: 12.511
- **Magnitude:** 3883.4 | **LOC:** 3267 | **CtrlFlow:** 33.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 164.833; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flattenedDecrypt` **(Defensive Guards)** (Impact: 126.0)
    * *Intent:* //#endregion //#region node_modules/jose/dist/webapi/jwe/flattened/decrypt.js
  * `decryptKeyManagement` **(Many-Argument Workhorses)** (Impact: 96.5)
  * `encryptKeyManagement` **(Many-Argument Workhorses)** (Impact: 89.4)
  * `handleKeyObject` **(Compute Cores)** (Impact: 89.2)
  * `validateClaimsSet` **(Defensive Guards)** (Impact: 78.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 54 instances
* *Amplified Cascading Flux:* 270 instances
* *Async & Concurrency (weighted view):* 442
* *State Mutation (weighted view):* 880
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 881`, Structural Keywords (return/def/void/export) `structural_boundaries: 729`, Calls & Signatures With Arguments `args: 297`, Function Declarations `func_start: 294`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 84`, State Mutation `state_mutation: 340`, Duplicated Logic `duplicate_logic: 46`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 172`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 132`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 164.833
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.163636
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/webapi-CxKOxXjo.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.471)
- **Top Global Matches:** file_cluster_4: 8.471, file_cluster_12: 10.378, file_cluster_15: 12.583
- **Magnitude:** 3803.26 | **LOC:** 3220 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 164.833; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flattenedDecrypt` **(Defensive Guards)** (Impact: 126.0)
    * *Intent:* //#endregion //#region node_modules/jose/dist/webapi/jwe/flattened/decrypt.js
  * `decryptKeyManagement` **(Many-Argument Workhorses)** (Impact: 96.5)
  * `encryptKeyManagement` **(Many-Argument Workhorses)** (Impact: 89.4)
  * `handleKeyObject` **(Compute Cores)** (Impact: 89.2)
  * `validateClaimsSet` **(Defensive Guards)** (Impact: 78.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 54 instances
* *Amplified Cascading Flux:* 267 instances
* *Async & Concurrency (weighted view):* 442
* *State Mutation (weighted view):* 838
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 881`, Structural Keywords (return/def/void/export) `structural_boundaries: 728`, Calls & Signatures With Arguments `args: 295`, Function Declarations `func_start: 292`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 84`, State Mutation `state_mutation: 304`, Duplicated Logic `duplicate_logic: 46`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 172`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 132`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 164.833
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.163636
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/factory-BraleEZU.cjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 11.66)
- **Top Global Matches:** file_cluster_12: 11.66, file_cluster_15: 13.07, file_cluster_10: 13.475
- **Magnitude:** 3715.74 | **LOC:** 5254 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 135.068; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (97.7%), Complexity Load (formerly Cognitive Load) (86.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.5806% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserializeEvent` **(Compute Cores)** (Impact: 118.4)
    * *Intent:* //#endregion //#region src/common/serializers/event.serializer.ts
  * `fetchRequest` **(Defensive Guards)** (Impact: 36.5)
  * `unseal` **(Compute Cores)** (Impact: 33.4)
  * `isJson` **(Defensive Guards)** (Impact: 28.0)
  * `generateKey` **(Compute Cores)** (Impact: 27.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 73 instances
* *Amplified Cascading Flux:* 178 instances
* *Async & Concurrency (weighted view):* 832
* *State Mutation (weighted view):* 715
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 481`, Structural Keywords (return/def/void/export) `structural_boundaries: 1125`, Calls & Signatures With Arguments `args: 605`, Function Declarations `func_start: 548`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 82`, State Mutation `state_mutation: 359`, Duplicated Logic `duplicate_logic: 21`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 137`, Async & Concurrency `concurrency: 467`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 119`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 135.068
  * `Betweenness (structural):` 0.018182 | `Closeness (structural):` 0.181818
  * `Imports (Out-Degree: 1):` webapi-N7c2LUJd.cjs, eventemitter3
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/factory-IqQiyE5J.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 11.372)
- **Top Global Matches:** file_cluster_12: 11.372, file_cluster_15: 12.829, file_cluster_10: 13.277
- **Magnitude:** 3675.72 | **LOC:** 5063 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 135.068; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.3%), Complexity Load (formerly Cognitive Load) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.2735% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserializeEvent` **(Compute Cores)** (Impact: 118.4)
    * *Intent:* //#endregion //#region src/common/serializers/event.serializer.ts
  * `fetchRequest` **(Defensive Guards)** (Impact: 36.5)
  * `unseal` **(Compute Cores)** (Impact: 33.4)
  * `isJson` **(Defensive Guards)** (Impact: 28.0)
  * `generateKey` **(Compute Cores)** (Impact: 27.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 73 instances
* *Amplified Cascading Flux:* 178 instances
* *Async & Concurrency (weighted view):* 830
* *State Mutation (weighted view):* 715
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 481`, Structural Keywords (return/def/void/export) `structural_boundaries: 1094`, Calls & Signatures With Arguments `args: 572`, Function Declarations `func_start: 516`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 82`, State Mutation `state_mutation: 359`, Duplicated Logic `duplicate_logic: 21`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 138`, Async & Concurrency `concurrency: 465`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 119`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 135.068
  * `Betweenness (structural):` 0.018182 | `Closeness (structural):` 0.181818
  * `Imports (Out-Degree: 1):` webapi-CxKOxXjo.mjs, eventemitter3
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/workos-COj1yMhR.d.cts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.454)
- **Top Global Matches:** file_cluster_0: 7.454, file_cluster_12: 8.213, file_cluster_5: 8.388
- **Magnitude:** 831.12 | **LOC:** 5202 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 50.025; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.5%), Concurrency Surface (formerly Concurrency) (85.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.7%)
- **Documentation Coverage:** 79.927% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createRemoteJWKSet` **(Generic / Templated Code)** (Impact: 7.3)
    * *Intent:* * Only a single public key must match the selection process. As shown in the example below when * mu...
  * `encrypt` **(State Mutators)** (Impact: 7.0)
    * *Intent:* /** * Encrypts data using AES-256-GCM algorithm. * * @param plaintext The data to encrypt * @param k...
  * `constructor` **(Compute Cores)** (Impact: 6.2)
  * `constructor` **(State Mutators)** (Impact: 6.2)
  * `isEnabled` **(Compute Cores)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 608`, Structural Keywords (return/def/void/export) `structural_boundaries: 1140`, Calls & Signatures With Arguments `args: 287`, Function Declarations `func_start: 274`, Class / Struct Declarations `class_start: 608`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 10`, Duplicated Logic `duplicate_logic: 31`, Unreferenced Definitions `unreferenced_by_name: 162`
* *Architecture:* Async & Concurrency `concurrency: 195`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 134`, Immutability (const/readonly/final) `immutability_locks: 107`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 50.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` eventemitter3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/workos-DluXltJr.d.mts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.454)
- **Top Global Matches:** file_cluster_0: 7.454, file_cluster_12: 8.213, file_cluster_5: 8.388
- **Magnitude:** 831.12 | **LOC:** 5202 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 50.025; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.5%), Concurrency Surface (formerly Concurrency) (85.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.7%)
- **Documentation Coverage:** 79.927% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createRemoteJWKSet` **(Generic / Templated Code)** (Impact: 7.3)
    * *Intent:* * Only a single public key must match the selection process. As shown in the example below when * mu...
  * `encrypt` **(State Mutators)** (Impact: 7.0)
    * *Intent:* /** * Encrypts data using AES-256-GCM algorithm. * * @param plaintext The data to encrypt * @param k...
  * `constructor` **(Compute Cores)** (Impact: 6.2)
  * `constructor` **(State Mutators)** (Impact: 6.2)
  * `isEnabled` **(Compute Cores)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 608`, Structural Keywords (return/def/void/export) `structural_boundaries: 1140`, Calls & Signatures With Arguments `args: 287`, Function Declarations `func_start: 274`, Class / Struct Declarations `class_start: 608`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 10`, Duplicated Logic `duplicate_logic: 31`, Unreferenced Definitions `unreferenced_by_name: 162`
* *Architecture:* Async & Concurrency `concurrency: 195`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 134`, Immutability (const/readonly/final) `immutability_locks: 107`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 50.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` eventemitter3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/index.cjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.065)
- **Top Global Matches:** file_cluster_11: 6.065, file_cluster_15: 6.344, file_cluster_10: 7.526
- **Magnitude:** 80.98 | **LOC:** 67 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 50.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.6%), Guard Balance (formerly Safety Score) (67.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createHttpClient` **(Defensive Guards)** (Impact: 12.9)
  * `emitWarning` **(Parameter Forwarders)** (Impact: 1.6)
  * `createWebhookClient` **(Interface Declarations)** (Impact: 1.1)
  * `getCryptoProvider` **(Interface Declarations)** (Impact: 1.1)
  * `createActionsClient` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 50.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` factory-BraleEZU.cjs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/index.worker.cjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.493)
- **Top Global Matches:** file_cluster_11: 5.493, file_cluster_15: 5.883, file_cluster_2: 7.778
- **Magnitude:** 71.84 | **LOC:** 60 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 50.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (66.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createHttpClient` **(Defensive Guards)** (Impact: 10.9)
  * `emitWarning` **(Parameter Forwarders)** (Impact: 1.6)
  * `createWebhookClient` **(Interface Declarations)** (Impact: 1.1)
  * `getCryptoProvider` **(Interface Declarations)** (Impact: 1.1)
  * `createActionsClient` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 50.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` factory-BraleEZU.cjs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/index.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.46)
- **Top Global Matches:** file_cluster_11: 6.46, file_cluster_15: 6.757, file_cluster_10: 7.33
- **Magnitude:** 25.42 | **LOC:** 39 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 50.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.6%), Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createHttpClient` **(Defensive Guards)** (Impact: 12.9)
  * `emitWarning` **(Parameter Forwarders)** (Impact: 1.6)
  * `createWebhookClient` **(Interface Declarations)** (Impact: 1.1)
  * `getCryptoProvider` **(Interface Declarations)** (Impact: 1.1)
  * `createActionsClient` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 50.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` factory-IqQiyE5J.mjs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/index.worker.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.409)
- **Top Global Matches:** file_cluster_11: 5.409, file_cluster_15: 5.873, file_cluster_16: 8.016
- **Magnitude:** 20.32 | **LOC:** 34 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 50.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createHttpClient` **(Defensive Guards)** (Impact: 10.9)
  * `emitWarning` **(Parameter Forwarders)** (Impact: 1.6)
  * `createWebhookClient` **(Interface Declarations)** (Impact: 1.1)
  * `getCryptoProvider` **(Interface Declarations)** (Impact: 1.1)
  * `createActionsClient` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 50.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` factory-IqQiyE5J.mjs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 2.36 | **LOC:** 118 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 50.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/package.json` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 2.0 | **LOC:** 100 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 50.025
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

- `package/lib/factory-IqQiyE5J.mjs` -> **Severity: 1.786** (Bridge: 0.0182 * Flux: 98.2539%)
- `package/lib/factory-BraleEZU.cjs` -> **Severity: 1.777** (Bridge: 0.0182 * Flux: 97.7339%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/factory-IqQiyE5J.mjs` -> **Severity: 10.541** (Embedded: 0.1818 * Error Risk: 57.9745%)
- `package/lib/factory-BraleEZU.cjs` -> **Severity: 10.482** (Embedded: 0.1818 * Error Risk: 57.6513%)
- `package/lib/webapi-N7c2LUJd.cjs` -> **Severity: 10.364** (Embedded: 0.1636 * Error Risk: 63.3386%)
- `package/lib/webapi-CxKOxXjo.mjs` -> **Severity: 10.293** (Embedded: 0.1636 * Error Risk: 62.9048%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/webapi-CxKOxXjo.mjs` -> **Severity: 16483.3** (Blast Radius: 164.833 * Doc Risk: 100.0%)
- `package/lib/webapi-N7c2LUJd.cjs` -> **Severity: 16483.3** (Blast Radius: 164.833 * Doc Risk: 100.0%)
- `package/lib/factory-BraleEZU.cjs` -> **Severity: 12639.744** (Blast Radius: 135.068 * Doc Risk: 93.5806%)
- `package/lib/factory-IqQiyE5J.mjs` -> **Severity: 12598.265** (Blast Radius: 135.068 * Doc Risk: 93.2735%)
- `package/lib/workos-COj1yMhR.d.cts` -> **Severity: 3998.348** (Blast Radius: 50.025 * Doc Risk: 79.927%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 688 literal sites + 26 sites through wrappers = 714

- `decodeBase64url` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `package/lib/webapi-CxKOxXjo.mjs`
- `decodeBase64url` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `package/lib/webapi-N7c2LUJd.cjs`
- `unreachable` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `package/lib/factory-BraleEZU.cjs`
- `unreachable` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `package/lib/factory-IqQiyE5J.mjs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3734 call pairs -- scoped 35.4%, unique 0.0%, ambiguous 2.8%, external 61.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 3734 | 35.4% | 0.0% | 2.8% | 61.9% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| eventemitter3 | 4 | 4 | 0 |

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
