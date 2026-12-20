# ARCHITECTURAL_BRIEF: phoenix
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/phoenixframework/phoenix.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 324 analyzed artifact(s), 55326 LOC.
- **Load-bearing artifact:** `lib/phoenix/config.ex` -- 44 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `guides/routing.md` -- pulls in 11 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `integration_test/.env` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 513 |
| Analyzed Artifacts (Scanned) | 324 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 189 |
| Total LOC | 55326 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 63.2% |
| Dominant Lang | ELIXIR |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6158 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0352 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1612 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 32 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ELIXIR | 205 | 41850 | 63.3% |
| MARKDOWN | 60 | 0 | 18.5% |
| JAVASCRIPT | 26 | 10018 | 8.0% |
| YAML | 11 | 616 | 3.4% |
| PLAINTEXT | 6 | 2 | 1.9% |
| CSS | 6 | 2599 | 1.9% |
| JSON | 5 | 119 | 1.5% |
| SHELL | 4 | 103 | 1.2% |
| DOCKERFILE | 1 | 19 | 0.3% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 322 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 28%, Declarative / Non-Code 20%, Encapsulated Accessors Files 17%, Parameter Forwarders Files 14%, Large Core Modules (3) 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 258 | 79.6% |
| Unknown | 2 | 0.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 64 | 19.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 189*

