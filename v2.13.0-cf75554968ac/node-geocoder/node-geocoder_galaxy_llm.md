# ARCHITECTURAL_BRIEF: node-geocoder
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
- **Scope:** 37 analyzed artifact(s), 3185 LOC.
- **Load-bearing artifact:** `package/lib/geocoder/abstractgeocoder.js` -- 19 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/geocoderfactory.js` -- pulls in 27 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/geocoder/googlegeocoder.js` at magnitude 293.46 (structural weight, not risk).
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
| Total Artifacts | 38 |
| Analyzed Artifacts (Scanned) | 37 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1 |
| Total LOC | 3185 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 97.4% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1664 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.7956 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5514 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 32 | 3185 | 86.5% |
| MARKDOWN | 3 | 0 | 8.1% |
| PLAINTEXT | 2 | 0 | 5.4% |

## 4.1 SOURCE ENCODINGS
All 37 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Compute Cores Files 43%, Data / Markup / Trivial 19%, Large Core Modules (3) 19%, State Mutators Files 14%, Callbacks & Closures Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 32 | 86.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 13.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1*

**Composition by Extension & Reason:**
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.2 | 47.6 | 49.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 50.6 | 77.8 | 63.3 | 62.7 | 54.8 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 31.5 | 2.6 | 80.0 |
| Connectivity (formerly API Exposure) | 3.5 | 45.9 | 29.9 | 31.5 | 20.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 14.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 16.8 | 100.0 | 92.7 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 30.8 | 14.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4 | 1 | 0 | `package/lib/geocoder/heregeocoder.js` |
| cleanup | 0 | 0 | 0 | - |
| guards | 14 | 5 | 1 | `package/lib/geocoder/aplacegeocoder.js` |
| danger | 55 | 21 | 4 | `package/lib/geocoder/tomtomgeocoder.js` |
| concurrency | 53 | 6 | 3 | `package/lib/geocoder/heregeocoder.js` |
| connectivity | 85 | 32 | 4 | `package/lib/geocoder/heregeocoder.js` |
| io | 0 | 0 | 0 | - |
| crypto | 1 | 1 | 0 | `package/lib/geocoder/googlegeocoder.js` |
| ipc | 0 | 0 | 0 | - |
| time | 2 | 1 | 0 | `package/lib/geocoder/agolgeocoder.js` |
| serialization | 5 | 3 | 0 | `package/lib/geocoder/agolgeocoder.js` |
| regex | 14 | 5 | 1 | `package/lib/formatter/stringformatter.js` |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 83 | 26 | 4 | `package/lib/geocoder/locationiqgeocoder.js` |
| debt | 0 | 0 | 0 | - |
| mutation | 1038 | 32 | 67 | `package/lib/geocoder/googlegeocoder.js` |
| dead_code | 0 | 0 | 0 | - |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/CHANGELOG.md` (Hits: 0)
- `package/CONTRIBUTING.md` (Hits: 0)
- `package/README.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **abstractgeocoder.js** (`package/lib/geocoder/abstractgeocoder.js`) — 19 inbound connections
2. **valueerror.js** (`package/lib/error/valueerror.js`) — 3 inbound connections
3. **openstreetmapgeocoder.js** (`package/lib/geocoder/openstreetmapgeocoder.js`) — 3 inbound connections
4. **httperror.js** (`package/lib/error/httperror.js`) — 1 inbound connections
5. **gpxformatter.js** (`package/lib/formatter/gpxformatter.js`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **geocoderfactory.js** (`package/lib/geocoderfactory.js`) — 27 outbound dependencies
2. **aplacegeocoder.js** (`package/lib/geocoder/aplacegeocoder.js`) — 4 outbound dependencies
3. **googlegeocoder.js** (`package/lib/geocoder/googlegeocoder.js`) — 4 outbound dependencies
4. **datasciencetoolkitgeocoder.js** (`package/lib/geocoder/datasciencetoolkitgeocoder.js`) — 3 outbound dependencies
5. **geocodiogeocoder.js** (`package/lib/geocoder/geocodiogeocoder.js`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_getGeocoder` **(Many-Argument Workhorses)** (@ `package/lib/geocoderfactory.js`) -> Impact: **51.5** | LOC: 110
  * *Intent:* /** * Return a geocoder adapter by name */
- `_formatResult` **(Compute Cores)** (@ `package/lib/geocoder/googlegeocoder.js`) -> Impact: **42.1** | LOC: 107
- `_geocode` **(Compute Cores)** (@ `package/lib/geocoder/googlegeocoder.js`) -> Impact: **38.7** | LOC: 82
  * *Intent:* /** * Geocode */
- `_geocode` **(Many-Argument Workhorses)** (@ `package/lib/geocoder/aplacegeocoder.js`) -> Impact: **36.7** | LOC: 75
- `_formatResult` **(Compute Cores)** (@ `package/lib/geocoder/heregeocoder.js`) -> Impact: **32.2** | LOC: 51
- `_geocode` **(Compute Cores)** (@ `package/lib/geocoder/opendatafrancegeocoder.js`) -> Impact: **28.6** | LOC: 53
  * *Intent:* /** * Geocode */
- `_geocode` **(Compute Cores)** (@ `package/lib/geocoder/opencagegeocoder.js`) -> Impact: **28.3** | LOC: 46
  * *Intent:* /** * Geocode */
- `_geocode` **(Compute Cores)** (@ `package/lib/geocoder/heregeocoder.js`) -> Impact: **26.9** | LOC: 53
  * *Intent:* /** * Geocode */
- `__pollJobStatusAndFetchResults` **(Compute Cores)** (@ `package/lib/geocoder/tomtomgeocoder.js`) -> Impact: **26.3** | LOC: 42
- `_geocode` **(Compute Cores)** (@ `package/lib/geocoder/mapquestgeocoder.js`) -> Impact: **24.7** | LOC: 43
  * *Intent:* /** * Geocode */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib/geocoder` | 23 | 2600.8 | 52.44% | 0.0% |
| `package/lib` | 3 | 197.38 | 24.12% | 0.0% |
| `package/lib/httpadapter` | 1 | 114.92 | 99.18% | 0.0% |
| `package/lib/formatter` | 2 | 46.88 | 47.17% | 0.0% |
| `package/lib/error` | 2 | 29.84 | 25.5% | 0.0% |
| `package` | 6 | 24.66 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/lib/geocoder/aplacegeocoder.js` -> **100.0%** Exposure
- `package/lib/geocoder/datasciencetoolkitgeocoder.js` -> **100.0%** Exposure
- `package/lib/geocoder/googlegeocoder.js` -> **100.0%** Exposure
- `package/lib/geocoder/locationiqgeocoder.js` -> **100.0%** Exposure
- `package/lib/geocoder/mapquestgeocoder.js` -> **100.0%** Exposure

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `36` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/geocoder/googlegeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.743)
- **Top Global Matches:** file_cluster_8: 6.743, file_cluster_6: 13.154, file_cluster_4: 21.589
- **Magnitude:** 293.46 | **LOC:** 356 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%), Complexity Load (formerly Cognitive Load) (73.3%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_formatResult` **(Compute Cores)** (Impact: 42.1)
  * `_geocode` **(Compute Cores)** (Impact: 38.7)
    * *Intent:* /** * Geocode */
  * `_reverse` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* /** * Reverse geocoding */
  * `_prepareQueryString` **(I/O & Config Routines)** (Impact: 10.6)
  * `GoogleGeocoder` **(State Mutators)** (Impact: 9.7)
    * *Intent:* /** * Constructor */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 58`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, crypto, url, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/heregeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.323)
- **Top Global Matches:** file_cluster_4: 7.323, file_cluster_9: 10.945, file_cluster_15: 11.326
- **Magnitude:** 285.46 | **LOC:** 459 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (96.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.4%)
- **Documentation Coverage:** 64.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_formatResult` **(Compute Cores)** (Impact: 32.2)
  * `_geocode` **(Compute Cores)** (Impact: 26.9)
    * *Intent:* /** * Geocode */
  * `_getJobResults` **(Compute Cores)** (Impact: 20.1)
  * `constructor` **(Compute Cores)** (Impact: 11.0)
  * `_prepareQueryString` **(I/O & Config Routines)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 34 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 0.000877 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 2):` valueerror, abstractgeocoder, readline
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/aplacegeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.268)
- **Top Global Matches:** file_cluster_6: 8.268, file_cluster_4: 8.515, file_cluster_9: 14.193
- **Magnitude:** 252.32 | **LOC:** 313 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.6%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 36.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `_formatResult` **(Compute Cores)** (Impact: 24.6)
  * `APlaceGeocoder` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* /** * APlaceGeocoder Constructor */
  * `_reverse` **(Defensive Guards)** (Impact: 17.8)
  * `geocode` **(Compute Cores)** (Impact: 13.1)
    * *Intent:* /** * Geocode */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 0.000877 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 2):` valueerror.js, abstractgeocoder, net, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/agolgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.905)
