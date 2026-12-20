# ARCHITECTURAL_BRIEF: fflib-apex-common
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/apex-enterprise-patterns/fflib-apex-common` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 72 analyzed artifact(s), 7113 LOC.
- **Load-bearing artifact:** `sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls` -- 3 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `.github/workflows/manage.sf.api.versions.yml` -- pulls in 3 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls` at magnitude 466.54 (structural weight, not risk).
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
| Total Artifacts | 77 |
| Analyzed Artifacts (Scanned) | 72 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 7113 |
| Volatility Index | 0.028 |
| % Scanned of codebase = | 93.5% |
| Dominant Lang | APEX |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.551 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0813 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3333 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| XML | 33 | 0 | 45.8% |
| APEX | 31 | 7020 | 43.1% |
| MARKDOWN | 3 | 0 | 4.2% |
| JSON | 3 | 35 | 4.2% |
| YAML | 2 | 58 | 2.8% |

## 4.1 SOURCE ENCODINGS
All 72 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 69%, Large Core Modules (3) 14%, Generic / Templated Code Files 6%, Large Core Modules 4%, Declarative / Non-Code 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 69 | 95.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 4.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 1x Excluded (ignored directory: docs)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.cls`: 1x Excluded (Machine-Generated Source Code Signature: 237 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 32.1 | 3.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 59.8 | 14.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.5 | 7.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 2.3 | 1.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 3.5 | 0.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 99.9 | 11.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 91.7 | 1.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.2 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 20.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 788 | 20 | 32 | `sfdx-source/apex-common/test/classes/fflib_SObjectUnitOfWorkTest.cls` |
| cleanup | 3 | 3 | 0 | `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls` |
| guards | 492 | 20 | 28 | `sfdx-source/apex-common/test/classes/fflib_SObjectUnitOfWorkTest.cls` |
| danger | 135 | 14 | 5 | `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 2 | 2 | 0 | `.github/workflows/deploy.and.test.yml` |
| io | 21 | 6 | 0 | `sfdx-source/apex-common/test/classes/fflib_SObjectUnitOfWorkTest.cls` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 1 | 1 | 0 | `sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls` |
| tests | 384 | 17 | 17 | `sfdx-source/apex-common/test/classes/fflib_QueryFactoryTest.cls` |
| docs | 397 | 33 | 26 | `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls` |
| debt | 25 | 8 | 1 | `sfdx-source/apex-common/main/classes/fflib_Application.cls` |
| mutation | 1440 | 20 | 77 | `sfdx-source/apex-common/test/classes/fflib_SObjectUnitOfWorkTest.cls` |
| dead_code | 249 | 21 | 13 | `sfdx-source/apex-common/test/classes/fflib_SObjectUnitOfWorkTest.cls` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `sfdx-source/apex-common/test/classes/fflib_SObjectUnitOfWorkTest.cls` (Hits: 14)
- `.github/workflows/deploy.and.test.yml` (Hits: 2)
- `sfdx-source/apex-common/test/classes/fflib_SecurityUtilsTest.cls` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **fflib_QueryFactory.cls** (`sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls`) — 3 inbound connections
2. **fflib_SObjectDescribe.cls** (`sfdx-source/apex-common/main/classes/fflib_SObjectDescribe.cls`) — 3 inbound connections
3. **fflib_SObjectUnitOfWork.cls** (`sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls`) — 2 inbound connections
4. **fflib_SecurityUtils.cls** (`sfdx-source/apex-common/main/classes/fflib_SecurityUtils.cls`) — 2 inbound connections
5. **fflib_Objects.cls** (`sfdx-source/apex-common/main/classes/fflib_Objects.cls`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **manage.sf.api.versions.yml** (`.github/workflows/manage.sf.api.versions.yml`) — 3 outbound dependencies
2. **README.md** (`README.md`) — 2 outbound dependencies
3. **deploy.and.test.yml** (`.github/workflows/deploy.and.test.yml`) — 2 outbound dependencies
4. **bug_report.md** (`.github/ISSUE_TEMPLATE/bug_report.md`) — 0 outbound dependencies
5. **feature_request.md** (`.github/ISSUE_TEMPLATE/feature_request.md`) — 0 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `triggerHandler` **(Many-Argument Workhorses)** (@ `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls`) -> Impact: **95.1** | LOC: 44
  * *Intent:* /** * Calls the applicable override methods such as beforeInsert, beforeUpdate etc. based on a Trigger context **/
- `configureQueryFactory` **(Many-Argument Workhorses)** (@ `sfdx-source/apex-common/main/classes/fflib_SObjectSelector.cls`) -> Impact: **52.4** | LOC: 68
  * *Intent:* /** * Configures a QueryFactory instance according to the configuration of this selector **/
- `getFieldPath` **(Many-Argument Workhorses)** (@ `sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls`) -> Impact: **50.1** | LOC: 66
- `isEnabled` **(Compute Cores)** (@ `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls`) -> Impact: **43.2** | LOC: 17
- `toSOQL` **(I/O & Config Routines)** (@ `sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls`) -> Impact: **22.8** | LOC: 56
  * *Intent:* /** * Convert the values provided to this instance into a full SOQL string for use with Database.query * Check to see if subqueries queries need to be...
- `registerUpsert` **(Many-Argument Workhorses)** (@ `sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls`) -> Impact: **22.3** | LOC: 44
  * *Intent:* /** * Register an existing or new record to be upserted when commitWork is called using an external id field, * you may also provide a reference to th...
- `CrudException` **(Stateful Encapsulated Methods)** (@ `sfdx-source/apex-common/main/classes/fflib_SecurityUtils.cls`) -> Impact: **14.9** | LOC: 21
- `FlsException` **(Stateful Encapsulated Methods)** (@ `sfdx-source/apex-common/main/classes/fflib_SecurityUtils.cls`) -> Impact: **13.1** | LOC: 21
- `add` **(Many-Argument Workhorses)** (@ `sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls`) -> Impact: **12.9** | LOC: 35
- `getObject` **(Stateful Encapsulated Methods)** (@ `sfdx-source/apex-common/main/classes/fflib_SObjectDescribe.cls`) -> Impact: **12.7** | LOC: 12
  * *Intent:* /** * **/

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `sfdx-source/apex-common/main/classes` | 42 | 2507.69 | 3.97% | 13.02% |
| `sfdx-source/apex-common/test/classes` | 20 | 1068.96 | 3.2% | 0.0% |
| `.github/workflows` | 2 | 35.16 | 1.6% | 0.0% |
| `config` | 2 | 29.98 | 0.0% | 0.0% |
| `__monolith__` | 2 | 16.5 | 0.0% | 0.0% |
| `sfdx-source/apex-common/main/labels` | 1 | 10.52 | 0.0% | 0.0% |
| `sfdx-source/apex-common/test/classes/mocks` | 1 | 10.52 | 0.0% | 0.0% |
| `.github/ISSUE_TEMPLATE` | 2 | 2.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `sfdx-source/apex-common/main/classes/fflib_SObjectSelector.cls` -> **99.5226%** Exposure
- `sfdx-source/apex-common/main/classes/fflib_Objects.cls` -> **96.7148%** Exposure
- `sfdx-source/apex-common/main/classes/fflib_SObjects.cls` -> **90.2672%** Exposure
- `sfdx-source/apex-common/main/classes/fflib_SObjectDescribe.cls` -> **57.9953%** Exposure
- `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls` -> **57.7152%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `sfdx-source/apex-common/main/classes/fflib_SObjectDescribe.cls` -> **99.9047%** Exposure
- `sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls` -> **99.8382%** Exposure
- `sfdx-source/apex-common/main/classes/fflib_SObjects.cls` -> **99.2406%** Exposure
- `sfdx-source/apex-common/main/classes/fflib_SObjectSelector.cls` -> **98.8217%** Exposure
- `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls` -> **95.7598%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `sfdx-source/apex-common/test/classes/fflib_SObjectUnitOfWorkTest.cls` -> **38** Orphaned Functions | **0** Duplicates
- `sfdx-source/apex-common/test/classes/fflib_QueryFactoryTest.cls` -> **34** Orphaned Functions | **0** Duplicates
- `sfdx-source/apex-common/test/classes/fflib_SObjectSelectorTest.cls` -> **28** Orphaned Functions | **4** Duplicates
- `sfdx-source/apex-common/test/classes/fflib_ApplicationTest.cls` -> **24** Orphaned Functions | **0** Duplicates
- `sfdx-source/apex-common/test/classes/fflib_SObjectDomainTest.cls` -> **15** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `7` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.555)
- **Top Global Matches:** file_cluster_5: 7.555, file_cluster_12: 8.68, file_cluster_0: 10.623
- **Magnitude:** 466.54 | **LOC:** 1126 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.381; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.8%), Guard Balance (formerly Safety Score) (59.0%), Debt Markers (formerly Tech Debt) (57.7%), Complexity Load (formerly Cognitive Load) (18.8%)
- **Documentation Coverage:** 50.9259% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `triggerHandler` **(Many-Argument Workhorses)** (Impact: 95.1)
    * *Intent:* /** * Calls the applicable override methods such as beforeInsert, beforeUpdate etc. based on a Trigg...
  * `isEnabled` **(Compute Cores)** (Impact: 43.2)
  * `getChangedRecords` **(Generic / Templated Code)** (Impact: 12.5)
    * *Intent:* /** * Detects whether any values in context records have changed for given fields as strings * Retur...
  * `getChangedRecords` **(Generic / Templated Code)** (Impact: 12.4)
    * *Intent:* /** * Detects whether any values in context records have changed for given fields as tokens * Return...
  * `handleAfterUpdate` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* /** * Base handler for the Apex Trigger event After Update, checks object security and calls the onV...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 11 instances
* *Manual Memory Allocation (weighted view):* 31
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 70`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 68`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.381
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014085
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.092)
- **Top Global Matches:** file_cluster_0: 7.092, file_cluster_16: 9.191, file_cluster_11: 9.628
- **Magnitude:** 367.12 | **LOC:** 1081 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 31.204; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (90.1%), Guard Balance (formerly Safety Score) (56.7%), Debt Markers (formerly Tech Debt) (13.7%)
- **Documentation Coverage:** 62.1053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `registerUpsert` **(Many-Argument Workhorses)** (Impact: 22.3)
    * *Intent:* /** * Register an existing or new record to be upserted when commitWork is called using an external ...
  * `add` **(Many-Argument Workhorses)** (Impact: 12.9)
  * `registerDirty` **(Many-Argument Workhorses)** (Impact: 11.7)
    * *Intent:* /** * Registers the entire record as dirty or just only the dirty fields if the record was already r...
  * `registerNew` **(State Mutators)** (Impact: 8.7)
    * *Intent:* /** * Register a newly created SObject instance to be inserted when commitWork is called, * you may ...
  * `dmlUpsert` **(Generic / Templated Code)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 57`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 38`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 31.204
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.028169
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.333)
- **Top Global Matches:** file_cluster_0: 8.333, file_cluster_12: 8.925, file_cluster_15: 9.266
- **Magnitude:** 320.44 | **LOC:** 854 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 36.116; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (59.8%), Debt Markers (formerly Tech Debt) (47.5%), Complexity Load (formerly Cognitive Load) (32.1%)
- **Documentation Coverage:** 15.625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFieldPath` **(Many-Argument Workhorses)** (Impact: 50.1)
  * `toSOQL` **(I/O & Config Routines)** (Impact: 22.8)
    * *Intent:* /** * Convert the values provided to this instance into a full SOQL string for use with Database.que...
  * `selectFieldSet` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* /** **/
  * `setSubselectQuery` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* /** * Add a subquery query to this query. If a subquery for this relationship already exists, it wil...
  * `selectSObjectFields` **(Stateful Encapsulated Methods)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 53`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.116
  * `Betweenness (structural):` 0.001107 | `Closeness (structural):` 0.042254
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sfdx-source/apex-common/test/classes/fflib_SObjectSelectorTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.456)
- **Top Global Matches:** file_cluster_0: 7.456, file_cluster_13: 9.935, file_cluster_5: 10.044
- **Magnitude:** 247.5 | **LOC:** 919 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.8%), Complexity Load (formerly Cognitive Load) (11.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.2%)
- **Documentation Coverage:** 97.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertFieldListString` **(Stateful Encapsulated Methods)** (Impact: 7.9)
  * `toSOQL_When_SystemModePolymorphicSelect_Expect_RelatedType` **(I/O & Config Routines)** (Impact: 5.7)
  * `toSOQL_When_PolymorphicSelectInMulticurrency_Expect_RelatedType` **(I/O & Config Routines)** (Impact: 4.5)
  * `testAssertIsAccessible` **(I/O & Config Routines)** (Impact: 4.4)
  * `testCRUDOff` **(I/O & Config Routines)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 37`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 2`, Test Assertions `test: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/test/classes/fflib_SObjectUnitOfWorkTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.099)
- **Top Global Matches:** file_cluster_0: 8.099, file_cluster_13: 9.689, file_cluster_16: 10.678
- **Magnitude:** 204.84 | **LOC:** 1069 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Guard Balance (formerly Safety Score) (48.5%), Complexity Load (formerly Cognitive Load) (6.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.2%)
- **Documentation Coverage:** 83.6066% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertEvents` **(Stateful Encapsulated Methods)** (Impact: 7.5)
    * *Intent:* /** * Assert that actual events exactly match expected events (size, order and name) * and types mat...
  * `addEvent` **(Stateful Encapsulated Methods)** (Impact: 4.9)
  * `testDerivedUnitOfWork_CommitSuccess` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* /** * Create uow with new records and commit * * Testing: * * - Correct events are fired when commit...
  * `onRegisterType` **(Generic / Templated Code)** (Impact: 3.2)
  * `testRegisterUpsert_When_FieldNotOnTargetSObject_Expect_Exception` **(Annotated & Test Methods)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 72`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* File & Network I/O `io: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 12`, Test Assertions `test: 67`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_SObjectSelector.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.596)
- **Top Global Matches:** file_cluster_15: 7.596, file_cluster_11: 7.852, file_cluster_0: 8.021
- **Magnitude:** 179.94 | **LOC:** 560 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Mutation Surface (formerly State Flux) (98.8%), Guard Balance (formerly Safety Score) (55.1%), Complexity Load (formerly Cognitive Load) (21.8%)
- **Documentation Coverage:** 15.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configureQueryFactory` **(Many-Argument Workhorses)** (Impact: 52.4)
    * *Intent:* /** * Configures a QueryFactory instance according to the configuration of this selector **/
  * `configureQueryFactoryFields` **(State Mutators)** (Impact: 7.5)
    * *Intent:* /** * Adds the selectors fields to the given QueryFactory using the given relationship path as a pre...
  * `getOrderBy` **(I/O & Config Routines)** (Impact: 7.2)
    * *Intent:* /** * Override this method to control the default ordering of records returned by the base queries, ...
  * `setDataAccess` **(Compute Cores)** (Impact: 3.4)
  * `fflib_SObjectSelector` **(Stateful Encapsulated Methods)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_SObjects.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.699)
- **Top Global Matches:** file_cluster_5: 6.699, file_cluster_12: 9.049, file_cluster_0: 9.483
- **Magnitude:** 171.9 | **LOC:** 464 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Debt Markers (formerly Tech Debt) (90.3%), Guard Balance (formerly Safety Score) (59.8%), Complexity Load (formerly Cognitive Load) (21.0%)
- **Documentation Coverage:** 29.7297% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setFieldValueByMap` **(Stateful Encapsulated Methods)** (Impact: 9.6)
    * *Intent:* /** */
  * `getRecordsWithAllBlankFieldValues` **(Stateful Encapsulated Methods)** (Impact: 9.4)
    * *Intent:* /** * */
  * `getRecordsWithAllNotBlankFieldValues` **(Stateful Encapsulated Methods)** (Impact: 9.4)
    * *Intent:* /** * */
  * `getRecordsWithBlankFieldValues` **(Stateful Encapsulated Methods)** (Impact: 9.2)
    * *Intent:* /** * */
  * `getRecordsWithNotBlankFieldValues` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* /** * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 26`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_SObjectDescribe.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.419)
- **Top Global Matches:** file_cluster_0: 6.419, file_cluster_15: 8.256, file_cluster_16: 8.412
- **Magnitude:** 165.56 | **LOC:** 363 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 71.502; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (59.6%), Debt Markers (formerly Tech Debt) (58.0%), Complexity Load (formerly Cognitive Load) (32.0%)
- **Documentation Coverage:** 62.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getObject` **(Stateful Encapsulated Methods)** (Impact: 12.7)
    * *Intent:* /** * **/
  * `getField` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* /** * This method provides a simplified shorthand for calling #getFields and getting the provided fi...
  * `containsKey` **(Compute Cores)** (Impact: 9.1)
  * `getDescribe` **(Compute Cores)** (Impact: 7.7)
  * `keySet` **(Generic / Templated Code)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 15`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 71.502
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.06274
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sfdx-source/apex-common/main/classes/fflib_Application.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.507)
- **Top Global Matches:** file_cluster_5: 6.507, file_cluster_12: 9.625, file_cluster_0: 10.719
- **Magnitude:** 118.06 | **LOC:** 461 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Guard Balance (formerly Safety Score) (57.8%), Debt Markers (formerly Tech Debt) (49.1%), Complexity Load (formerly Cognitive Load) (10.5%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newInstance` **(Generic / Templated Code)** (Impact: 11.9)
  * `selectById` **(Generic / Templated Code)** (Impact: 7.8)
    * *Intent:* /** * Helper method to query the given SObject records * Internally creates an instance of the regis...
  * `selectByRelationship` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* /** * Helper method to query related records to those provided, for example * if passed a list of Op...
  * `newInstance` **(Compute Cores)** (Impact: 4.9)
    * *Intent:* /** * Creates a new instance of the associated Apex Class implementing fflib_ISObjectSelector * for ...
  * `newInstance` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* /** * Returns a new instance of the Apex class associated with the given Apex interface * Will retur...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 27`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_SecurityUtils.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.009)
- **Top Global Matches:** file_cluster_5: 7.009, file_cluster_12: 8.182, file_cluster_7: 9.29
- **Magnitude:** 116.36 | **LOC:** 348 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 40.906; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (72.5%), Guard Balance (formerly Safety Score) (53.9%), Debt Markers (formerly Tech Debt) (12.6%), Complexity Load (formerly Cognitive Load) (8.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CrudException` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `FlsException` **(Stateful Encapsulated Methods)** (Impact: 13.1)
  * `checkFieldIsInsertable` **(Type Conversions)** (Impact: 5.5)
    * *Intent:* /** **/
  * `checkFieldIsReadable` **(Type Conversions)** (Impact: 5.5)
    * *Intent:* /** **/
  * `checkFieldIsUpdateable` **(Type Conversions)** (Impact: 5.5)
    * *Intent:* /** **/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 28`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 40.906
  * `Betweenness (structural):` 0.000201 | `Closeness (structural):` 0.044014
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sfdx-source/apex-common/test/classes/fflib_ApplicationTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.101)
- **Top Global Matches:** file_cluster_0: 7.101, file_cluster_13: 9.417, file_cluster_11: 10.225
- **Magnitude:** 111.68 | **LOC:** 626 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (43.7%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 97.4359% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `callingDomainFactoryWithIdsShouldGiveRegisteredImpls` **(I/O & Config Routines)** (Impact: 4.5)
  * `callingSelectoryFactorySelectByIdShouldReturnResults` **(I/O & Config Routines)** (Impact: 4.5)
  * `callingSelectoryFactorySselectByRelationshipPassRelatedIds` **(I/O & Config Routines)** (Impact: 4.5)
  * `callingDomainFactoryShouldGiveRegisteredImplsAndMocks` **(I/O & Config Routines)** (Impact: 3.0)
  * `callingServiceFactoryShouldGiveRegisteredImplsAndMockImpls` **(Annotated & Test Methods)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 1`, Test Assertions `test: 57`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/test/classes/fflib_QueryFactoryTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.798)