**Composition by Extension & Reason:**
- `.eex`: 157x Excluded (Unsupported Extension: '.eex')
- `.png`: 12x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.lock`: 3x Excluded (Unsupported Extension: '.lock')
- `.map`: 2x Excluded (Saturation: Line 4 exceeds 500 chars), 1x Unresolved Ambiguity (No Retainable Structure)
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.exs`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cheatmd`: 1x Excluded (Unsupported Extension: '.cheatmd')
- `.ex`: 1x Excluded (Saturation: Line 98 exceeds 500 chars)
- `.json`: 1x Excluded (Massive Static Asset Blob: 10448 LOC)
- `.js`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.br`: 1x Excluded (Unsupported Extension: '.br')
- `.gz`: 1x Excluded (Explicitly Denied Extension: '.gz')
- `.pem`: 1x Excluded (Unsupported Extension: '.pem')
- `.foo`: 1x Excluded (Unsupported Extension: '.foo')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.5 | 7.8 | 3.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 13.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 96.6 | 2.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 6.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 10.5 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.9 | 75.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 192 | 63 | 2 | `lib/phoenix/controller.ex` |
| cleanup | 215 | 45 | 1 | `priv/static/phoenix.cjs.js` |
| guards | 2566 | 152 | 22 | `installer/templates/phx_static/default.css` |
| danger | 409 | 91 | 4 | `lib/phoenix/controller.ex` |
| concurrency | 432 | 65 | 4 | `priv/static/phoenix.cjs.js` |
| connectivity | 1017 | 83 | 7 | `installer/templates/phx_static/default.css` |
| io | 911 | 113 | 6 | `test/phoenix/digester_test.exs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 17 | 10 | 0 | `integration_test/entrypoint.sh` |
| time | 87 | 14 | 0 | `test/phoenix/presence_test.exs` |
| serialization | 38 | 14 | 0 | `assets/test/presence_test.js` |
| regex | 1751 | 83 | 5 | `test/mix/tasks/phx.gen.auth_test.exs` |
| events | 338 | 53 | 2 | `lib/phoenix/channel/server.ex` |
| tests | 6615 | 114 | 49 | `assets/test/socket_test.js` |
| docs | 912 | 117 | 7 | `priv/static/phoenix.cjs.js` |
| debt | 173 | 43 | 1 | `test/phoenix/endpoint/supervisor_test.exs` |
| mutation | 7128 | 191 | 53 | `priv/static/phoenix.cjs.js` |
| dead_code | 291 | 106 | 3 | `lib/mix/phoenix.ex` |
| credential | 8 | 5 | 0 | `test/mix/tasks/phx.gen.cert_test.exs` |
| threat | 25 | 8 | 0 | `assets/test/longpoll_test.js` |
| ml_ai | 3 | 3 | 0 | `.github/extract-changelog.sh` |
| ui | 255 | 11 | 0 | `installer/templates/phx_static/default.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/phoenix/digester_test.exs` (Hits: 151)
- `installer/lib/phx_new/generator.ex` (Hits: 51)
- `lib/phoenix/digester.ex` (Hits: 50)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **config.ex** (`lib/phoenix/config.ex`) — 44 inbound connections
2. **flash.ex** (`lib/phoenix/flash.ex`) — 40 inbound connections
3. **html.md** (`usage-rules/html.md`) — 26 inbound connections
4. **message.ex** (`lib/phoenix/socket/message.ex`) — 23 inbound connections
5. **controller.ex** (`lib/phoenix/controller.ex`) — 22 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **routing.md** (`guides/routing.md`) — 11 outbound dependencies
2. **controllers.md** (`guides/controllers.md`) — 9 outbound dependencies
3. **endpoint_test.exs** (`test/phoenix/integration/endpoint_test.exs`) — 9 outbound dependencies
4. **json_and_apis.md** (`guides/json_and_apis.md`) — 8 outbound dependencies
5. **socket.js** (`assets/js/phoenix/socket.js`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `layer` **(I/O & Config Routines)** (@ `installer/templates/phx_static/default.css`) -> Impact: **222.5** | LOC: 2111
- `constructor` **(Compute Cores)** (@ `assets/js/phoenix/socket.js`) -> Impact: **63.8** | LOC: 99
- `constructor` **(Compute Cores)** (@ `priv/static/phoenix.cjs.js`) -> Impact: **63.3** | LOC: 89
- `constructor` **(Compute Cores)** (@ `priv/static/phoenix.js`) -> Impact: **63.3** | LOC: 89
- `constructor` **(Compute Cores)** (@ `priv/static/phoenix.mjs`) -> Impact: **63.3** | LOC: 89
- `user_connect` **(Many-Argument Workhorses)** (@ `lib/phoenix/socket.ex`) -> Impact: **42.7** | LOC: 62
  * *Intent:* # The information in the Phoenix.Socket goes to userland and channels. socket = %Socket{ handler: handler, endpoint: endpoint, pubsub_server: endpoint...
- `new` **(Many-Argument Workhorses)** (@ `lib/mix/phoenix/schema.ex`) -> Impact: **42.4** | LOC: 88
- `type_to_default` **(Many-Argument Workhorses)** (@ `lib/mix/phoenix/schema.ex`) -> Impact: **41.2** | LOC: 64
- `type_to_default` **(Stateful Encapsulated Methods)** (@ `lib/mix/phoenix/schema.ex`) -> Impact: **39.0** | LOC: 21
- `generate_agents_md` **(Many-Argument Workhorses)** (@ `installer/lib/phx_new/generator.ex`) -> Impact: **38.1** | LOC: 43

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `integration_test` | 9 | 5273.84 | 12.6% | 6.88% |
| `test/fixtures/ssl` | 1 | 5000.0 | 0.0% | 0.0% |
| `priv/static` | 3 | 4686.36 | 44.4% | 18.01% |
| `lib/phoenix` | 17 | 2647.38 | 14.13% | 17.98% |
| `lib/mix/tasks` | 21 | 1292.24 | 5.84% | 11.2% |
| `integration_test/test/code_generation` | 33 | 897.99 | 0.22% | 0.0% |
| `installer/lib/phx_new` | 8 | 461.42 | 10.31% | 50.95% |
| `lib/phoenix/endpoint` | 5 | 432.98 | 11.53% | 36.39% |
| `lib/phoenix/router` | 5 | 421.08 | 21.07% | 25.23% |
| `lib/mix/phoenix` | 3 | 394.84 | 7.7% | 38.47% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `installer/lib/phx_new/project.ex` -> **99.9999%** Exposure
- `lib/phoenix/code_reloader/proxy.ex` -> **99.8629%** Exposure
- `lib/mix/phoenix/context.ex` -> **98.5819%** Exposure
- `lib/phoenix/exceptions.ex` -> **94.5687%** Exposure
- `lib/mix/phoenix.ex` -> **83.6141%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `assets/js/phoenix/channel.js` -> **100.0%** Exposure
- `assets/js/phoenix/connection.js` -> **100.0%** Exposure
- `assets/js/phoenix/longpoll.js` -> **100.0%** Exposure
- `assets/js/phoenix/presence.js` -> **100.0%** Exposure
- `assets/js/phoenix/socket.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/phoenix/endpoint/supervisor_test.exs` -> **5** Orphaned Functions | **27** Duplicates
- `assets/test/socket_test.js` -> **1** Orphaned Functions | **25** Duplicates
- `test/phoenix/verified_routes_test.exs` -> **5** Orphaned Functions | **11** Duplicates
- `lib/mix/phoenix.ex` -> **14** Orphaned Functions | **0** Duplicates
- `integration_test/test/support/code_generator_case.ex` -> **12** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `test/mix/tasks/phx.gen.cert_test.exs` -> **100.0%** Exposure
- `test/mix/phoenix_test.exs` -> **99.9089%** Exposure
- `lib/phoenix/token.ex` -> **98.5517%** Exposure
- `test/mix/tasks/phx.gen.json_test.exs` -> **36.3322%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `7` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `557` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `integration_test/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/ssl/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `priv/static/phoenix.cjs.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.333)
- **Top Global Matches:** file_cluster_10: 8.333, file_cluster_15: 8.34, file_cluster_11: 9.425
- **Magnitude:** 1574.9 | **LOC:** 1957 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (89.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.2%)
- **Documentation Coverage:** 56.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 63.3)
  * `fetchRequest` **(Many-Argument Workhorses)** (Impact: 27.0)
  * `connectWithFallback` **(Compute Cores)** (Impact: 25.7)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `onConnMessage` **(Compute Cores)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 148 instances
* *Async & Concurrency (weighted view):* 82
* *State Mutation (weighted view):* 582
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 425`, Calls & Signatures With Arguments `args: 254`, Function Declarations `func_start: 167`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 286`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 72`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `priv/static/phoenix.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.333)
- **Top Global Matches:** file_cluster_10: 8.333, file_cluster_15: 8.346, file_cluster_11: 9.43
- **Magnitude:** 1568.94 | **LOC:** 1958 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (89.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.0%)
- **Documentation Coverage:** 56.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 63.3)
  * `fetchRequest` **(Many-Argument Workhorses)** (Impact: 27.0)
  * `connectWithFallback` **(Compute Cores)** (Impact: 25.7)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `onConnMessage` **(Compute Cores)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 146 instances
* *Async & Concurrency (weighted view):* 82
* *State Mutation (weighted view):* 577
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 428`, Calls & Signatures With Arguments `args: 255`, Function Declarations `func_start: 168`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 285`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 72`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `priv/static/phoenix.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.264)
- **Top Global Matches:** file_cluster_15: 8.264, file_cluster_10: 8.338, file_cluster_11: 9.361
- **Magnitude:** 1542.52 | **LOC:** 1935 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (90.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%)
- **Documentation Coverage:** 53.6145% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 63.3)
  * `fetchRequest` **(Many-Argument Workhorses)** (Impact: 27.0)
  * `connectWithFallback` **(Compute Cores)** (Impact: 25.7)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `onConnMessage` **(Compute Cores)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 147 instances
* *Async & Concurrency (weighted view):* 82
* *State Mutation (weighted view):* 579
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 406`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 159`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 285`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 72`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/phoenix/controller.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.618)
- **Top Global Matches:** file_cluster_16: 6.618, file_cluster_15: 7.264, file_cluster_13: 9.097
- **Magnitude:** 634.7 | **LOC:** 2011 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **5**; blast radius 14.342; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (14.1%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 91.9118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__plugs__` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `put_private_layout` **(Stateful Encapsulated Methods)** (Impact: 23.8)
  * `put_private_layout` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `assigns_layout` **(Stateful Encapsulated Methods)** (Impact: 21.7)
    * *Intent:* # TODO: Remove _ handling once layouts(false) is set to remove all formats case conn.private[:phoeni...
  * `fetch_flash` **(Defensive Guards)** (Impact: 18.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 289`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* TODO / Stub Markers `planned_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 49`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.342
  * `Betweenness (structural):` 0.003607 | `Closeness (structural):` 0.076682
  * `Imports (Out-Degree: 9):` Logger, Phoenix.Controller, Phoenix.Controller.Pipeline, Plug.Conn, Plug.Conn.AlreadySentError
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `lib/phoenix/router.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.686)
- **Top Global Matches:** file_cluster_16: 6.686, file_cluster_15: 7.332, file_cluster_10: 8.451
- **Magnitude:** 369.56 | **LOC:** 1519 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **3**; blast radius 8.797; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (15.0%)
- **Documentation Coverage:** 75.4864% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `defs` **(I/O & Config Routines)** (Impact: 18.9)
    * *Intent:* # Because those macros are executed multiple times, # we end-up generating a huge scope that drastic...
  * `pipeline` **(Defensive Guards)** (Impact: 16.2)
  * `__verified_route__?` **(Compute Cores)** (Impact: 14.9)
  * `routes_after_catch_all` **(Stateful Encapsulated Methods)** (Impact: 14.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 33`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.797
  * `Betweenness (structural):` 0.00133 | `Closeness (structural):` 0.044599
  * `Imports (Out-Degree: 8):` Phoenix.Controller, Phoenix.Router, Plug.Conn
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `lib/phoenix/verified_routes.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.806)
- **Top Global Matches:** file_cluster_16: 5.806, file_cluster_15: 6.819, file_cluster_11: 8.161
- **Magnitude:** 361.58 | **LOC:** 1111 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 4.432; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.1%), Debt Markers (formerly Tech Debt) (8.5%)
- **Documentation Coverage:** 86.7403% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rewrite_path` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `__using__` **(Defensive Guards)** (Impact: 15.4)
  * `build_route` **(Stateful Encapsulated Methods)** (Impact: 13.7)
  * `__encode_query__` **(Defensive Guards)** (Impact: 12.7)
  * `__using__` **(Compute Cores)** (Impact: 12.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.432
  * `Betweenness (structural):` 0.000102 | `Closeness (structural):` 0.053351
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/mix/tasks/phx.gen.auth.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 4.982)
- **Top Global Matches:** file_cluster_16: 4.982, file_cluster_12: 7.281, file_cluster_15: 7.574
- **Magnitude:** 354.7 | **LOC:** 1153 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.573; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.7%), Complexity Load (formerly Cognitive Load) (8.0%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe_inject_agents_md` **(Stateful Encapsulated Methods)** (Impact: 28.2)
  * `inject_scope_config` **(Stateful Encapsulated Methods)** (Impact: 19.1)
  * `inject_hashing_config` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `scope_config_string` **(Stateful Encapsulated Methods)** (Impact: 16.5)
    * *Intent:* """ config :#{context.context_app}, :scopes, #{key}: [ default: #{if default_scope, do: false, else:...
  * `maybe_inject_app_layout_menu` **(Stateful Encapsulated Methods)** (Impact: 14.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`
* *Architecture:* File & Network I/O `io: 39`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` Mix.Phoenix, Mix.Task, Mix.Tasks.Phx.Gen, Mix.Tasks.Phx.Gen.Auth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration_test/test/code_generation/app_with_scopes_custom_routes_test.exs` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.213)
- **Top Global Matches:** file_cluster_10: 4.213, file_cluster_2: 4.469, file_cluster_17: 5.978
- **Magnitude:** 330.03 | **LOC:** 487 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.573; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (2.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 26`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 5`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Phoenix.Integration.CodeGeneratorCase
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/mix/phoenix/schema.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.656)
- **Top Global Matches:** file_cluster_12: 7.656, file_cluster_4: 8.299, file_cluster_16: 8.476
- **Magnitude:** 324.08 | **LOC:** 672 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 5.141; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (16.8%)
- **Documentation Coverage:** 91.8919% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 42.4)
  * `type_to_default` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `type_to_default` **(Stateful Encapsulated Methods)** (Impact: 39.0)
  * `format_schema_body` **(Compute Cores)** (Impact: 13.7)
  * `fixture_unique_functions` **(Stateful Encapsulated Methods)** (Impact: 11.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.141
  * `Betweenness (structural):` 0.000244 | `Closeness (structural):` 0.015873
  * `Imports (Out-Degree: 6):` Mix.Phoenix.Schema
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/phoenix/socket.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.766)
- **Top Global Matches:** file_cluster_16: 5.766, file_cluster_15: 6.36, file_cluster_11: 8.463
- **Magnitude:** 281.36 | **LOC:** 930 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **2**; blast radius 8.685; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.3%), Concurrency Surface (formerly Concurrency) (18.8%)
- **Documentation Coverage:** 89.6552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `user_connect` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* # The information in the Phoenix.Socket goes to userland and channels. socket = %Socket{ handler: ha...
  * `negotiate_serializer` **(Stateful Encapsulated Methods)** (Impact: 15.0)
  * `__drainer_spec__` **(Compute Cores)** (Impact: 13.1)
  * `__connect__` **(Many-Argument Workhorses)** (Impact: 12.3)
    * *Intent:* %{ endpoint: endpoint, options: options, transport: transport, params: params, connect_info: connect...
  * `handle_in` **(Stateful Encapsulated Methods)** (Impact: 12.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Async & Concurrency `concurrency: 5`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.685
  * `Betweenness (structural):` 0.000383 | `Closeness (structural):` 0.042475
  * `Imports (Out-Degree: 4):` Logger, Phoenix.Socket
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `lib/phoenix/channel/server.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.593)
- **Top Global Matches:** file_cluster_16: 6.593, file_cluster_15: 6.868, file_cluster_11: 8.117
- **Magnitude:** 263.9 | **LOC:** 609 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 2.5; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (67.3%), Debt Markers (formerly Tech Debt) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 77.551% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `join` **(Defensive Guards)** (Impact: 24.5)
    * *Intent:* %{topic: topic, payload: payload, ref: ref, join_ref: join_ref} = message starter = opts[:starter] |...
  * `channel_join` **(Stateful Encapsulated Methods)** (Impact: 14.6)
    * *Intent:* ## Joins
  * `fastlane` **(Stateful Encapsulated Methods)** (Impact: 11.4)
  * `close` **(Defensive Guards)** (Impact: 11.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.5
  * `Betweenness (structural):` 0.000139 | `Closeness (structural):` 0.013169
  * `Imports (Out-Degree: 5):` GenServer, Logger, Phoenix.PubSub, Phoenix.Socket
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/phoenix/code_reloader/server.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.615)
- **Top Global Matches:** file_cluster_16: 5.615, file_cluster_15: 7.219, file_cluster_12: 7.994
- **Magnitude:** 229.84 | **LOC:** 537 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 3.551; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (48.9%), Guard Balance (formerly Safety Score) (44.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_call` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `mix_compile` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `handle_call` **(Defensive Guards)** (Impact: 19.1)
  * `run_compilers` **(Stateful Encapsulated Methods)** (Impact: 11.7)
  * `normalize` **(Stateful Encapsulated Methods)** (Impact: 11.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 17`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.551
  * `Betweenness (structural):` 0.000315 | `Closeness (structural):` 0.013419
  * `Imports (Out-Degree: 5):` GenServer, Logger, Phoenix.CodeReloader.Proxy
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `installer/lib/phx_new/generator.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.433)
- **Top Global Matches:** file_cluster_16: 6.433, file_cluster_15: 7.224, file_cluster_11: 8.386
- **Magnitude:** 225.18 | **LOC:** 596 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 6.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.4%), Debt Markers (formerly Tech Debt) (30.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_agents_md` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `put_binding` **(Compute Cores)** (Impact: 25.9)
  * `copy_from` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `prod_only_config_inject` **(Defensive Guards)** (Impact: 15.2)
  * `config_inject` **(Defensive Guards)** (Impact: 14.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 51`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.038
  * `Betweenness (structural):` 0.000271 | `Closeness (structural):` 0.021755
  * `Imports (Out-Degree: 4):` Mix.Generator, Phx.New
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `lib/phoenix/endpoint/supervisor.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.487)
- **Top Global Matches:** file_cluster_16: 5.487, file_cluster_15: 7.164, file_cluster_10: 8.35
- **Magnitude:** 212.18 | **LOC:** 477 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 2.61; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Concurrency Surface (formerly Concurrency) (23.6%)
- **Documentation Coverage:** 81.3953% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_url` **(Stateful Encapsulated Methods)** (Impact: 18.5)
  * `init` **(I/O & Config Routines)** (Impact: 18.3)
  * `server_children` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `cache_static_manifest` **(Stateful Encapsulated Methods)** (Impact: 13.9)
  * `browser_open` **(Stateful Encapsulated Methods)** (Impact: 12.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.61
  * `Betweenness (structural):` 0.000592 | `Closeness (structural):` 0.009259
  * `Imports (Out-Degree: 7):` Logger, Supervisor
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `installer/lib/mix/tasks/phx.new.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.99)
- **Top Global Matches:** file_cluster_16: 5.99, file_cluster_4: 7.628, file_cluster_15: 7.793
- **Magnitude:** 209.08 | **LOC:** 625 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 4.291; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.0%), Concurrency Surface (formerly Concurrency) (15.1%)
- **Documentation Coverage:** 96.7742% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Defensive Guards)** (Impact: 31.0)
  * `prompt_to_install_deps` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `get_latest_version` **(Defensive Guards)** (Impact: 12.5)
  * `maybe_init_git` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `cmd` **(Stateful Encapsulated Methods)** (Impact: 10.6)
    * *Intent:* ## Helpers
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`
* *Architecture:* File & Network I/O `io: 6`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.291
  * `Betweenness (structural):` 0.000508 | `Closeness (structural):` 0.015561
  * `Imports (Out-Degree: 7):` Mix.Task, Phx.New
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/phoenix/socket/transport.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.539)
- **Top Global Matches:** file_cluster_16: 5.539, file_cluster_15: 6.628, file_cluster_10: 8.162
- **Magnitude:** 202.74 | **LOC:** 664 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 3.712; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (14.3%), Debt Markers (formerly Tech Debt) (10.9%)
- **Documentation Coverage:** 86.8421% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect_info` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `check_origin` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `check_origin_config` **(Stateful Encapsulated Methods)** (Impact: 15.5)
    * *Intent:* # The same handler may be mounted several times with different # :check_origin options, so the optio...
  * `connect_session` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `load_config` **(Compute Cores)** (Impact: 11.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.712
  * `Betweenness (structural):` 0.000898 | `Closeness (structural):` 0.041246
  * `Imports (Out-Degree: 7):` Logger, Plug.Conn
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/phoenix/endpoint.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.465)
- **Top Global Matches:** file_cluster_15: 6.465, file_cluster_16: 6.578, file_cluster_11: 7.283
- **Magnitude:** 192.24 | **LOC:** 1145 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **3**; blast radius 8.271; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (17.4%), Debt Markers (formerly Tech Debt) (11.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `socket_paths` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `server` **(I/O & Config Routines)** (Impact: 14.1)
  * `__before_compile__` **(Stateful Encapsulated Methods)** (Impact: 12.7)
  * `call` **(Defensive Guards)** (Impact: 11.9)
    * *Intent:* # Inline render errors so we set the endpoint before calling it.
  * `put_socket_opts` **(Stateful Encapsulated Methods)** (Impact: 11.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Async & Concurrency `concurrency: 5`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 44`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.271
  * `Betweenness (structural):` 0.001418 | `Closeness (structural):` 0.052859
  * `Imports (Out-Degree: 5):` Phoenix.Endpoint, Plug.Builder, Plug.Debugger
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `lib/phoenix/transports/long_poll.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.276)
- **Top Global Matches:** file_cluster_16: 5.276, file_cluster_15: 7.635, file_cluster_11: 7.995
- **Magnitude:** 185.56 | **LOC:** 306 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.91; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (25.5%), Debt Markers (formerly Tech Debt) (22.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `publish` **(Stateful Encapsulated Methods)** (Impact: 26.1)
  * `listen` **(Stateful Encapsulated Methods)** (Impact: 21.1)
  * `resume_session` **(Stateful Encapsulated Methods)** (Impact: 15.2)
    * *Intent:* # Retrieves the serialized `Phoenix.LongPoll.Server` pid # by publishing a message in the encrypted ...
  * `server_ref` **(Stateful Encapsulated Methods)** (Impact: 13.8)
    * *Intent:* ## Helpers
  * `transport_dispatch` **(Stateful Encapsulated Methods)** (Impact: 11.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Async & Concurrency `concurrency: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.91
  * `Betweenness (structural):` 0.000287 | `Closeness (structural):` 0.003086
  * `Imports (Out-Degree: 9):` Phoenix.Socket, Plug.Conn
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/phoenix/test/channel_test.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.36)
- **Top Global Matches:** file_cluster_15: 6.36, file_cluster_16: 6.555, file_cluster_11: 7.829
- **Magnitude:** 182.98 | **LOC:** 752 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 2.241; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.9%), Concurrency Surface (formerly Concurrency) (16.8%)
- **Documentation Coverage:** 78.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `join` **(Defensive Guards)** (Impact: 19.4)
  * `subscribe_and_join!` **(Defensive Guards)** (Impact: 13.8)
  * `__connect__` **(Defensive Guards)** (Impact: 10.2)
  * `match_topic_to_channel!` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `socket` **(Stateful Encapsulated Methods)** (Impact: 8.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 31`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.241
  * `Betweenness (structural):` 0.000208 | `Closeness (structural):` 0.003086
  * `Imports (Out-Degree: 8):` Phoenix.Channel.Server, Phoenix.ChannelTest, Phoenix.Socket
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/phoenix/test/conn_test.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.578)
- **Top Global Matches:** file_cluster_15: 6.578, file_cluster_16: 6.677, file_cluster_12: 7.733
- **Magnitude:** 171.68 | **LOC:** 734 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 2.241; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.4%), Complexity Load (formerly Cognitive Load) (3.1%)
- **Documentation Coverage:** 67.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `response_content_type` **(Defensive Guards)** (Impact: 12.8)
  * `response_content_type?` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `dispatch` **(Defensive Guards)** (Impact: 10.6)
  * `receive_response` **(Stateful Encapsulated Methods)** (Impact: 9.7)
  * `redirected_params` **(Type Conversions)** (Impact: 9.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.241
  * `Betweenness (structural):` 0.000114 | `Closeness (structural):` 0.006173
  * `Imports (Out-Degree: 6):` ExUnit.Assertions, Phoenix.ConnTest, Plug.Conn
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/phoenix/digester.ex` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.765)
- **Top Global Matches:** file_cluster_16: 6.765, file_cluster_10: 7.927, file_cluster_15: 8.991
- **Magnitude:** 171.1 | **LOC:** 417 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 5.135; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.9%)
- **Documentation Coverage:** 97.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `digested_url` **(Stateful Encapsulated Methods)** (Impact: 16.7)
  * `digested_contents` **(Stateful Encapsulated Methods)** (Impact: 12.7)
  * `write_to_disk` **(Stateful Encapsulated Methods)** (Impact: 10.6)
  * `digested_url` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `digest_stylesheet_asset_references` **(Stateful Encapsulated Methods)** (Impact: 8.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.135
  * `Betweenness (structural):` 8.9e-05 | `Closeness (structural):` 0.047348
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `integration_test/aggregate_summary.exs` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.41)
- **Top Global Matches:** file_cluster_16: 6.41, file_cluster_10: 6.718, file_cluster_15: 8.234
- **Magnitude:** 164.2 | **LOC:** 686 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_summary` **(I/O & Config Routines)** (Impact: 8.4)
  * `assign_to_lane` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `format_duration_cells` **(Stateful Encapsulated Methods)** (Impact: 7.5)
  * `aggregate_status` **(Encapsulated Accessors)** (Impact: 7.4)
  * `run` **(Callbacks & Closures)** (Impact: 6.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`
* *Architecture:* File & Network I/O `io: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/support/websocket_client.exs` (ELIXIR | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.797)
- **Top Global Matches:** file_cluster_16: 5.797, file_cluster_15: 7.017, file_cluster_11: 8.51
- **Magnitude:** 157.92 | **LOC:** 353 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.573; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_call` **(Defensive Guards)** (Impact: 29.6)
  * `handle_frames` **(Stateful Encapsulated Methods)** (Impact: 17.3)
  * `handle_info` **(Defensive Guards)** (Impact: 12.8)
  * `stream_frame` **(Stateful Encapsulated Methods)** (Impact: 9.3)
    * *Intent:* # Encodes a frame as a binary and sends it along the wire, keeping `conn` # and `websocket` up to da...
  * `handle_call` **(Defensive Guards)** (Impact: 8.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` GenServer, Kernel, Phoenix.Socket.Message
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/phoenix/presence_test.exs` (ELIXIR) | Magnitude: 47.84 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 390), Test Assertions (test: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 79), Async & Concurrency (concurrency: 19)
- `test/phoenix/integration/endpoint_test.exs` (ELIXIR) | Magnitude: 38.36 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Test Assertions (test: 25), Defensive Checks (assert/try/guards) (safety: 17)
- `priv/static/phoenix.cjs.js` (JAVASCRIPT) | Magnitude: 1574.9 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1500), Structural Keywords (return/def/void/export) (structural_boundaries: 425), State Mutation (state_mutation: 286), Calls & Signatures With Arguments (args: 254)
- `assets/js/phoenix/socket.js` (JAVASCRIPT) | Magnitude: 63.4 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 488), Structural Keywords (return/def/void/export) (structural_boundaries: 134), State Mutation (state_mutation: 99), Branches & Conditionals (branch: 89)
- `priv/static/phoenix.js` (JAVASCRIPT) | Magnitude: 1568.94 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1555), Structural Keywords (return/def/void/export) (structural_boundaries: 428), State Mutation (state_mutation: 285), Calls & Signatures With Arguments (args: 255)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `test/phoenix/endpoint/render_errors_test.exs` (ELIXIR) | Magnitude: 41.0 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 273), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Test Assertions (test: 46), Variable Declarations (core_var_decl: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/phoenix/code_reloader/proxy.ex` (ELIXIR) | Magnitude: 45.4 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Calls & Signatures With Arguments (args: 14), Function Declarations (func_start: 14)
- `test/support/http_client.exs` (ELIXIR) | Magnitude: 18.64 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `lib/phoenix/socket/message.ex` (ELIXIR) | Magnitude: 12.72 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Global State (globals: 7), Calls & Signatures With Arguments (args: 4)
- `priv/static/phoenix.mjs` (JAVASCRIPT) | Magnitude: 1542.52 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1492), Structural Keywords (return/def/void/export) (structural_boundaries: 406), State Mutation (state_mutation: 285), Calls & Signatures With Arguments (args: 245)
- `test/phoenix/code_reloader_test.exs` (ELIXIR) | Magnitude: 10.88 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 17), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `lib/mix/phoenix.ex` (ELIXIR) | Magnitude: 153.78 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 337), Structural Keywords (return/def/void/export) (structural_boundaries: 83), Branches & Conditionals (branch: 48), Function Declarations (func_start: 30)
- `lib/phoenix/presence.ex` (ELIXIR) | Magnitude: 154.88 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 557), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Function Declarations (func_start: 46), Calls & Signatures With Arguments (args: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `lib/mix/tasks/phx.gen.auth/hashing_library.ex` (ELIXIR) | Magnitude: 8.52 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/mix/tasks/phx.gen.auth.ex` -> **ARAYN7011** (100.0% isolated ownership) | Magnitude: 354.7
- `integration_test/test/code_generation/app_with_scopes_custom_routes_test.exs` -> **ARAYN7011** (100.0% isolated ownership) | Magnitude: 330.03
- `lib/mix/phoenix/schema.ex` -> **ARAYN7011** (100.0% isolated ownership) | Magnitude: 324.08
- `installer/lib/phx_new/generator.ex` -> **ARAYN7011** (100.0% isolated ownership) | Magnitude: 225.18
- `installer/lib/mix/tasks/phx.new.ex` -> **ARAYN7011** (100.0% isolated ownership) | Magnitude: 209.08

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `assets/js/phoenix/socket.js` -> **Severity: 0.024** (Bridge: 0.0002 * Flux: 100.0%)
- `lib/phoenix/socket/pool_supervisor.ex` -> **Severity: 0.02** (Bridge: 0.0004 * Flux: 51.9459%)
- `assets/js/phoenix/channel.js` -> **Severity: 0.015** (Bridge: 0.0001 * Flux: 100.0%)
- `lib/phoenix.ex` -> **Severity: 0.009** (Bridge: 0.0003 * Flux: 35.8514%)
- `lib/phoenix/endpoint/supervisor.ex` -> **Severity: 0.005** (Bridge: 0.0006 * Flux: 9.1945%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/phoenix/config.ex` -> **Severity: 10.783** (Embedded: 0.214 * Error Risk: 50.3947%)
- `lib/phoenix.ex` -> **Severity: 4.914** (Embedded: 0.0958 * Error Risk: 51.2788%)
- `lib/mix/phoenix.ex` -> **Severity: 2.897** (Embedded: 0.0605 * Error Risk: 47.9121%)
- `installer/test/mix_helper.exs` -> **Severity: 2.533** (Embedded: 0.0556 * Error Risk: 45.5916%)
- `lib/phoenix/socket.ex` -> **Severity: 1.922** (Embedded: 0.0425 * Error Risk: 45.2582%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/phoenix/flash.ex` -> **Severity: 7071.7** (Blast Radius: 70.717 * Doc Risk: 100.0%)
- `lib/phoenix/config.ex` -> **Severity: 3156.288** (Blast Radius: 55.235 * Doc Risk: 57.1429%)
- `lib/phoenix/socket/message.ex` -> **Severity: 3145.425** (Blast Radius: 41.939 * Doc Risk: 75.0%)
- `lib/phoenix/logger.ex` -> **Severity: 2302.415** (Blast Radius: 39.47 * Doc Risk: 58.3333%)
- `lib/phoenix/naming.ex` -> **Severity: 2036.2** (Blast Radius: 20.362 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 346 literal sites + 8 sites through wrappers = 354

- `raise_invalid_route` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `lib/phoenix/verified_routes.ex`
- `abort` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `installer/lib/phx_new/interactive.ex`
- `raise_invalid_query` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lib/phoenix/verified_routes.ex`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6724 call pairs -- scoped 28.4%, unique 6.8%, ambiguous 17.8%, external 47.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| elixir | 4518 | 32.9% | 10.1% | 7.5% | 49.5% |
| javascript | 2186 | 19.2% | 0.0% | 39.3% | 41.5% |
| shell | 20 | 10.0% | 0.0% | 0.0% | 90.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 173 source files by call graph, 0 headers by include count, 151 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/phoenix/config.ex` | 41 | 89 | 37 |
| `lib/phoenix/flash.ex` | 39 | 70 | 51 |
| `lib/phoenix/socket/message.ex` | 21 | 41 | 54 |
| `lib/phoenix/controller.ex` | 19 | 83 | 118 |
| `lib/mix/phoenix.ex` | 17 | 37 | 31 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @jest/globals | 3 | 3 | 0 |
| @eslint/js | 1 | 1 | 0 |
| @stylistic/eslint-plugin | 1 | 1 | 0 |
| eslint-plugin-jest | 1 | 1 | 0 |
| mock-socket | 1 | 1 | 0 |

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