- **Top Global Matches:** file_cluster_9: 5.905, file_cluster_15: 9.926, file_cluster_16: 10.331
- **Magnitude:** 201.74 | **LOC:** 274 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 13.806; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AGOLGeocoder` **(Compute Cores)** (Impact: 20.5)
    * *Intent:* /** * Constructor */
  * `_formatResult` **(Compute Cores)** (Impact: 20.5)
  * `geocode` **(Compute Cores)** (Impact: 19.9)
    * *Intent:* /** * Geocode */
  * `reverse` **(Compute Cores)** (Impact: 14.2)
    * *Intent:* /** * Reverse geocoding */
  * `execute` **(Many-Argument Workhorses)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 0):` net
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/opendatafrancegeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.957)
- **Top Global Matches:** file_cluster_9: 6.957, file_cluster_15: 9.059, file_cluster_11: 9.763
- **Magnitude:** 168.8 | **LOC:** 183 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (61.8%)
- **Documentation Coverage:** 12.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Compute Cores)** (Impact: 28.6)
    * *Intent:* /** * Geocode */
  * `_formatResult` **(Compute Cores)** (Impact: 19.1)
  * `_reverse` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* /** * Reverse geocoding */
  * `_getCommonParams` **(Interface Declarations)** (Impact: 4.8)
    * *Intent:* /** * Prepare common params * */
  * `OpendataFranceGeocoder` **(State Mutators)** (Impact: 2.0)
    * *Intent:* /** * Constructor */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/openstreetmapgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.5)
