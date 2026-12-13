# ARCHITECTURAL_BRIEF: Dancer2
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/PerlDancer/Dancer2.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 381 analyzed artifact(s), 31230 LOC.
- **Load-bearing artifact:** `lib/Dancer2.pm` -- 166 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/Dancer2/Core/App.pm` -- pulls in 26 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/Dancer2/Manual.pod` at magnitude 8220.65 (structural weight, not risk).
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
| Total Artifacts | 438 |
| Analyzed Artifacts (Scanned) | 381 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 57 |
| Total LOC | 31230 |
| Volatility Index | 0.005 |
| % Scanned of codebase = | 87.0% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5796 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4139 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.866 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 23 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 329 | 30600 | 86.4% |
| YAML | 27 | 282 | 7.1% |
| HTML | 7 | 84 | 1.8% |
| PLAINTEXT | 5 | 0 | 1.3% |
| MARKDOWN | 5 | 0 | 1.3% |
| CSS | 4 | 239 | 1.0% |
| SQLITE | 2 | 14 | 0.5% |
| DOCKERFILE | 1 | 6 | 0.3% |
| JSON | 1 | 5 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 381 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 52%, Data / Markup / Trivial 19%, Parameter Forwarders Files 11%, Interface Declarations Files 6%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 371 | 97.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 10 | 2.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 57*

