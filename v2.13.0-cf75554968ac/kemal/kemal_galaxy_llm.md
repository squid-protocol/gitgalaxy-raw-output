# ARCHITECTURAL_BRIEF: kemal
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/kemalcr/kemal.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 106 analyzed artifact(s), 10587 LOC.
- **Load-bearing artifact:** `spec/spec_helper.cr` -- 28 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `.github/skills/crystal-kemal/SKILL.md` -- pulls in 14 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/kemal/helpers/helpers.cr` at magnitude 296.74 (structural weight, not risk).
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
| Total Artifacts | 120 |
| Analyzed Artifacts (Scanned) | 106 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 14 |
| Total LOC | 10587 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 88.3% |
| Dominant Lang | CRYSTAL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3694 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4682 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3881 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CRYSTAL | 77 | 10464 | 72.6% |
| MARKDOWN | 21 | 0 | 19.8% |
| YAML | 4 | 112 | 3.8% |
| PLAINTEXT | 3 | 0 | 2.8% |
| HTML | 1 | 11 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 106 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 32%, Declarative / Non-Code 23%, Parameter Forwarders Files 18%, Large Core Modules (3) 10%, Encapsulated Accessors Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 82 | 77.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 24 | 22.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 14*

**Composition by Extension & Reason:**
- `.ecr`: 9x Excluded (Unsupported Extension: '.ecr')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cr`: 1x Excluded (Saturation: Line 40 exceeds 500 chars), 1x Excluded (Saturation: Line 18 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 29.2 | 12.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.0 | 46.2 | 52.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 26.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 69.2 | 4.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 6.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 54.7 | 1.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 124 | 34 | 3 | `spec/router_spec.cr` |
| cleanup | 52 | 16 | 1 | `spec/exception_handler_spec.cr` |
| guards | 271 | 41 | 7 | `spec/param_parser_spec.cr` |
| danger | 84 | 24 | 2 | `spec/exception_handler_spec.cr` |
| concurrency | 37 | 9 | 0 | `spec/run_spec.cr` |
| connectivity | 1344 | 75 | 27 | `spec/exception_handler_spec.cr` |
| io | 494 | 51 | 12 | `spec/exception_handler_spec.cr` |
| crypto | 0 | 0 | 0 | - |
| ipc | 69 | 14 | 1 | `spec/exception_handler_spec.cr` |
| time | 49 | 14 | 1 | `spec/run_spec.cr` |
| serialization | 48 | 11 | 0 | `examples/json-api/app.cr` |
| regex | 15 | 8 | 0 | `spec/static_file_handler_spec.cr` |
| events | 20 | 10 | 0 | `src/kemal/cli.cr` |
| tests | 1988 | 30 | 57 | `spec/route_handler_spec.cr` |
| docs | 6 | 4 | 0 | `.github/workflows/ci.yml` |
| debt | 75 | 20 | 1 | `spec/handler_spec.cr` |
| mutation | 4195 | 70 | 85 | `spec/helpers_spec.cr` |
| dead_code | 135 | 32 | 4 | `src/kemal/ext/context.cr` |
| credential | 1 | 1 | 0 | `spec/websocket_handler_spec.cr` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 1 | 1 | 0 | `src/kemal/helpers/helpers.cr` |
| ui | 3 | 1 | 0 | `src/kemal/helpers/macros.cr` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `spec/exception_handler_spec.cr` (Hits: 99)
- `spec/static_file_handler_spec.cr` (Hits: 41)
- `spec/helpers_spec.cr` (Hits: 37)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **spec_helper.cr** (`spec/spec_helper.cr`) — 28 inbound connections
2. **config.cr** (`src/kemal/config.cr`) — 27 inbound connections
3. **kemal.cr** (`src/kemal.cr`) — 16 inbound connections
4. **dsl.cr** (`src/kemal/dsl.cr`) — 14 inbound connections
5. **response.cr** (`src/kemal/ext/response.cr`) — 14 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **SKILL.md** (`.github/skills/crystal-kemal/SKILL.md`) — 14 outbound dependencies
2. **kemal.cr** (`src/kemal.cr`) — 7 outbound dependencies
3. **app.cr** (`examples/mysql-db/app.cr`) — 5 outbound dependencies
4. **app.cr** (`examples/postgresql-db/app.cr`) — 5 outbound dependencies
5. **SKILL.md** (`.github/skills/kemal-core/SKILL.md`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `send_file` **(Many-Argument Workhorses)** (@ `src/kemal/helpers/helpers.cr`) -> Impact: **56.3** | LOC: 98
  * *Intent:* # send_file env, "./path/to/file" # ``` # # Optionally you can override the mime_type # # ``` # send_file env, "./path/to/file", "image/jpeg" # ``` # ...
- `call` **(Compute Cores)** (@ `src/kemal/static_file_handler.cr`) -> Impact: **45.2** | LOC: 83
- `run` **(Many-Argument Workhorses)** (@ `src/kemal.cr`) -> Impact: **28.4** | LOC: 32
  * *Intent:* # The command to run a `Kemal` application. # # If *port* is not given Kemal will use `Kemal::Config#port` # # To use custom command line arguments, s...
- `select_content_coding` **(Compute Cores)** (@ `src/kemal/helpers/utils.cr`) -> Impact: **25.7** | LOC: 30
  * *Intent:* # # Returns `"identity"` when the body should be sent unencoded, and `nil` when the field # value rules out every coding, `identity` included. RFC 911...
- `call_block_for_path_type` **(Stateful Encapsulated Methods)** (@ `src/kemal/filter_handler.cr`) -> Impact: **22.6** | LOC: 36
  * *Intent:* # Execution order: # 1. Global filters (`before_all` / `after_all`) - always run, exactly once # 2. Path-specific filters - every filter path matching...
- `_add_route_filter` **(Many-Argument Workhorses)** (@ `src/kemal/filter_handler.cr`) -> Impact: **19.3** | LOC: 28
  * *Intent:* # :nodoc:
- `parse_range_spec` **(Stateful Encapsulated Methods)** (@ `src/kemal/helpers/helpers.cr`) -> Impact: **18.6** | LOC: 25
  * *Intent:* # Parses one range-spec of a `bytes` range set into inclusive `{first, last}` positions # clamped to *file_size*. Returns `nil` for a malformed or inv...
- `serve_file_with_cache` **(Stateful Encapsulated Methods)** (@ `src/kemal/static_file_handler.cr`) -> Impact: **17.6** | LOC: 32
  * *Intent:* # Settles which representation of *file_path* answers this request before the cache # check runs, so that one decision governs the `Vary` and the enti...
- `parse_files` **(Defensive Guards)** (@ `src/kemal/param_parser.cr`) -> Impact: **16.8** | LOC: 54
- `call` **(Compute Cores)** (@ `src/kemal/websocket_handler.cr`) -> Impact: **15.9** | LOC: 36

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `spec` | 28 | 2723.38 | 10.56% | 0.0% |
| `src/kemal` | 25 | 1788.14 | 50.79% | 64.98% |
| `src/kemal/helpers` | 4 | 578.84 | 74.14% | 59.74% |
| `spec/middleware` | 1 | 151.02 | 27.03% | 0.0% |
| `src/kemal/ext` | 2 | 95.7 | 57.36% | 90.88% |
| `src` | 1 | 83.16 | 63.87% | 0.0% |
| `examples/json-api` | 1 | 65.76 | 68.11% | 0.0% |
| `examples/redis` | 1 | 62.32 | 65.19% | 0.0% |
| `__monolith__` | 5 | 41.14 | 0.0% | 0.0% |
| `examples/mysql-db` | 1 | 39.66 | 59.87% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/kemal/ext/context.cr` -> **99.9996%** Exposure
- `src/kemal/head_request_handler.cr` -> **99.999%** Exposure
- `.github/workflows/ci.yml` -> **99.937%** Exposure
- `src/kemal/param_parser.cr` -> **99.9173%** Exposure
- `src/kemal/handler.cr` -> **99.7697%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/kemal/cli.cr` -> **100.0%** Exposure
- `src/kemal/config.cr` -> **100.0%** Exposure
- `src/kemal/filter_handler.cr` -> **100.0%** Exposure
- `src/kemal/helpers/helpers.cr` -> **100.0%** Exposure
- `src/kemal/helpers/macros.cr` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `spec/handler_spec.cr` -> **0** Orphaned Functions | **14** Duplicates
- `src/kemal/ext/context.cr` -> **14** Orphaned Functions | **0** Duplicates
- `src/kemal/config.cr` -> **12** Orphaned Functions | **0** Duplicates
- `src/kemal/param_parser.cr` -> **12** Orphaned Functions | **0** Duplicates
- `src/kemal/head_request_handler.cr` -> **7** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `73` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/kemal/helpers/helpers.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.085)
- **Top Global Matches:** file_cluster_4: 8.085, file_cluster_16: 9.806, file_cluster_15: 9.914
- **Magnitude:** 296.74 | **LOC:** 448 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **3**; blast radius 20.738; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_file` **(Many-Argument Workhorses)** (Impact: 56.3)
    * *Intent:* # send_file env, "./path/to/file" # ``` # # Optionally you can override the mime_type # # ``` # send...
  * `parse_range_spec` **(Stateful Encapsulated Methods)** (Impact: 18.6)
    * *Intent:* # Parses one range-spec of a `bytes` range set into inclusive `{first, last}` positions # clamped to...
  * `parse_ranges` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* # Parses a `Range` request header per RFC 9110 §14.1.2 into inclusive `{first, last}` byte # positio...
  * `if_range_matches?` **(Stateful Encapsulated Methods)** (Impact: 12.0)
    * *Intent:* # Whether a `Range` may be honoured under the request's `If-Range` (RFC 9110 §13.1.5): true # when t...
  * `attachment` **(Stateful Encapsulated Methods)** (Impact: 10.3)
    * *Intent:* # Set the Content-Disposition to "attachment" with the specified filename, # instructing the user ag...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 52`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 21`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.738
  * `Betweenness (structural):` 0.011699 | `Closeness (structural):` 0.222487
  * `Imports (Out-Degree: 3):` gzip, zlib, mime
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `spec/helpers_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.395)
- **Top Global Matches:** file_cluster_10: 7.395, file_cluster_2: 8.521, file_cluster_13: 9.696
- **Magnitude:** 295.68 | **LOC:** 1015 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.8%), Complexity Load (formerly Cognitive Load) (15.9%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `with_compressible_file` **(Stateful Encapsulated Methods)** (Impact: 2.1)
    * *Intent:* # Yields the path of a file `send_file` compresses: an extension in `Kemal::Utils::ZIP_TYPES` # and ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 202`
* *Architecture:* File & Network I/O `io: 37`, Public / Exported Surface `api: 57`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 249`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 8.3e-05 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 7):` handler_spec, spec_helper
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spec/exception_handler_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.112)
- **Top Global Matches:** file_cluster_10: 8.112, file_cluster_2: 9.154, file_cluster_16: 10.068
- **Magnitude:** 258.78 | **LOC:** 817 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.9%), Concurrency Surface (formerly Concurrency) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exchange_on_one_connection` **(Stateful Encapsulated Methods)** (Impact: 2.1)
    * *Intent:* # Writes *payload* to a fresh connection to *port* and reads until the server # closes it. Returns w...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 166`