- **Top Global Matches:** file_cluster_9: 7.5, file_cluster_15: 8.464, file_cluster_10: 9.061
- **Magnitude:** 157.02 | **LOC:** 169 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 37.276; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.7%), Complexity Load (formerly Cognitive Load) (62.5%)
- **Documentation Coverage:** 18.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Compute Cores)** (Impact: 19.4)
    * *Intent:* /** * Geocode */
  * `_formatResult` **(Compute Cores)** (Impact: 15.7)
  * `_reverse` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* /** * Reverse geocoding */
  * `OpenStreetMapGeocoder` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* /** * Constructor */
  * `_getCommonParams` **(Interface Declarations)** (Impact: 4.8)
    * *Intent:* /** * Prepare common params * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.276
  * `Betweenness (structural):` 0.003258 | `Closeness (structural):` 0.088889
  * `Imports (Out-Degree: 1):` abstractgeocoder, util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/tomtomgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.12)
- **Top Global Matches:** file_cluster_15: 8.12, file_cluster_10: 8.428, file_cluster_9: 8.606
- **Magnitude:** 154.72 | **LOC:** 222 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.3%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__pollJobStatusAndFetchResults` **(Compute Cores)** (Impact: 26.3)
  * `__createJob` **(Compute Cores)** (Impact: 17.1)
  * `_geocode` **(Compute Cores)** (Impact: 13.9)
    * *Intent:* /** * Geocode */
  * `TomTomGeocoder` **(State Mutators)** (Impact: 5.5)
    * *Intent:* /** * Constructor */
  * `__parseBatchResults` **(Callbacks & Closures)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/opencagegeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.736)