**Composition by Extension & Reason:**
- `.tt`: 25x Excluded (Unsupported Extension: '.tt')
- `no_extension`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Unsupported Format (.undeterminable)
- `.psgi`: 2x Excluded (Unsupported Extension: '.psgi')
- `.fcgi`: 2x Excluded (Unsupported Extension: '.fcgi')
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.jpg`: 2x Excluded (Explicitly Denied Extension: '.jpg')
- `.db`: 2x Excluded (Unsupported Extension: '.db')
- `.rc`: 2x Excluded (Unsupported Extension: '.rc')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.skip`: 1x Excluded (Unsupported Extension: '.SKIP')
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.foo`: 1x Excluded (Unsupported Extension: '.foo')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 48.5 | 4.1 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 16.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 6.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 59.7 | 4.5 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 24.9 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 20.4 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 62.3 | 1.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 98.5 | 4.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 31.3 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 97.9 | 0.3 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 293 | 81 | 2 | `t/types.t` |
| cleanup | 20 | 11 | 0 | `t/classes/Dancer2-Core-Role-HasEnvironment/with.t` |
| guards | 799 | 279 | 3 | `lib/Dancer2/Core/App.pm` |
| danger | 213 | 68 | 1 | `lib/Dancer2/Core/App.pm` |
| concurrency | 5 | 3 | 0 | `lib/Dancer2/Manual/Deployment.pod` |
| connectivity | 2611 | 324 | 14 | `lib/Dancer2/Core/DSL.pm` |
| io | 101 | 28 | 0 | `lib/Dancer2/Core/Request.pm` |
| crypto | 0 | 0 | 0 | - |
| ipc | 12 | 7 | 0 | `lib/Dancer2/Manual.pod` |
| time | 42 | 17 | 0 | `lib/Dancer2/Core/Role/Logger.pm` |
| serialization | 5 | 4 | 0 | `lib/Dancer2/Core/DSL.pm` |
| regex | 538 | 124 | 4 | `lib/Dancer2/Plugin.pm` |
| events | 17 | 14 | 0 | `.github/workflows/ci.yml` |
| tests | 1634 | 201 | 11 | `t/classes/Dancer2-Core-Request/new.t` |
| docs | 99 | 73 | 1 | `.github/workflows/ci.yml` |
| debt | 112 | 40 | 1 | `lib/Dancer2/CLI/Gen.pm` |
| mutation | 3932 | 269 | 23 | `lib/Dancer2/Core/App.pm` |
| dead_code | 102 | 52 | 1 | `lib/Dancer2/Core/Request.pm` |
| credential | 3 | 3 | 0 | `lib/Dancer2/Manual/Tutorial.pod` |
| threat | 2 | 2 | 0 | `t/classes/Dancer2/import.t` |
| ml_ai | 82 | 24 | 0 | `lib/Dancer2/Core/App.pm` |
| ui | 124 | 18 | 0 | `lib/Dancer2/Template/TemplateToolkit.pm` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lib/Dancer2/Core/Request.pm` (Hits: 23)
- `lib/Dancer2/Manual/Config.pod` (Hits: 16)
- `lib/Dancer2/CLI/Gen.pm` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Dancer2.pm** (`lib/Dancer2.pm`) — 166 inbound connections
2. **Types.pm** (`lib/Dancer2/Core/Types.pm`) — 42 inbound connections
3. **Plugin.pm** (`lib/Dancer2/Plugin.pm`) — 29 inbound connections
4. **Core.pm** (`lib/Dancer2/Core.pm`) — 13 inbound connections
5. **Request.pm** (`lib/Dancer2/Core/Request.pm`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **App.pm** (`lib/Dancer2/Core/App.pm`) — 26 outbound dependencies
2. **Request.pm** (`lib/Dancer2/Core/Request.pm`) — 18 outbound dependencies
3. **Test.pm** (`lib/Dancer2/Test.pm`) — 18 outbound dependencies
4. **error.t** (`t/error.t`) — 17 outbound dependencies
5. **Response.pm** (`lib/Dancer2/Core/Response.pm`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `send_file` **(Many-Argument Workhorses)** (@ `lib/Dancer2/Core/App.pm`) -> Impact: **58.5** | LOC: 129
- `dispatch` **(Many-Argument Workhorses)** (@ `lib/Dancer2/Core/App.pm`) -> Impact: **41.7** | LOC: 154
- `_build_request_from_env` **(Many-Argument Workhorses)** (@ `lib/Dancer2/Test.pm`) -> Impact: **40.6** | LOC: 93
- `_copy_templates` **(Many-Argument Workhorses)** (@ `lib/Dancer2/CLI/Gen.pm`) -> Impact: **40.4** | LOC: 48
- `_exporter_app` **(Many-Argument Workhorses)** (@ `lib/Dancer2/Plugin.pm`) -> Impact: **35.9** | LOC: 135
  * *Intent:* # plugin has been called within a D2 app. Modify # the app and export keywords
- `_build_regexp_from_string` **(Many-Argument Workhorses)** (@ `lib/Dancer2/Core/Route.pm`) -> Impact: **33.9** | LOC: 55
- `match` **(Compute Cores)** (@ `lib/Dancer2/Core/Route.pm`) -> Impact: **32.9** | LOC: 70
- `route_pod_coverage` **(Compute Cores)** (@ `lib/Dancer2/Test.pm`) -> Impact: **32.2** | LOC: 79
- `send_as` **(Many-Argument Workhorses)** (@ `lib/Dancer2/Core/App.pm`) -> Impact: **31.7** | LOC: 52
- `format_message` **(Many-Argument Workhorses)** (@ `lib/Dancer2/Core/Role/Logger.pm`) -> Impact: **31.5** | LOC: 48

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/Dancer2` | 10 | 9059.13 | 11.23% | 12.97% |
| `lib/Dancer2/Manual` | 10 | 2802.65 | 7.41% | 0.85% |
| `t` | 84 | 2268.56 | 3.33% | 1.72% |
| `lib/Dancer2/Core` | 16 | 2172.74 | 16.42% | 17.54% |
| `lib/Dancer2/Core/Role` | 13 | 545.4 | 12.77% | 35.58% |
| `t/dsl` | 24 | 469.42 | 2.36% | 3.12% |
| `t/issues` | 19 | 298.64 | 1.54% | 3.24% |
| `t/lib` | 12 | 208.46 | 0.45% | 0.0% |
| `lib/Dancer2/CLI` | 2 | 171.3 | 8.09% | 4.87% |
| `t/plugin2` | 13 | 170.88 | 3.88% | 5.23% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/Dancer2/CLI.pm` -> **99.593%** Exposure
- `lib/Dancer2/Session/Simple.pm` -> **99.593%** Exposure
- `t/lib/Dancer2/Session/SimpleNoChangeId.pm` -> **99.593%** Exposure
- `.github/workflows/ci.yml` -> **95.8936%** Exposure
- `lib/Dancer2/Core/Role/SessionFactory/File.pm` -> **90.242%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/Dancer2/Core/Route.pm` -> **99.9611%** Exposure
- `lib/Dancer2/Core/Role/Template.pm` -> **99.8452%** Exposure
- `t/lib/Dancer2/Plugin/DefineKeywords.pm` -> **99.8341%** Exposure
- `lib/Dancer2/Core/Role/Hookable.pm` -> **99.8309%** Exposure
- `lib/Dancer2/Serializer/JSON.pm` -> **99.7328%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/Dancer2/Core/Request.pm` -> **6** Orphaned Functions | **0** Duplicates
- `lib/Dancer2/Core/Role/SessionFactory/File.pm` -> **6** Orphaned Functions | **0** Duplicates
- `lib/Dancer2/CLI.pm` -> **4** Orphaned Functions | **0** Duplicates
- `lib/Dancer2/Core/DSL.pm` -> **4** Orphaned Functions | **0** Duplicates
- `lib/Dancer2/Session/Simple.pm` -> **4** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `t/error.t` -> **97.8667%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1894` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/Dancer2/Manual.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.874)
- **Top Global Matches:** file_cluster_2: 3.874, file_cluster_13: 5.387, file_cluster_17: 5.86
- **Magnitude:** 8220.65 | **LOC:** 2586 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (16.0%), Complexity Load (formerly Cognitive Load) (6.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Manual/Cookbook.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.853)
- **Top Global Matches:** file_cluster_2: 4.853, file_cluster_13: 4.963, file_cluster_10: 5.495
- **Magnitude:** 1605.62 | **LOC:** 1012 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (62.3%), Guard Balance (formerly Safety Score) (50.3%), Mutation Surface (formerly State Flux) (15.3%), Complexity Load (formerly Cognitive Load) (9.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 16`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Manual/Extending.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.564)
- **Top Global Matches:** file_cluster_2: 3.564, file_cluster_13: 4.854, file_cluster_17: 5.392
- **Magnitude:** 975.87 | **LOC:** 442 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (10.7%), Complexity Load (formerly Cognitive Load) (5.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Core/App.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.936)
- **Top Global Matches:** file_cluster_15: 6.936, file_cluster_4: 7.7, file_cluster_12: 8.666
- **Magnitude:** 712.42 | **LOC:** 2135 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 85.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **26**; blast radius 48.481; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (98.5%), Mutation Surface (formerly State Flux) (87.5%), Connectivity (formerly Api Exposure) (56.9%), Guard Balance (formerly Safety Score) (53.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_file` **(Many-Argument Workhorses)** (Impact: 58.5)
  * `dispatch` **(Many-Argument Workhorses)** (Impact: 41.7)
  * `send_as` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `uri_for_route` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `to_app` **(Many-Argument Workhorses)** (Impact: 20.0)
    * *Intent:* # DISPATCHER
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Manual Memory Allocation (weighted view):* 14
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 580`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 77`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 45`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.481
  * `Betweenness (structural):` 0.015423 | `Closeness (structural):` 0.238832
  * `Imports (Out-Degree: 10):` Carp, Dancer2::ConfigReader, Dancer2::Core, Dancer2::Core::Cookie, Dancer2::Core::Error, Dancer2::Core::Factory, Dancer2::Core::HTTP, Dancer2::Core::Hook...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `t/hooks.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.727)
- **Top Global Matches:** file_cluster_2: 3.727, file_cluster_10: 3.933, file_cluster_17: 5.139
- **Magnitude:** 674.54 | **LOC:** 352 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (81.7%), Guard Balance (formerly Safety Score) (53.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.1%), Complexity Load (formerly Cognitive Load) (12.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Capture::Tiny, Dancer2, HTTP::Request::Common, JSON::MaybeXS, Path::Tiny, Plack::Test, Ref::Util, Sub::Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Core/Request.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.076)
- **Top Global Matches:** file_cluster_15: 6.076, file_cluster_11: 6.84, file_cluster_12: 7.424
- **Magnitude:** 434.24 | **LOC:** 1225 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **18**; blast radius 12.576; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.7%), Debt Markers (formerly Tech Debt) (52.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `params` **(Defensive Guards)** (Impact: 23.6)
  * `_parse_get_params` **(Compute Cores)** (Impact: 21.9)
  * `_decode` **(Compute Cores)** (Impact: 15.1)
  * `deserialize` **(Compute Cores)** (Impact: 14.3)
  * `_shallow_clone` **(Many-Argument Workhorses)** (Impact: 12.1)
    * *Intent:* # poor man's clone
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 51`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 54`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.576
  * `Betweenness (structural):` 0.001482 | `Closeness (structural):` 0.171366
  * `Imports (Out-Degree: 3):` CGI::Deurl::XS, Carp, Dancer2::Core::Cookie, Dancer2::Core::Request::Upload, Dancer2::Core::Types, Encode, HTTP::XSCookies, Hash::MultiValue...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Test.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.234)
- **Top Global Matches:** file_cluster_4: 6.234, file_cluster_15: 9.803, file_cluster_11: 10.554
- **Magnitude:** 367.98 | **LOC:** 956 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **18**; blast radius 1.964; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.8%), Complexity Load (formerly Cognitive Load) (27.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_request_from_env` **(Many-Argument Workhorses)** (Impact: 40.6)
  * `route_pod_coverage` **(Compute Cores)** (Impact: 32.2)
  * `_build_env_from_request` **(Compute Cores)** (Impact: 10.3)
  * `response_headers_include` **(Compute Cores)** (Impact: 8.9)
  * `dancer_response` **(Type Conversions)** (Impact: 8.8)
    * *Intent:* # can be called with the ($method, $path, $option) triplet, # or can be fed a request object directl...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 31`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.964
  * `Betweenness (structural):` 0.000119 | `Closeness (structural):` 0.005263
  * `Imports (Out-Degree: 4):` Carp, Dancer2, Dancer2::Core::Dispatcher, Dancer2::Core::MIME, Dancer2::Core::Request, Data::Dumper, File::Copy, File::Temp...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Core/DSL.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.677)
- **Top Global Matches:** file_cluster_15: 5.677, file_cluster_11: 6.527, file_cluster_16: 8.265
- **Magnitude:** 284.76 | **LOC:** 549 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.638; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.0%), Mutation Surface (formerly State Flux) (46.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `session` **(Many-Argument Workhorses)** (Impact: 13.4)
  * `_normalize_route` **(Compute Cores)** (Impact: 11.8)
  * `_add_postponed_plugin_hooks` **(Defensive Guards)** (Impact: 7.9)
  * `content` **(Defensive Guards)** (Impact: 7.0)
  * `any` **(Compute Cores)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 83`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.638
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.002632
  * `Imports (Out-Degree: 3):` Carp, Dancer2::Core::Hook, Dancer2::Core::Response::Delayed, Module::Runtime, Moo, Path::Tiny, Ref::Util, content...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Plugin.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.995)
- **Top Global Matches:** file_cluster_12: 6.995, file_cluster_15: 8.994, file_cluster_10: 9.56
- **Magnitude:** 253.48 | **LOC:** 1104 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **10**; blast radius 30.034; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (78.8%), Guard Balance (formerly Safety Score) (54.4%), Debt Markers (formerly Tech Debt) (21.4%), Complexity Load (formerly Cognitive Load) (16.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_exporter_app` **(Many-Argument Workhorses)** (Impact: 35.9)
    * *Intent:* # plugin has been called within a D2 app. Modify # the app and export keywords
  * `_p2_has_from_config` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `_exporter_plugin` **(I/O & Config Routines)** (Impact: 15.6)
    * *Intent:* # turns the caller namespace into # a D2P2 class, with exported keywords
  * `PluginKeyword` **(Many-Argument Workhorses)** (Impact: 13.0)
    * *Intent:* ### ATTRIBUTE HANDLER STUFF ########################################
  * `_p2_has_keyword` **(Type Conversions)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 25`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.034
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.080036
  * `Imports (Out-Degree: 0):` Attribute::Handlers, Carp, List::Util, Module::Runtime, Moo, Ref::Util, Scalar::Util, fully...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Core/Route.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.393)
- **Top Global Matches:** file_cluster_8: 6.393, file_cluster_6: 17.192, file_cluster_3: 19.825
- **Magnitude:** 173.46 | **LOC:** 351 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 6.602; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.4%), Complexity Load (formerly Cognitive Load) (48.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_regexp_from_string` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `match` **(Compute Cores)** (Impact: 32.9)
  * `BUILDARGS` **(Defensive Guards)** (Impact: 15.8)
    * *Intent:* # private subs
  * `_check_options` **(Defensive Guards)** (Impact: 7.6)
  * `validate_options` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.602
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.163163
  * `Imports (Out-Degree: 1):` Carp, Dancer2::Core::Types, List::Util, Module::Runtime, Moo, Ref::Util, Scalar::Util, Type::Registry
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Dancer2/CLI/Gen.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.479)
- **Top Global Matches:** file_cluster_4: 6.479, file_cluster_6: 10.863, file_cluster_9: 10.914
- **Magnitude:** 168.52 | **LOC:** 459 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (70.7%), Guard Balance (formerly Safety Score) (53.1%), Complexity Load (formerly Cognitive Load) (16.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_copy_templates` **(Many-Argument Workhorses)** (Impact: 40.4)
  * `_build_file_list` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* # skel creation routines
  * `run` **(Compute Cores)** (Impact: 13.6)
  * `_check_git` **(Compute Cores)** (Impact: 12.5)
  * `BUILD` **(Compute Cores)** (Impact: 11.5)
    * *Intent:* # Last chance to validate args before we attempt to do something with them
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` CLI::Osprey, Dancer2::Template::Tiny, File::Which, HTTP::Tiny, IPC::Open3, JSON::MaybeXS, Module::Runtime, Moo...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Core/Error.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.276)
- **Top Global Matches:** file_cluster_4: 6.276, file_cluster_15: 9.409, file_cluster_12: 10.349
- **Magnitude:** 151.9 | **LOC:** 638 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 6.113; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (54.5%), Guard Balance (formerly Safety Score) (51.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_content` **(I/O & Config Routines)** (Impact: 28.7)
  * `backtrace` **(Compute Cores)** (Impact: 17.8)
  * `environment` **(Compute Cores)** (Impact: 12.2)
  * `default_error_page` **(Compute Cores)** (Impact: 10.3)
  * `_build_static_page` **(Defensive Guards)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.113
  * `Betweenness (structural):` 6.9e-05 | `Closeness (structural):` 0.163756
  * `Imports (Out-Degree: 3):` Carp, Clone, Dancer2::Core::HTTP, Dancer2::Core::MIME, Dancer2::Core::Types, Data::Dumper, Module::Runtime, Moo...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Core/Role/Template.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.468)
- **Top Global Matches:** file_cluster_15: 5.468, file_cluster_11: 6.642, file_cluster_10: 7.466
- **Magnitude:** 123.2 | **LOC:** 360 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.7%), Guard Balance (formerly Safety Score) (56.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `apply_layout` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `process` **(Many-Argument Workhorses)** (Impact: 10.1)
  * `_prepare_tokens_options` **(Compute Cores)** (Impact: 8.0)
  * `apply_renderer` **(Parameter Forwarders)** (Impact: 4.7)
  * `layout_pathname` **(Parameter Forwarders)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Carp, Dancer2::Core::Types, Moo::Role, Path::Tiny, Ref::Util, Scalar::Util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/ConfigReader.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.035)
- **Top Global Matches:** file_cluster_4: 8.035, file_cluster_6: 8.322, file_cluster_15: 14.049
- **Magnitude:** 120.2 | **LOC:** 518 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 7.058; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (66.0%), Guard Balance (formerly Safety Score) (51.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_warn_unknown_engine_config_keys` **(Compute Cores)** (Impact: 29.8)
  * `_strict_config_keys` **(Compute Cores)** (Impact: 17.3)
  * `_build_config` **(Compute Cores)** (Impact: 17.0)
    * *Intent:* # The config builder
  * `_build_config_readers` **(Compute Cores)** (Impact: 5.0)
  * `_normalize_engine_name` **(Compute Cores)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.058
  * `Betweenness (structural):` 0.002627 | `Closeness (structural):` 0.164931
  * `Imports (Out-Degree: 5):` Carp, Config::Any, Dancer2::ConfigUtils, Dancer2::Core, Dancer2::Core::Factory, Dancer2::Core::Types, Hash::Merge::Simple, Module::Runtime...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Core/Role/SessionFactory.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.884)