* *Architecture:* File & Network I/O `io: 99`, Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 145`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 9.4e-05 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 7):` spec_helper, spec
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/kemal/route_handler.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.573)
- **Top Global Matches:** file_cluster_16: 7.573, file_cluster_15: 7.998, file_cluster_0: 8.27
- **Magnitude:** 256.88 | **LOC:** 373 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.461; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_request` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* # Processes the route if it's a match. Otherwise renders 405 when the path # is routed for another m...
  * `allowed_methods` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* # pre-405 answer of `404` rather than reporting a wrong `Allow`. # # A `ws` route is reported as `GE...
  * `lookup_route` **(Compute Cores)** (Impact: 13.5)
    * *Intent:* # Looks up the route from the Radix::Tree for the first time and caches to improve performance. # Ca...
  * `delete` **(Compute Cores)** (Impact: 9.4)
  * `validate_query_request!` **(Encapsulated Accessors)** (Impact: 5.9)
    * *Intent:* # RFC 10008 requires failing a QUERY request whose content lacks a media # type. Only the missing-he...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Locks & Synchronization `sync_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.461
  * `Betweenness (structural):` 0.00235 | `Closeness (structural):` 0.221675
  * `Imports (Out-Degree: 4):` HTTP::Handler, radix
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `spec/websocket_handler_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_10: 8.463, file_cluster_15: 9.017, file_cluster_2: 9.771
- **Magnitude:** 246.44 | **LOC:** 528 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 4.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (74.1%), Guard Balance (formerly Safety Score) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `raw_http_exchange` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* # Raw TCP exchange against a live HTTP::Server (needed to exercise Crystal keep-alive).
  * `read_socket_until_timeout` **(Type Conversions)** (Impact: 3.3)
  * `call_ws_handler_response` **(Parameter Forwarders)** (Impact: 2.2)
  * `assert_websocket_method_not_allowed` **(Defensive Guards)** (Impact: 2.1)
  * `assert_websocket_forbidden_closed` **(Defensive Guards)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 187
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 175`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Test Assertions `test: 82`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 7):` spec_helper, spec, socket
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/kemal/helpers/utils.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.077)
- **Top Global Matches:** file_cluster_12: 7.077, file_cluster_15: 8.065, file_cluster_16: 8.826
- **Magnitude:** 237.82 | **LOC:** 327 | **CtrlFlow:** 36.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); blast radius 48.447; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.4%), Complexity Load (formerly Cognitive Load) (89.1%), Guard Balance (formerly Safety Score) (80.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `select_content_coding` **(Compute Cores)** (Impact: 25.7)
    * *Intent:* # # Returns `"identity"` when the body should be sent unencoded, and `nil` when the field # value ru...
  * `content_disposition` **(Compute Cores)** (Impact: 11.5)
    * *Intent:* # ([RFC 6266 §4.3](https://www.rfc-editor.org/rfc/rfc6266#section-4.3)). # # The `filename` paramete...
  * `append_vary` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* # Adds *field* to the `Vary` response header, keeping the fields already listed there. # A field tha...
  * `qvalue` **(Stateful Encapsulated Methods)** (Impact: 9.2)
    * *Intent:* # Reads the `q` parameter out of the parameters of one `Accept-Encoding` element. # Returns `1.0` wh...
  * `malformed_request_target?` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* # Whether *path* - `HTTP::Request#path`, the request-target as Crystal parses # it, query left out -...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 39`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.447
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.273205
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `spec/route_handler_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.784)
- **Top Global Matches:** file_cluster_10: 7.784, file_cluster_15: 8.717, file_cluster_2: 9.186
- **Magnitude:** 234.68 | **LOC:** 1199 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.4%), Concurrency Surface (formerly Concurrency) (26.9%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call` **(Compute Cores)** (Impact: 3.1)
  * `call` **(Compute Cores)** (Impact: 3.0)
  * `call` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 128`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 62`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 257`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 0.000359 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 13):` spec_helper, spec
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/kemal/static_file_handler.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.449)
- **Top Global Matches:** file_cluster_4: 7.449, file_cluster_16: 10.883, file_cluster_12: 11.282
- **Magnitude:** 233.74 | **LOC:** 271 | **CtrlFlow:** 37.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 25.228; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call` **(Compute Cores)** (Impact: 45.2)
  * `serve_file_with_cache` **(Stateful Encapsulated Methods)** (Impact: 17.6)
    * *Intent:* # Settles which representation of *file_path* answers this request before the cache # check runs, so...
  * `normalize_request_path` **(Stateful Encapsulated Methods)** (Impact: 13.8)
    * *Intent:* # The stdlib adds the trailing slash to a directory URL whenever its own # `directory_listing` flag ...
  * `directory_index` **(Stateful Encapsulated Methods)** (Impact: 12.9)
  * `not_modified?` **(Stateful Encapsulated Methods)** (Impact: 12.7)
    * *Intent:* # Whether the client's copy is still current, and the answer is a `304`. # # `HTTP::StaticFileHandle...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.228
  * `Betweenness (structural):` 0.011752 | `Closeness (structural):` 0.248357
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `spec/static_file_handler_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.879)
- **Top Global Matches:** file_cluster_10: 6.879, file_cluster_2: 8.793, file_cluster_15: 9.73
- **Magnitude:** 218.08 | **LOC:** 550 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.6%), Complexity Load (formerly Cognitive Load) (25.1%), Connectivity (formerly Api Exposure) (1.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle` **(Stateful Encapsulated Methods)** (Impact: 2.7)
  * `with_precompressed_asset` **(Stateful Encapsulated Methods)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 112`
* *Architecture:* File & Network I/O `io: 41`, Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 162`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 0.000189 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 7):` spec_helper, file_utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spec/router_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.674)
- **Top Global Matches:** file_cluster_10: 7.674, file_cluster_2: 8.61, file_cluster_16: 9.595
- **Magnitude:** 200.56 | **LOC:** 837 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.444; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.5%), Connectivity (formerly Api Exposure) (6.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handshake_response` **(Encapsulated Accessors)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 148`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 131`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 3):` spec_helper
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/kemal/param_parser.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.167)
- **Top Global Matches:** file_cluster_16: 8.167, file_cluster_0: 8.443, file_cluster_10: 9.124
- **Magnitude:** 184.92 | **LOC:** 304 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 24.395; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (82.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_files` **(Defensive Guards)** (Impact: 16.8)
  * `parse_json` **(Stateful Encapsulated Methods)** (Impact: 13.1)
    * *Intent:* # Parses JSON request body if Content-Type is `application/json`. # # - If request body is a JSON `H...
  * `raw_body` **(I/O & Config Routines)** (Impact: 5.7)
    * *Intent:* # Returns the raw request body, read and cached on first access, so several # handlers can look at i...
  * `increment_bytes_read` **(Stateful Encapsulated Methods)** (Impact: 4.5)
  * `parse_body` **(Stateful Encapsulated Methods)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 42`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.395
  * `Betweenness (structural):` 0.003396 | `Closeness (structural):` 0.190703
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `spec/filters_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.703)
- **Top Global Matches:** file_cluster_10: 5.703, file_cluster_2: 7.035, file_cluster_17: 8.389
- **Magnitude:** 176.6 | **LOC:** 580 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.5%), Connectivity (formerly Api Exposure) (10.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* State Mutation `state_mutation: 130`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 28`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 128`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 9.9e-05 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 8):` spec_helper
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/kemal/filter_handler.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.814)
- **Top Global Matches:** file_cluster_0: 7.814, file_cluster_16: 9.05, file_cluster_15: 9.384
- **Magnitude:** 166.02 | **LOC:** 301 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **1**; blast radius 15.284; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call_block_for_path_type` **(Stateful Encapsulated Methods)** (Impact: 22.6)
    * *Intent:* # Execution order: # 1. Global filters (`before_all` / `after_all`) - always run, exactly once # 2. ...
  * `_add_route_filter` **(Many-Argument Workhorses)** (Impact: 19.3)
    * *Intent:* # :nodoc:
  * `call` **(I/O & Config Routines)** (Impact: 15.5)
    * *Intent:* # The call order of the filters is `before_all -> before_x -> X -> after_x -> after_all`.
  * `unrouted_filters` **(Stateful Encapsulated Methods)** (Impact: 6.1)
    * *Intent:* # The router filters of a route on the request path, for a request no route # serves. Only looked up...
  * `halted?` **(Encapsulated Accessors)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.284
  * `Betweenness (structural):` 0.0051 | `Closeness (structural):` 0.215021
  * `Imports (Out-Degree: 3):` HTTP::Handler
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/kemal/config.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.521)
- **Top Global Matches:** file_cluster_11: 7.521, file_cluster_16: 7.895, file_cluster_15: 7.988
- **Magnitude:** 164.3 | **LOC:** 285 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); blast radius 87.893; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialize` **(I/O & Config Routines)** (Impact: 4.2)
  * `setup` **(I/O & Config Routines)** (Impact: 3.8)
  * `setup_custom_handlers` **(Stateful Encapsulated Methods)** (Impact: 3.8)
  * `setup_log_handler` **(Encapsulated Accessors)** (Impact: 3.4)
  * `setup_error_handler` **(Encapsulated Accessors)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 71`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 87.893
  * `Betweenness (structural):` 0.023025 | `Closeness (structural):` 0.359979
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `spec/middleware/filters_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.778)
- **Top Global Matches:** file_cluster_10: 5.778, file_cluster_2: 6.248, file_cluster_17: 7.646
- **Magnitude:** 151.02 | **LOC:** 348 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.308; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.0%), Connectivity (formerly Api Exposure) (2.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 110`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.308
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` spec_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/kemal/websocket_handler.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.333)
- **Top Global Matches:** file_cluster_16: 6.333, file_cluster_15: 7.342, file_cluster_11: 8.442
- **Magnitude:** 148.24 | **LOC:** 178 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 10.345; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call` **(Compute Cores)** (Impact: 15.9)
  * `normalize_websocket_origin` **(Stateful Encapsulated Methods)** (Impact: 15.2)
  * `websocket_same_origin?` **(Stateful Encapsulated Methods)** (Impact: 12.8)
    * *Intent:* # Same-origin: Origin's host[:port] must match the request Host header. # Scheme is taken from the (...
  * `websocket_origin_allowed?` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `upgrade_request?` **(Compute Cores)** (Impact: 4.5)
    * *Intent:* # :nodoc:
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.345
  * `Betweenness (structural):` 0.001511 | `Closeness (structural):` 0.188459
  * `Imports (Out-Degree: 2):` HTTP::Handler
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `spec/param_parser_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.164)
- **Top Global Matches:** file_cluster_10: 7.164, file_cluster_2: 9.049, file_cluster_15: 9.196
- **Magnitude:** 144.24 | **LOC:** 701 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.444; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.2%), Complexity Load (formerly Cognitive Load) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multipart_files_body` **(Callbacks & Closures)** (Impact: 2.2)
    * *Intent:* # A multipart body of one one-byte file part per name, in order.
  * `multipart_request` **(Parameter Forwarders)** (Impact: 2.1)
  * `json_request` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 119`
* *Architecture:* File & Network I/O `io: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Test Assertions `test: 125`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 0.000196 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 4):` spec_helper
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spec/run_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.612)
- **Top Global Matches:** file_cluster_12: 8.612, file_cluster_10: 9.531, file_cluster_16: 9.63
- **Magnitude:** 144.22 | **LOC:** 248 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.444; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (57.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_listening` **(Stateful Encapsulated Methods)** (Impact: 9.1)
    * *Intent:* # Starts the shutdown app with the given `shutdown_timeout` and `/slow` duration, # yields its port ...
  * `finish` **(Stateful Encapsulated Methods)** (Impact: 7.8)
    * *Intent:* # Waits for the process to exit, killing it if it takes longer than *limit* so the # suite never han...
  * `shutdown_app_binary` **(Stateful Encapsulated Methods)** (Impact: 3.8)
  * `run` **(Stateful Encapsulated Methods)** (Impact: 3.6)
  * `slow_request` **(Encapsulated Accessors)** (Impact: 1.9)
    * *Intent:* # Asks for `/slow` in the background; the channel delivers the response, or the # error the client s...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 12 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 42
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 35`
* *Architecture:* File & Network I/O `io: 20`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 1):` spec_helper
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/kemal/router.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.792)
- **Top Global Matches:** file_cluster_16: 8.792, file_cluster_10: 8.979, file_cluster_0: 9.321
- **Magnitude:** 128.08 | **LOC:** 328 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 8.792; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scoped_filters` **(Stateful Encapsulated Methods)** (Impact: 10.5)
    * *Intent:* # The filters among *filters* - `{method, key, block}`, outer routers first, # each in definition or...
  * `filter_pattern` **(Stateful Encapsulated Methods)** (Impact: 7.6)
    * *Intent:* # `:param` matches one segment and `*glob` the rest, as in a route path.
  * `join_paths` **(Stateful Encapsulated Methods)** (Impact: 7.3)
  * `register_routes` **(Callbacks & Closures)** (Impact: 5.5)
    * *Intent:* # Registers all routes, filters, and websockets with Kemal's handlers. # This is called automaticall...
  * `add_filter` **(Stateful Encapsulated Methods)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 30`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 15`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.792
  * `Betweenness (structural):` 0.000633 | `Closeness (structural):` 0.178571
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `spec/handler_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.972)
- **Top Global Matches:** file_cluster_10: 6.972, file_cluster_2: 8.346, file_cluster_15: 8.362
- **Magnitude:** 121.08 | **LOC:** 438 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 4.984; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (64.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.3%), Complexity Load (formerly Cognitive Load) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call` **(Compute Cores)** (Impact: 3.1)
  * `call` **(Compute Cores)** (Impact: 3.1)
  * `call` **(Compute Cores)** (Impact: 3.1)
  * `call` **(Compute Cores)** (Impact: 3.1)
  * `call` **(Compute Cores)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 29`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 57`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.984
  * `Betweenness (structural):` 0.000172 | `Closeness (structural):` 0.019048
  * `Imports (Out-Degree: 5):` spec_helper
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `spec/path_handler_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.755)
- **Top Global Matches:** file_cluster_10: 6.755, file_cluster_15: 8.097, file_cluster_2: 8.311
- **Magnitude:** 83.82 | **LOC:** 299 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.444; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.0%), Connectivity (formerly Api Exposure) (10.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialize` **(Parameter Forwarders)** (Impact: 1.8)
  * `initialize` **(Parameter Forwarders)** (Impact: 1.8)
  * `call` **(Parameter Forwarders)** (Impact: 1.7)
  * `call` **(Parameter Forwarders)** (Impact: 1.6)
  * `call` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 55`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 0.000101 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 3):` spec_helper
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/kemal.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 14.799)
- **Top Global Matches:** file_cluster_16: 14.799, file_cluster_15: 14.97, file_cluster_10: 15.667
- **Magnitude:** 83.16 | **LOC:** 144 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **7**; blast radius 62.228; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.9%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* # The command to run a `Kemal` application. # # If *port* is not given Kemal will use `Kemal::Config...
  * `display_startup_message` **(Callbacks & Closures)** (Impact: 5.6)
  * `stop` **(I/O & Config Routines)** (Impact: 5.5)
    * *Intent:* # Stops accepting connections. Requests already being served are left to finish; # `Kemal.run` waits...
  * `wait_for_in_flight_requests` **(Stateful Encapsulated Methods)** (Impact: 4.9)
    * *Intent:* # Blocks until no request is in flight, or *config*.shutdown_timeout has passed.
  * `setup_trap_signal` **(Stateful Encapsulated Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 8`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 7`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 62.228
  * `Betweenness (structural):` 0.084902 | `Closeness (structural):` 0.256085
  * `Imports (Out-Degree: 31):` *, *, *, http, json, log, uri
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `spec/upload_cleanup_spec.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.1)
- **Top Global Matches:** file_cluster_10: 8.1, file_cluster_16: 8.521, file_cluster_15: 8.732
- **Magnitude:** 82.12 | **LOC:** 216 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.7%), Connectivity (formerly Api Exposure) (4.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call` **(Compute Cores)** (Impact: 3.3)
  * `uploaded_tempfiles_left_on_disk` **(Encapsulated Accessors)** (Impact: 3.0)
  * `spooled_tempfiles_left_on_disk` **(Encapsulated Accessors)** (Impact: 3.0)
  * `upload_request` **(Stateful Encapsulated Methods)** (Impact: 2.3)
  * `uploads_request` **(Stateful Encapsulated Methods)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 7`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.444
  * `Betweenness (structural):` 0.000107 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 8):` spec_helper
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/kemal/exception_handler.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.549)
- **Top Global Matches:** file_cluster_16: 7.549, file_cluster_15: 8.39, file_cluster_2: 8.595
- **Magnitude:** 81.54 | **LOC:** 151 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 24.979; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (69.1%), Guard Balance (formerly Safety Score) (57.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call_exception_with_status_code` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `call` **(Defensive Guards)** (Impact: 7.7)
  * `call_method_not_allowed` **(Stateful Encapsulated Methods)** (Impact: 7.5)
    * *Intent:* # Answers a 405 with the `Allow` header RFC 9110 §15.5.6 makes mandatory. # The header is set before...
  * `call_default_exception` **(Stateful Encapsulated Methods)** (Impact: 6.7)
    * *Intent:* # Renders a plain-text response for exceptions with a fixed status code # when no custom error handl...
  * `call_fixed_status` **(Stateful Encapsulated Methods)** (Impact: 6.3)
    * *Intent:* # Dispatches a framework-raised exception with a fixed status code: a custom # handler registered fo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.979
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.248357
  * `Imports (Out-Degree: 1):` HTTP::Handler
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/kemal/ext/context.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.155)
- **Top Global Matches:** file_cluster_11: 6.155, file_cluster_15: 6.419, file_cluster_2: 8.194
- **Magnitude:** 80.98 | **LOC:** 212 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); blast radius 20.512; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (90.9%), Mutation Surface (formerly State Flux) (85.0%), Guard Balance (formerly Safety Score) (64.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `redirect` **(Type Conversions)** (Impact: 7.0)
    * *Intent:* # Sets `Location` and the status. A redirect issued after an earlier one - a # `before` filter that ...
  * `params` **(I/O & Config Routines)** (Impact: 5.4)
    * *Intent:* # Optimized: Use cached lookup results to avoid redundant route lookups # when params is accessed af...
  * `effective_route_method` **(Type Conversions)** (Impact: 3.3)
    * *Intent:* # The HTTP method of the route that actually serves this request. A `HEAD` # request with no `HEAD` ...
  * `invalidate_route_cache` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* # Clears the cached route lookup and updates params with new route. Used by handlers that # modify t...
  * `route_lookup` **(Type Conversions)** (Impact: 2.1)
    * *Intent:* # Optimized: Cache route lookup result to avoid redundant lookups # when called multiple times (e.g....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 16`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.512
  * `Betweenness (structural):` 0.004586 | `Closeness (structural):` 0.23909
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/kemal/handler.cr` (CRYSTAL) | Magnitude: 70.1 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 16), Function Declarations (func_start: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/kemal/event_stream.cr` (CRYSTAL) | Magnitude: 43.16 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Function Declarations (func_start: 9), Branches & Conditionals (branch: 7)
- `spec/spec_helper.cr` (CRYSTAL) | Magnitude: 67.28 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), State Mutation (state_mutation: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Server Response Boundaries (ssr_boundaries: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `spec/static/dir/index.html` (HTML) | Magnitude: 15.22 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `src/kemal/null_log_handler.cr` (CRYSTAL) | Magnitude: 3.3 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Server Response Boundaries (ssr_boundaries: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `examples/mysql-db/app.cr` (CRYSTAL) | Magnitude: 39.66 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8), State Mutation (state_mutation: 7)
- `examples/postgresql-db/app.cr` (CRYSTAL) | Magnitude: 39.66 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 8), State Mutation (state_mutation: 7)
- `src/kemal/helpers/macros.cr` (CRYSTAL) | Magnitude: 27.06 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Function Declarations (func_start: 7)
- `src/kemal/request_log_handler.cr` (CRYSTAL) | Magnitude: 10.12 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), State Mutation (state_mutation: 3), Variable Declarations (core_var_decl: 3)
- `src/kemal/dsl.cr` (CRYSTAL) | Magnitude: 50.9 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Server Response Boundaries (ssr_boundaries: 32), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/kemal.cr` (CRYSTAL) | Magnitude: 83.16 | Delta: **0.171** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Branches & Conditionals (branch: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Server Response Boundaries (ssr_boundaries: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `spec/all_spec.cr` (CRYSTAL) | Magnitude: 1.12 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Imports & Includes (import: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `examples/unix-domain-socket/app.cr` (CRYSTAL) | Magnitude: 4.2 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/kemal/helpers/helpers.cr` -> **Serdar Dogruyol - Sedo セド** (100.0% isolated ownership) | Magnitude: 296.74
- `spec/helpers_spec.cr` -> **Serdar Dogruyol - Sedo セド** (100.0% isolated ownership) | Magnitude: 295.68
- `spec/exception_handler_spec.cr` -> **Serdar Dogruyol - Sedo セド** (100.0% isolated ownership) | Magnitude: 258.78
- `src/kemal/route_handler.cr` -> **Serdar Dogruyol - Sedo セド** (100.0% isolated ownership) | Magnitude: 256.88
- `spec/websocket_handler_spec.cr` -> **Serdar Dogruyol - Sedo セド** (100.0% isolated ownership) | Magnitude: 246.44

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/kemal.cr` -> **Severity: 8.483** (Bridge: 0.0849 * Flux: 99.9144%)
- `src/kemal/config.cr` -> **Severity: 2.303** (Bridge: 0.023 * Flux: 100.0%)
- `src/kemal/static_file_handler.cr` -> **Severity: 1.175** (Bridge: 0.0118 * Flux: 100.0%)
- `src/kemal/helpers/helpers.cr` -> **Severity: 1.17** (Bridge: 0.0117 * Flux: 100.0%)
- `src/kemal/dsl.cr` -> **Severity: 0.744** (Bridge: 0.0158 * Flux: 47.146%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/kemal/config.cr` -> **Severity: 26.488** (Embedded: 0.36 * Error Risk: 73.5827%)
- `src/kemal/helpers/utils.cr` -> **Severity: 21.982** (Embedded: 0.2732 * Error Risk: 80.4586%)
- `src/kemal/static_file_handler.cr` -> **Severity: 18.421** (Embedded: 0.2484 * Error Risk: 74.1723%)
- `src/kemal/helpers/helpers.cr` -> **Severity: 16.763** (Embedded: 0.2225 * Error Risk: 75.3454%)
- `src/kemal.cr` -> **Severity: 16.126** (Embedded: 0.2561 * Error Risk: 62.971%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/kemal/config.cr` -> **Severity: 8789.3** (Blast Radius: 87.893 * Doc Risk: 100.0%)
- `src/kemal.cr` -> **Severity: 6222.8** (Blast Radius: 62.228 * Doc Risk: 100.0%)
- `src/kemal/helpers/utils.cr` -> **Severity: 4844.7** (Blast Radius: 48.447 * Doc Risk: 100.0%)
- `spec/spec_helper.cr` -> **Severity: 4245.4** (Blast Radius: 42.454 * Doc Risk: 100.0%)
- `src/kemal/request_log_handler.cr` -> **Severity: 2563.3** (Blast Radius: 25.633 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2754 call pairs -- scoped 17.7%, unique 5.3%, ambiguous 11.5%, external 65.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| crystal | 2754 | 17.7% | 5.3% | 11.5% | 65.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 52 source files by call graph, 0 headers by include count, 54 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `spec/spec_helper.cr` | 33 (+1 possible) | 21 | 13 |
| `src/kemal/ext/context.cr` | 30 | 15 | 10 |
| `src/kemal/config.cr` | 28 | 48 | 24 |
| `src/kemal/route_handler.cr` | 25 (+5 possible) | 18 | 23 |
| `src/kemal/dsl.cr` | 12 (+2 possible) | 2 | 0 |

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