- **Top Global Matches:** file_cluster_15: 7.736, file_cluster_9: 7.968, file_cluster_11: 8.35
- **Magnitude:** 132.74 | **LOC:** 159 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%), Complexity Load (formerly Cognitive Load) (55.4%)
- **Documentation Coverage:** 12.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Compute Cores)** (Impact: 28.3)
    * *Intent:* /** * Geocode */
  * `_reverse` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* /** * Reverse geocoding */
  * `OpenCageGeocoder` **(State Mutators)** (Impact: 6.7)
    * *Intent:* /** * Constructor */
  * `_formatResult` **(Compute Cores)** (Impact: 5.2)
  * `_getCommonParams` **(Interface Declarations)** (Impact: 2.5)
    * *Intent:* /** * Prepare common params * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/locationiqgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.835)
- **Top Global Matches:** file_cluster_10: 7.835, file_cluster_15: 8.419, file_cluster_11: 8.879
- **Magnitude:** 127.28 | **LOC:** 175 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 9.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Compute Cores)** (Impact: 23.1)
    * *Intent:* /** * Geocode * Value to geocode (Adress String or parameters as specified over at * http://location...
  * `_formatResult` **(Compute Cores)** (Impact: 17.2)
  * `_reverse` **(Callbacks & Closures)** (Impact: 8.4)
    * *Intent:* /** * Reverse geocoding */
  * `LocationIQGeocoder` **(State Mutators)** (Impact: 5.7)
    * *Intent:* /** * Constructor * * Geocoder for LocationIQ * http://locationiq.org/#docs * */
  * `_forceParams` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Adds parameters that are enforced * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, querystring, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/httpadapter/fetchadapter.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.81)
- **Top Global Matches:** file_cluster_9: 7.81, file_cluster_15: 8.089, file_cluster_11: 8.801
- **Magnitude:** 114.92 | **LOC:** 104 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Complexity Load (formerly Cognitive Load) (99.2%), Guard Balance (formerly Safety Score) (55.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `post` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `constructor` **(Parameter Forwarders)** (Impact: 3.1)
  * `supportsHttps` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 0.001587 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` httperror.js, bluebird, node-fetch
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoderfactory.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.556)
- **Top Global Matches:** file_cluster_8: 9.556, file_cluster_6: 11.233, file_cluster_4: 18.862
- **Magnitude:** 102.26 | **LOC:** 219 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 24.135; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getGeocoder` **(Many-Argument Workhorses)** (Impact: 51.5)
    * *Intent:* /** * Return a geocoder adapter by name */
  * `getGeocoder` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* /** * Return a geocoder */
  * `_getFormatter` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* /** * Return an formatter adapter by name */
  * `_getHttpAdapter` **(Parameter Forwarders)** (Impact: 3.7)
    * *Intent:* /** * Return an http adapter by name */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 27`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.135
  * `Betweenness (structural):` 0.02381 | `Closeness (structural):` 0.027778
  * `Imports (Out-Degree: 27):` gpxformatter.js, stringformatter.js, geocoder.js, agolgeocoder.js, aplacegeocoder.js, datasciencetoolkitgeocoder.js, freegeoipgeocoder.js, geocodiogeocoder.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/mapboxgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.607)
- **Top Global Matches:** file_cluster_10: 6.607, file_cluster_15: 6.785, file_cluster_11: 7.167
- **Magnitude:** 91.22 | **LOC:** 171 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.8%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_formatResult` **(Compute Cores)** (Impact: 14.8)
  * `_geocode` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* /** * Geocode */
  * `_reverse` **(Compute Cores)** (Impact: 8.2)
    * *Intent:* /** * Reverse geocoding */
  * `constructor` **(Compute Cores)** (Impact: 5.6)
  * `_prepareQueryString` **(Callbacks & Closures)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/mapquestgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.446)