- **Top Global Matches:** file_cluster_15: 5.884, file_cluster_11: 6.684, file_cluster_10: 7.681
- **Magnitude:** 103.84 | **LOC:** 497 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (73.3%), Mutation Surface (formerly State Flux) (68.1%), Guard Balance (formerly Safety Score) (47.0%), Complexity Load (formerly Cognitive Load) (13.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cookie` **(Defensive Guards)** (Impact: 11.7)
  * `retrieve` **(Defensive Guards)** (Impact: 10.0)
  * `generate_id` **(Compute Cores)** (Impact: 7.2)
    * *Intent:* # prepend epoch seconds so session ID is roughly monotonic
  * `create` **(Defensive Guards)** (Impact: 5.2)
  * `change_id` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* # XXX eventually we could perhaps require '_change_id'?
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Carp, Dancer2::Core::Session, Dancer2::Core::Types, Digest::SHA, List::Util, MIME::Base64, Module::Runtime, Moo::Role...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Serializer/JSON.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.906)
- **Top Global Matches:** file_cluster_15: 4.906, file_cluster_11: 6.477, file_cluster_16: 7.703
- **Magnitude:** 101.88 | **LOC:** 217 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 2.452; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_ensure_characters` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `serialize` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* # class definition
  * `_ensure_scalar` **(Compute Cores)** (Impact: 8.5)
  * `_invalid_utf8` **(Compute Cores)** (Impact: 5.8)
  * `deserialize` **(Parameter Forwarders)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.452
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007895
  * `Imports (Out-Degree: 0):` Encode, JSON::MaybeXS, Moo, Ref::Util, Scalar::Util, Unicode::UTF8
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Core/Response.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.269)
- **Top Global Matches:** file_cluster_15: 5.269, file_cluster_10: 6.867, file_cluster_16: 7.791
- **Magnitude:** 99.02 | **LOC:** 426 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **14**; blast radius 7.716; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (47.5%), Mutation Surface (formerly State Flux) (37.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode_content` **(Compute Cores)** (Impact: 24.5)
  * `to_psgi` **(Compute Cores)** (Impact: 8.4)
  * `content_type` **(Parameter Forwarders)** (Impact: 5.8)
    * *Intent:* # sugar for accessing the content_type header, with mimetype care
  * `headers_to_array` **(Parameter Forwarders)** (Impact: 5.2)
  * `redirect` **(Parameter Forwarders)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.716
  * `Betweenness (structural):` 0.000479 | `Closeness (structural):` 0.123159
  * `Imports (Out-Degree: 4):` Carp, Dancer2, Dancer2::Core::HTTP, Dancer2::Core::MIME, Dancer2::Core::Types, Encode, HTTP::Headers::Fast, Moo...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Core/Role/Logger.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.271)
- **Top Global Matches:** file_cluster_10: 7.271, file_cluster_15: 7.297, file_cluster_11: 7.838
- **Magnitude:** 91.08 | **LOC:** 331 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (71.6%), Guard Balance (formerly Safety Score) (48.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format_message` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `map_chars_to_subs` **(Callbacks & Closures)** (Impact: 23.5)
  * `_serialize` **(Type Conversions)** (Impact: 4.7)
  * `_should` **(Parameter Forwarders)** (Impact: 2.0)
  * `core` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Dancer2::Core::Types, Data::Dumper, Encode, Moo::Role, POSIX
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Core/Runner.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.185)
- **Top Global Matches:** file_cluster_15: 6.185, file_cluster_10: 8.027, file_cluster_16: 8.276
- **Magnitude:** 82.1 | **LOC:** 249 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 47.358; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.8%), Debt Markers (formerly Tech Debt) (32.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psgi_app` **(Many-Argument Workhorses)** (Impact: 18.5)
  * `_build_config` **(Compute Cores)** (Impact: 10.9)
  * `BUILD` **(Compute Cores)** (Impact: 5.0)
  * `print_banner` **(Compute Cores)** (Impact: 4.0)
  * `_build_server` **(Compute Cores)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.358
  * `Betweenness (structural):` 0.004353 | `Closeness (structural):` 0.232253
  * `Imports (Out-Degree: 4):` Carp, Dancer2::Core::Dispatcher, Dancer2::Core::MIME, Dancer2::Core::Types, Module::Runtime, Moo, Plack::Builder, Ref::Util...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/Dancer2.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.139)
- **Top Global Matches:** file_cluster_15: 6.139, file_cluster_12: 7.302, file_cluster_11: 7.343
- **Magnitude:** 71.98 | **LOC:** 434 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **166** in-repo importer(s); it depends on **8**; blast radius 153.841; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (59.0%), Mutation Surface (formerly State Flux) (55.8%), Guard Balance (formerly Safety Score) (53.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `import` **(Compute Cores)** (Impact: 27.8)
  * `_set_import_method_to_caller` **(Parameter Forwarders)** (Impact: 5.0)
  * `VERSION` **(Compute Cores)** (Impact: 2.9)
  * `psgi_app` **(Parameter Forwarders)** (Impact: 1.5)
  * `runner` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 153.841
  * `Betweenness (structural):` 0.022242 | `Closeness (structural):` 0.438837
  * `Imports (Out-Degree: 3):` Dancer2::Core, Dancer2::Core::App, Dancer2::Core::Runner, Import::Into, List::Util, Module::Runtime, strict, warnings
  * `Imported By (In-Degree: 166):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Core/Role/Hookable.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.032)