- **Top Global Matches:** file_cluster_13: 7.798, file_cluster_0: 8.337, file_cluster_2: 8.923
- **Magnitude:** 110.16 | **LOC:** 733 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (41.3%), Complexity Load (formerly Cognitive Load) (4.4%)
- **Documentation Coverage:** 97.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addChildQuerySameRelationshipAgain_success` **(Annotated & Test Methods)** (Impact: 4.2)
  * `addChildQueriesWithChildRelationshipObjCheckIsAccessible_success` **(Annotated & Test Methods)** (Impact: 4.1)
  * `addChildQueriesWithChildRelationshipObj_success` **(Annotated & Test Methods)** (Impact: 4.1)
  * `createTestUser_noAccess` **(I/O & Config Routines)** (Impact: 3.9)
  * `checkFieldRead_fail` **(Annotated & Test Methods)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 1`, Test Assertions `test: 70`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/test/classes/fflib_SObjectDomainTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.531)
- **Top Global Matches:** file_cluster_5: 7.531, file_cluster_12: 8.986, file_cluster_0: 10.442
- **Magnitude:** 82.06 | **LOC:** 504 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.5%), Complexity Load (formerly Cognitive Load) (6.3%)
- **Documentation Coverage:** 82.3529% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDisableTriggerEventsBehaviour` **(I/O & Config Routines)** (Impact: 9.0)
    * *Intent:* /** * The following tests that the ability to enable/disable all trigger events works as required **...
  * `testObjectSecurity` **(Annotated & Test Methods)** (Impact: 4.1)
  * `createChatterExternalUser` **(Stateful Encapsulated Methods)** (Impact: 2.9)
    * *Intent:* /** * Create test user **/
  * `testGetChangedFieldsAsStrings` **(Annotated & Test Methods)** (Impact: 2.0)
  * `testUpdateValidationFailedWithoutDML` **(Annotated & Test Methods)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 3`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/test/classes/fflib_SecurityUtilsTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.002)