- **Top Global Matches:** file_cluster_15: 6.446, file_cluster_10: 7.801, file_cluster_16: 8.463
- **Magnitude:** 90.26 | **LOC:** 118 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.3%), Complexity Load (formerly Cognitive Load) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Compute Cores)** (Impact: 24.7)
    * *Intent:* /** * Geocode */
  * `_reverse` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * Reverse geocoding */
  * `MapQuestGeocoder` **(State Mutators)** (Impact: 5.7)
    * *Intent:* /** * Constructor */
  * `_formatResult` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, querystring, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.574)
- **Top Global Matches:** file_cluster_10: 6.574, file_cluster_15: 9.204, file_cluster_16: 9.913
- **Magnitude:** 88.98 | **LOC:** 123 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 13.806; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.8%), Complexity Load (formerly Cognitive Load) (52.4%)
- **Documentation Coverage:** 23.5294% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_filter` **(Compute Cores)** (Impact: 11.1)
  * `_format` **(Callbacks & Closures)** (Impact: 7.2)
  * `geocode` **(Callbacks & Closures)** (Impact: 2.5)
    * *Intent:* /** * Geocode a value (address or ip) */
  * `reverse` **(Callbacks & Closures)** (Impact: 2.4)
    * *Intent:* /** * Reverse geocoding */
  * `batchGeocode` **(Callbacks & Closures)** (Impact: 2.2)
    * *Intent:* /** * Batch geocode * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 0):` bluebird
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/yandexgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.322)
- **Top Global Matches:** file_cluster_15: 6.322, file_cluster_10: 7.037, file_cluster_16: 8.433
- **Magnitude:** 88.84 | **LOC:** 146 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (54.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 37.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_processOptionsToParams` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `_findKey` **(Compute Cores)** (Impact: 7.9)
  * `_geocode` **(Callbacks & Closures)** (Impact: 6.3)
    * *Intent:* /** * Geocode */
  * `_formatResult` **(Parameter Forwarders)** (Impact: 2.2)
  * `_reverse` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* /** * Reverse geocoding */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/abstractgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.993)
- **Top Global Matches:** file_cluster_15: 7.993, file_cluster_10: 8.041, file_cluster_9: 8.821
- **Magnitude:** 86.74 | **LOC:** 124 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **2**; blast radius 244.226; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.4%), Concurrency Surface (formerly Concurrency) (53.6%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `geocode` **(Compute Cores)** (Impact: 22.6)
    * *Intent:* /** * Geocode */
  * `AbstractGeocoder` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* /** * AbstractGeocoder Constructor */
  * `batchGeocode` **(Callbacks & Closures)** (Impact: 6.1)
    * *Intent:* /** * Batch Geocode */
  * `reverse` **(Parameter Forwarders)** (Impact: 3.8)
    * *Intent:* /** * Reverse geocoding */
  * `formatGeocoderName` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 244.226
  * `Betweenness (structural):` 0.015079 | `Closeness (structural):` 0.524802
  * `Imports (Out-Degree: 1):` valueerror.js, net
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/teleportgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.39)
- **Top Global Matches:** file_cluster_9: 6.39, file_cluster_15: 8.138, file_cluster_16: 9.453
- **Magnitude:** 81.94 | **LOC:** 136 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_formatResult` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `_reverse` **(Compute Cores)** (Impact: 11.9)
    * *Intent:* /** * Reverse geocoding * */
  * `_geocode` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* /** * Geocode * */
  * `getEmbeddedPath` **(Compute Cores)** (Impact: 7.7)
  * `TeleportGeocoder` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* /** * Constructor */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/openmapquestgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.049)