- **Top Global Matches:** file_cluster_15: 6.032, file_cluster_11: 6.637, file_cluster_10: 8.014
- **Magnitude:** 59.44 | **LOC:** 125 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (52.9%), Debt Markers (formerly Tech Debt) (48.5%), Complexity Load (formerly Cognitive Load) (34.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute_hook` **(Defensive Guards)** (Impact: 11.6)
    * *Intent:* # Execute the hook at the given position
  * `_add_postponed_hooks` **(Defensive Guards)** (Impact: 10.1)
  * `replace_hook` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* # allows the caller to replace the current list of hooks at the given position # this is useful if t...
  * `add_hook` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* # This binds a coderef to an installed hook if not already # existing
  * `has_hook` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* # Boolean flag to tells if the hook is registered or not
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Carp, Dancer2::Core, Dancer2::Core::Types, Moo::Role, Safe::Isa, Sub::Util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Handler/File.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.658)
- **Top Global Matches:** file_cluster_15: 5.658, file_cluster_11: 6.755, file_cluster_10: 7.706
- **Magnitude:** 53.56 | **LOC:** 145 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.149; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.4%), Debt Markers (formerly Tech Debt) (34.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.7%), Mutation Surface (formerly State Flux) (21.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `code` **(Many-Argument Workhorses)** (Impact: 27.6)
  * `register` **(Compute Cores)** (Impact: 5.8)
  * `_build_public_dir` **(Parameter Forwarders)** (Impact: 4.5)
  * `_build_public_dir_path` **(Parameter Forwarders)** (Impact: 1.6)
  * `supported_hooks` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Carp, Dancer2::Core::MIME, Dancer2::Core::Types, HTTP::Date, Moo, Path::Tiny
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/Manual/Tutorial.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.884)
- **Top Global Matches:** file_cluster_2: 3.884, file_cluster_13: 5.55, file_cluster_17: 5.974
- **Magnitude:** 52.2 | **LOC:** 2548 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (16.8%), Complexity Load (formerly Cognitive Load) (6.8%), Test Surface (formerly Verification) (2.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 183`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Dancer2/ConfigReader/Config/Any.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.531)
- **Top Global Matches:** file_cluster_15: 6.531, file_cluster_16: 8.66, file_cluster_10: 8.819
- **Magnitude:** 49.88 | **LOC:** 236 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 3.115; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (73.6%), Guard Balance (formerly Safety Score) (48.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.7%), Complexity Load (formerly Cognitive Load) (10.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_config_files_path` **(Compute Cores)** (Impact: 20.6)
  * `_load_config_file` **(Defensive Guards)** (Impact: 7.8)
  * `read_config` **(Parameter Forwarders)** (Impact: 3.4)
  * `_build_config_files` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.115
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.127031
  * `Imports (Out-Degree: 3):` Carp, Config::Any, Dancer2::Core, Dancer2::Core::Factory, Dancer2::Core::Types, Hash::Merge::Simple, Module::Runtime, Moo...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Dancer2/Core/Cookie.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.197)
- **Top Global Matches:** file_cluster_15: 6.197, file_cluster_10: 7.691, file_cluster_16: 8.216
- **Magnitude:** 47.76 | **LOC:** 237 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 9.32; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.1%), Guard Balance (formerly Safety Score) (50.7%), Complexity Load (formerly Cognitive Load) (25.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pp_to_header` **(Compute Cores)** (Impact: 12.1)
  * `xs_to_header` **(Compute Cores)** (Impact: 3.7)
  * `values` **(Parameter Forwarders)** (Impact: 3.0)
  * `_get_value` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* # this is only for overloading; need a real sub to refer to, as the Moose # attribute accessor won't...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.32
  * `Betweenness (structural):` 0.001309 | `Closeness (structural):` 0.168497
  * `Imports (Out-Degree: 2):` Carp, Dancer2::Core::Time, Dancer2::Core::Types, HTTP::XSCookies, Moo, Ref::Util, URI::Escape, overload
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `t/issues/gh-634.t` (PERL) | Magnitude: 4.74 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 15)
- `lib/Dancer2/Core/Role/Logger.pm` (PERL) | Magnitude: 91.08 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 34)
- `t/cookie.t` (PERL) | Magnitude: 17.56 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib/Dancer2/Serializer/YAML.pm` (PERL) | Magnitude: 8.74 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Space Indentation (indent_spaces: 8), Closures & Lambdas (closures: 5), Imports & Includes (import: 5)
- `t/roles/hook.t` (PERL) | Magnitude: 10.3 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Closures & Lambdas (closures: 6), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `lib/Dancer2/Manual/Keywords.pod` (PERL) | Magnitude: 23.2 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 173), Branches & Conditionals (branch: 26), Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/Dancer2/FileUtils.pm` (PERL) | Magnitude: 31.5 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 77), Space Indentation (indent_spaces: 64), Imports & Includes (import: 20), Server Response Boundaries (ssr_boundaries: 14)
- `tools/perf.pl` (PERL) | Magnitude: 0.02 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 16), Branches & Conditionals (branch: 11)
- `t/classes/Dancer2-Core-Response/new_from.t` (PERL) | Magnitude: 11.34 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Test Assertions (test: 9), Imports & Includes (import: 5)
- `lib/Dancer2/Core/Role/HasLocation.pm` (PERL) | Magnitude: 26.54 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `t/plugin2/no-config.t` (PERL) | Magnitude: 15.48 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `t/shared_engines.t` (PERL) | Magnitude: 16.78 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 9), Test Assertions (test: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/Dancer2/Manual.pod` -> **Sawyer X** (100.0% isolated ownership) | Magnitude: 8220.65
- `lib/Dancer2/Manual/Cookbook.pod` -> **Sawyer X** (100.0% isolated ownership) | Magnitude: 1605.62
- `lib/Dancer2/Manual/Extending.pod` -> **Jason A. Crome** (100.0% isolated ownership) | Magnitude: 975.87
- `lib/Dancer2/Core/App.pm` -> **Sawyer X** (85.0% isolated ownership) | Magnitude: 712.42
- `lib/Dancer2/Core/Request.pm` -> **Sawyer X** (100.0% isolated ownership) | Magnitude: 434.24

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/Dancer2/Core/App.pm` -> **Severity: 1.35** (Bridge: 0.0154 * Flux: 87.5274%)
- `lib/Dancer2.pm` -> **Severity: 1.242** (Bridge: 0.0222 * Flux: 55.8415%)
- `lib/Dancer2/Core/Runner.pm` -> **Severity: 0.404** (Bridge: 0.0044 * Flux: 92.6979%)
- `lib/Dancer2/ConfigReader.pm` -> **Severity: 0.173** (Bridge: 0.0026 * Flux: 65.9649%)
- `lib/Dancer2/Core/Request.pm` -> **Severity: 0.136** (Bridge: 0.0015 * Flux: 91.588%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/Dancer2.pm` -> **Severity: 23.291** (Embedded: 0.4388 * Error Risk: 53.0752%)
- `lib/Dancer2/Core.pm` -> **Severity: 12.841** (Embedded: 0.2605 * Error Risk: 49.2858%)
- `lib/Dancer2/Core/App.pm` -> **Severity: 12.655** (Embedded: 0.2388 * Error Risk: 52.9878%)
- `lib/Dancer2/Core/Runner.pm` -> **Severity: 12.04** (Embedded: 0.2323 * Error Risk: 51.8413%)
- `lib/Dancer2/Core/Request.pm` -> **Severity: 9.381** (Embedded: 0.1714 * Error Risk: 54.741%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/Dancer2.pm` -> **Severity: 15384.1** (Blast Radius: 153.841 * Doc Risk: 100.0%)
- `lib/Dancer2/Core.pm` -> **Severity: 6173.8** (Blast Radius: 61.738 * Doc Risk: 100.0%)
- `lib/Dancer2/Core/App.pm` -> **Severity: 4848.1** (Blast Radius: 48.481 * Doc Risk: 100.0%)
- `lib/Dancer2/Core/Runner.pm` -> **Severity: 4735.8** (Blast Radius: 47.358 * Doc Risk: 100.0%)
- `lib/Dancer2/Plugin.pm` -> **Severity: 3003.4** (Blast Radius: 30.034 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2561 call pairs -- scoped 3.6%, unique 0.0%, ambiguous 11.5%, external 84.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 2561 | 3.6% | 0.0% | 11.5% | 84.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 117 source files by call graph, 0 headers by include count, 264 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `t/classes/Dancer2-Core-Role-HasConfig/with.t` | 14 | 18 | 1 |
| `t/plugin_syntax.t` | 6 | 9 | 0 |
| `lib/Dancer2.pm` | 4 | 6 | 2 |
| `lib/Dancer2/Core/HTTP.pm` | 3 | 3 | 0 |
| `lib/Dancer2/Core/Response/Delayed.pm` | 3 | 5 | 0 |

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