- **Top Global Matches:** file_cluster_15: 8.002, file_cluster_0: 8.275, file_cluster_13: 8.334
- **Magnitude:** 71.46 | **LOC:** 341 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 16.469; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.2%), Complexity Load (formerly Cognitive Load) (10.2%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setupTestUser` **(Defensive Guards)** (Impact: 9.4)
  * `createObjectPermissions` **(Many-Argument Workhorses)** (Impact: 3.2)
  * `createFieldPermissions` **(Parameter Forwarders)** (Impact: 3.0)
  * `getProfile` **(Parameter Forwarders)** (Impact: 1.6)
  * `testSetup` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 2`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.469
  * `Betweenness (structural):` 0.000101 | `Closeness (structural):` 0.014085
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sfdx-source/apex-common/main/classes/fflib_ISObjectUnitOfWork.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.081)
- **Top Global Matches:** file_cluster_0: 6.081, file_cluster_2: 9.81, file_cluster_13: 10.103
- **Magnitude:** 69.97 | **LOC:** 229 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 30`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/test/classes/fflib_SObjectsTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.683)
- **Top Global Matches:** file_cluster_0: 6.683, file_cluster_13: 8.491, file_cluster_2: 10.189
- **Magnitude:** 47.04 | **LOC:** 308 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setRatingByShippingCountry` **(Generic / Templated Code)** (Impact: 2.1)
  * `itShouldReturnFieldValues` **(Annotated & Test Methods)** (Impact: 2.0)
  * `generateDomain` **(Encapsulated Accessors)** (Impact: 1.8)
  * `selectByShippingCountry` **(Generic / Templated Code)** (Impact: 1.8)
  * `selectByRating` **(Generic / Templated Code)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 26`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_StringBuilder.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.58)
- **Top Global Matches:** file_cluster_0: 5.58, file_cluster_11: 8.637, file_cluster_15: 9.053
- **Magnitude:** 42.02 | **LOC:** 157 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.381; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.0%), Mutation Surface (formerly State Flux) (39.5%), Debt Markers (formerly Tech Debt) (22.0%), Complexity Load (formerly Cognitive Load) (5.6%)
- **Documentation Coverage:** 52.9412% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FieldListBuilder` **(Generic / Templated Code)** (Impact: 9.2)
  * `MultiCurrencyFieldListBuilder` **(Generic / Templated Code)** (Impact: 3.9)
  * `toString` **(Interface Declarations)** (Impact: 3.0)
  * `getStringValue` **(Parameter Forwarders)** (Impact: 1.7)
  * `fflib_StringBuilder` **(Generic / Templated Code)** (Impact: 1.6)
    * *Intent:* /** * Construct a StringBuilder with the given values **/
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.381
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014085
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sfdx-source/apex-common/main/classes/fflib_Objects.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.126)
- **Top Global Matches:** file_cluster_0: 6.126, file_cluster_11: 9.057, file_cluster_15: 9.529
- **Magnitude:** 40.56 | **LOC:** 113 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.381; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.7%), Guard Balance (formerly Safety Score) (48.1%), Mutation Surface (formerly State Flux) (34.6%), Complexity Load (formerly Cognitive Load) (8.9%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `containsAll` **(Defensive Guards)** (Impact: 7.6)
  * `containsNot` **(Defensive Guards)** (Impact: 7.6)
  * `containsAll` **(Generic / Templated Code)** (Impact: 3.1)
  * `containsNot` **(Generic / Templated Code)** (Impact: 3.1)
  * `contains` **(Defensive Guards)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.381
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014085
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sfdx-source/apex-common/main/classes/fflib_IObjects.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.469)
- **Top Global Matches:** file_cluster_0: 5.469, file_cluster_2: 9.485, file_cluster_13: 9.573
- **Magnitude:** 37.86 | **LOC:** 84 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/test/classes/fflib_SObjectDescribeTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.189)
- **Top Global Matches:** file_cluster_13: 7.189, file_cluster_0: 7.707, file_cluster_2: 8.877
- **Magnitude:** 36.54 | **LOC:** 184 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (7.3%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simpleAccountFieldDescribe` **(I/O & Config Routines)** (Impact: 3.0)
  * `simpleAccountFieldSetDescribe` **(Annotated & Test Methods)** (Impact: 2.9)
  * `getAccountDescribes` **(Annotated & Test Methods)** (Impact: 2.4)
  * `getDescribe_badInput` **(Annotated & Test Methods)** (Impact: 1.5)
    * *Intent:* /** * Verify that the different ways of getting your hands on an fflib_SObjectDescribe instance all ...
  * `NamespacedAttributeMap_implementations` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/test/classes/fflib_StringBuilderTest.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.802)
- **Top Global Matches:** file_cluster_0: 6.802, file_cluster_13: 10.817, file_cluster_2: 11.216
- **Magnitude:** 29.52 | **LOC:** 115 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.9%), Complexity Load (formerly Cognitive Load) (12.4%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testMultiCurrencyFieldListBuilder` **(Generic / Templated Code)** (Impact: 2.6)
  * `testFieldListBuilder` **(Generic / Templated Code)** (Impact: 1.5)
  * `testfflib_StringBuilder1` **(State Mutators)** (Impact: 1.4)
  * `testfflib_StringBuilder2` **(Generic / Templated Code)** (Impact: 1.4)
  * `testCommaDelimitedBuilder1` **(State Mutators)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_IDomainFactory.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.161)