- **Top Global Matches:** file_cluster_15: 7.049, file_cluster_10: 7.324, file_cluster_2: 8.007
- **Magnitude:** 70.78 | **LOC:** 124 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.4%), Complexity Load (formerly Cognitive Load) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 12.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_reverse` **(Compute Cores)** (Impact: 11.9)
    * *Intent:* /** * Reverse geocoding */
  * `_geocode` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* /** * Geocode */
  * `OpenMapQuestGeocoder` **(State Mutators)** (Impact: 5.8)
    * *Intent:* /** * Constructor */
  * `_formatResult` **(I/O & Config Routines)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, querystring, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/geocodiogeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.731)
- **Top Global Matches:** file_cluster_10: 6.731, file_cluster_15: 6.755, file_cluster_2: 7.496
- **Magnitude:** 62.54 | **LOC:** 113 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.9%), Complexity Load (formerly Cognitive Load) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Compute Cores)** (Impact: 8.5)
    * *Intent:* /** * Geocode */
  * `_reverse` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* /** * Reverse geocoding */
  * `GeocodioGeocoder` **(State Mutators)** (Impact: 5.7)
    * *Intent:* /** * Constructor */
  * `_formatResult` **(Compute Cores)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, querystring, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/mapzengeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.767)
- **Top Global Matches:** file_cluster_10: 6.767, file_cluster_15: 6.888, file_cluster_2: 7.694
- **Magnitude:** 62.04 | **LOC:** 106 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.6%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Compute Cores)** (Impact: 8.2)
    * *Intent:* /** * Geocode */
  * `_reverse` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* /** * Reverse geocoding */
  * `MapzenGeocoder` **(State Mutators)** (Impact: 5.8)
    * *Intent:* /** * Constructor */
  * `_formatResult` **(Compute Cores)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, querystring, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/virtualearth.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.398)
- **Top Global Matches:** file_cluster_15: 6.398, file_cluster_10: 7.104, file_cluster_2: 8.297
- **Magnitude:** 47.12 | **LOC:** 98 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.7%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_reverse` **(Compute Cores)** (Impact: 8.2)
    * *Intent:* /** * Reverse geocoding */
  * `_geocode` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * Geocode */
  * `VirtualEarthGeocoder` **(State Mutators)** (Impact: 5.6)
    * *Intent:* /** * Constructor */
  * `_formatResult` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/smartystreetsgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.626)
- **Top Global Matches:** file_cluster_10: 6.626, file_cluster_15: 7.061, file_cluster_2: 8.649
- **Magnitude:** 47.04 | **LOC:** 91 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SmartyStreets` **(State Mutators)** (Impact: 6.5)
    * *Intent:* /** * SmartyStreets Constructor */
  * `geocode` **(Callbacks & Closures)** (Impact: 6.4)
    * *Intent:* /** * Geocode */
  * `reverse` **(Parameter Forwarders)** (Impact: 4.3)
    * *Intent:* /** * Reverse geocoding */
  * `_formatResult` **(Compute Cores)** (Impact: 3.7)
    * *Intent:* /** * Format Result **/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/geocoder/datasciencetoolkitgeocoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.437)
- **Top Global Matches:** file_cluster_15: 7.437, file_cluster_10: 7.742, file_cluster_9: 8.459
- **Magnitude:** 46.84 | **LOC:** 75 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 13.806; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_geocode` **(Compute Cores)** (Impact: 12.0)
    * *Intent:* /** * Geocode */
  * `_endpoint` **(Compute Cores)** (Impact: 4.9)
    * *Intent:* /** * Build DSTK endpoint, allows for local DSTK installs */
  * `DataScienceToolkitGeocoder` **(State Mutators)** (Impact: 2.0)
    * *Intent:* /** * Constructor */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 1):` abstractgeocoder, net, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/formatter/gpxformatter.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.518)
- **Top Global Matches:** file_cluster_10: 6.518, file_cluster_15: 7.582, file_cluster_2: 8.063
- **Magnitude:** 25.02 | **LOC:** 23 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 13.806; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (58.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format` **(Compute Cores)** (Impact: 3.6)
  * `GpxFormatter` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.806
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.037037
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/error/httperror.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.027)
- **Top Global Matches:** file_cluster_10: 7.027, file_cluster_15: 7.332, file_cluster_2: 7.824
- **Magnitude:** 23.86 | **LOC:** 20 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 24.781; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HttpError` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.781
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.041667
  * `Imports (Out-Degree: 0):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `package/lib/geocoder/geocodiogeocoder.js` (JAVASCRIPT) | Magnitude: 62.54 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 15), State Mutation (state_mutation: 14)