- **Top Global Matches:** file_cluster_0: 6.161, file_cluster_2: 10.633, file_cluster_13: 10.659
- **Magnitude:** 26.0 | **LOC:** 32 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_IUnitOfWorkFactory.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.297)
- **Top Global Matches:** file_cluster_0: 6.297, file_cluster_2: 9.724, file_cluster_13: 9.833
- **Magnitude:** 26.0 | **LOC:** 32 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_ISObjects.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.386)
- **Top Global Matches:** file_cluster_0: 5.386, file_cluster_2: 9.493, file_cluster_13: 9.519
- **Magnitude:** 23.12 | **LOC:** 42 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sfdx-source/apex-common/main/classes/fflib_ISelectorFactory.cls` (APEX | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.325)
- **Top Global Matches:** file_cluster_0: 6.325, file_cluster_2: 10.919, file_cluster_13: 10.935
- **Magnitude:** 23.12 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `sfdx-source/apex-common/test/classes/fflib_SObjectSelectorTest.cls` -> **nwcm** (100.0% isolated ownership) | Magnitude: 247.5

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls` -> **Severity: 0.111** (Bridge: 0.0011 * Flux: 99.8382%)
- `sfdx-source/apex-common/main/classes/fflib_SecurityUtils.cls` -> **Severity: 0.015** (Bridge: 0.0002 * Flux: 72.5276%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `sfdx-source/apex-common/main/classes/fflib_SObjectDescribe.cls` -> **Severity: 3.738** (Embedded: 0.0627 * Error Risk: 59.5816%)
- `sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls` -> **Severity: 2.525** (Embedded: 0.0423 * Error Risk: 59.7588%)
- `sfdx-source/apex-common/main/classes/fflib_SecurityUtils.cls` -> **Severity: 2.372** (Embedded: 0.044 * Error Risk: 53.8811%)
- `sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls` -> **Severity: 1.598** (Embedded: 0.0282 * Error Risk: 56.7155%)
- `sfdx-source/apex-common/main/classes/fflib_SObjectDomain.cls` -> **Severity: 0.831** (Embedded: 0.0141 * Error Risk: 59.0266%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `sfdx-source/apex-common/main/classes/fflib_SObjectDescribe.cls` -> **Severity: 4494.408** (Blast Radius: 71.502 * Doc Risk: 62.8571%)
- `sfdx-source/apex-common/main/classes/fflib_Objects.cls` -> **Severity: 1973.631** (Blast Radius: 21.381 * Doc Risk: 92.3077%)
- `sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls` -> **Severity: 1937.934** (Blast Radius: 31.204 * Doc Risk: 62.1053%)
- `sfdx-source/apex-common/test/classes/fflib_SecurityUtilsTest.cls` -> **Severity: 1463.911** (Blast Radius: 16.469 * Doc Risk: 88.8889%)
- `sfdx-source/apex-common/test/classes/fflib_ObjectsTest.cls` -> **Severity: 1155.7** (Blast Radius: 11.557 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2231 call pairs -- scoped 22.6%, unique 3.2%, ambiguous 34.0%, external 40.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| apex | 2231 | 22.6% | 3.2% | 34.0% | 40.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 21 source files by call graph, 0 headers by include count, 51 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `sfdx-source/apex-common/main/classes/fflib_SObjectDescribe.cls` | 14 | 109 | 235 |
| `sfdx-source/apex-common/main/classes/fflib_Objects.cls` | 12 | 41 | 98 |
| `sfdx-source/apex-common/main/classes/fflib_QueryFactory.cls` | 7 | 64 | 93 |
| `sfdx-source/apex-common/main/classes/fflib_SObjectSelector.cls` | 3 | 28 | 40 |
| `sfdx-source/apex-common/main/classes/fflib_SObjectUnitOfWork.cls` | 3 | 39 | 47 |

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