- `package/lib/geocoder/freegeoipgeocoder.js` (JAVASCRIPT) | Magnitude: 22.1 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), State Mutation (state_mutation: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4)
- `package/lib/geocoder/mapzengeocoder.js` (JAVASCRIPT) | Magnitude: 62.04 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 15), State Mutation (state_mutation: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `package/lib/geocoder/abstractgeocoder.js` (JAVASCRIPT) | Magnitude: 86.74 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Branches & Conditionals (branch: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/lib/geocoderfactory.js` -> **Severity: 2.208** (Bridge: 0.0238 * Flux: 92.7157%)
- `package/lib/geocoder/abstractgeocoder.js` -> **Severity: 1.508** (Bridge: 0.0151 * Flux: 99.9972%)
- `package/lib/geocoder/openstreetmapgeocoder.js` -> **Severity: 0.326** (Bridge: 0.0033 * Flux: 100.0%)
- `package/lib/httpadapter/fetchadapter.js` -> **Severity: 0.158** (Bridge: 0.0016 * Flux: 99.7357%)
- `package/lib/geocoder/aplacegeocoder.js` -> **Severity: 0.088** (Bridge: 0.0009 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/geocoder/abstractgeocoder.js` -> **Severity: 32.77** (Embedded: 0.5248 * Error Risk: 62.4434%)
- `package/lib/error/valueerror.js` -> **Severity: 17.38** (Embedded: 0.3333 * Error Risk: 52.1415%)
- `package/lib/geocoder/openstreetmapgeocoder.js` -> **Severity: 6.911** (Embedded: 0.0889 * Error Risk: 77.7484%)
- `package/lib/geocoder/opendatafrancegeocoder.js` -> **Severity: 2.883** (Embedded: 0.037 * Error Risk: 77.8337%)
- `package/lib/geocoder/googlegeocoder.js` -> **Severity: 2.748** (Embedded: 0.037 * Error Risk: 74.1997%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/error/valueerror.js` -> **Severity: 23236.0** (Blast Radius: 232.36 * Doc Risk: 100.0%)
- `package/lib/geocoder/abstractgeocoder.js` -> **Severity: 3488.939** (Blast Radius: 244.226 * Doc Risk: 14.2857%)
- `package/lib/error/httperror.js` -> **Severity: 2478.1** (Blast Radius: 24.781 * Doc Risk: 100.0%)
- `package/lib/formatter/gpxformatter.js` -> **Severity: 1380.6** (Blast Radius: 13.806 * Doc Risk: 100.0%)
- `package/lib/formatter/stringformatter.js` -> **Severity: 1380.6** (Blast Radius: 13.806 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 489 call pairs -- scoped 11.7%, unique 0.0%, ambiguous 17.0%, external 71.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 489 | 11.7% | 0.0% | 17.0% | 71.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 31 source files by call graph, 0 headers by include count, 6 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/lib/httpadapter/fetchadapter.js` | 6 (+16 possible) | 6 | 2 |
| `package/lib/error/valueerror.js` | 3 | 4 | 0 |
| `package/lib/error/httperror.js` | 1 | 2 | 2 |
| `package/lib/formatter/gpxformatter.js` | 1 | 1 | 1 |
| `package/lib/formatter/stringformatter.js` | 1 | 1 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| bluebird | 2 | 2 | 0 |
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
