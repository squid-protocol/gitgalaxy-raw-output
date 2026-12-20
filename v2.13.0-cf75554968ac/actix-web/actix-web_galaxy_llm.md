# ARCHITECTURAL_BRIEF: actix-web
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/actix/actix-web.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 390 analyzed artifact(s), 59653 LOC.
- **Load-bearing artifact:** `actix-http/src/lib.rs` -- 108 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `actix-http/src/header/mod.rs` -- pulls in 122 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `actix-web/src/introspection.rs` at magnitude 585.3 (structural weight, not risk).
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
| Total Artifacts | 442 |
| Analyzed Artifacts (Scanned) | 390 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 52 |
| Total LOC | 59653 |
| Volatility Index | 0.013 |
| % Scanned of codebase = | 88.2% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4233 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0914 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 48.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.7677 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 312 | 59078 | 80.0% |
| MARKDOWN | 34 | 0 | 8.7% |
| PLAINTEXT | 28 | 0 | 7.2% |
| YAML | 11 | 383 | 2.8% |
| SHELL | 4 | 192 | 1.0% |
| JAVASCRIPT | 1 | 0 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 390 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 24%, Generic / Templated Code Files 22%, State Mutators Files 17%, Large Core Modules (3) 12%, Declarative / Non-Code 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 328 | 84.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 62 | 15.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 52*

**Composition by Extension & Reason:**
- `.toml`: 12x Unsupported Format (.toml), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.toml')
- `.stderr`: 13x Excluded (Unsupported Extension: '.stderr')
- `.yml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: docs), 1x Unsupported Format (.undeterminable)
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.binary`: 3x Excluded (Unsupported Extension: '.binary')
- `.dot`: 3x Excluded (ignored directory: docs)
- `.br`: 2x Excluded (Unsupported Extension: '.br')
- `.gz`: 2x Excluded (Explicitly Denied Extension: '.gz')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.xz`: 1x Excluded (Explicitly Denied Extension: '.xz')
- `.zst`: 1x Excluded (Unsupported Extension: '.zst')
- `.md`: 1x Excluded (ignored directory: docs)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 93.1 | 10.9 | 6.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.1 | 36.5 | 48.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.4 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 79.6 | 28.3 | 30.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 45.2 | 36.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 17.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.1 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.7 | 73.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 294 | 85 | 3 | `actix-web/src/rmap.rs` |
| cleanup | 61 | 23 | 0 | `awc/src/client/pool.rs` |
| guards | 1298 | 202 | 11 | `actix-web/src/server.rs` |
| danger | 2426 | 194 | 16 | `actix-http/tests/test_server.rs` |
| concurrency | 3579 | 193 | 25 | `actix-files/src/lib.rs` |
| connectivity | 3987 | 278 | 28 | `actix-web/src/service.rs` |
| io | 113 | 34 | 0 | `actix-http/tests/test_server.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 9 | 4 | 0 | `actix-web/tests/test_httpserver.rs` |
| time | 161 | 46 | 1 | `actix-http/src/h1/dispatcher_tests.rs` |
| serialization | 12 | 8 | 0 | `actix-web/src/types/json.rs` |
| regex | 33 | 8 | 0 | `scripts/bump` |
| events | 147 | 64 | 1 | `actix-http/src/h1/dispatcher.rs` |
| tests | 3380 | 181 | 27 | `actix-router/src/resource.rs` |
| docs | 11085 | 241 | 83 | `actix-router/src/resource.rs` |
| debt | 211 | 78 | 2 | `scripts/bump` |
| mutation | 8712 | 262 | 68 | `actix-files/src/lib.rs` |
| dead_code | 455 | 96 | 2 | `actix-files/src/lib.rs` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 14 | 7 | 0 | `actix-http/src/header/shared/quality.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0616**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `actix-http/tests/test_server.rs` (Hits: 18)
- `actix-files/src/lib.rs` (Hits: 14)
- `scripts/bump` (Hits: 12)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`actix-http/src/lib.rs`) — 108 inbound connections
2. **mod.rs** (`actix-http/src/header/mod.rs`) — 89 inbound connections
3. **error.rs** (`actix-http/src/error.rs`) — 85 inbound connections
4. **app.rs** (`actix-web/src/app.rs`) — 75 inbound connections
5. **response.rs** (`actix-web/src/response/response.rs`) — 73 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **mod.rs** (`actix-http/src/header/mod.rs`) — 122 outbound dependencies
2. **connector.rs** (`awc/src/client/connector.rs`) — 71 outbound dependencies
3. **mod.rs** (`actix-web/src/http/header/mod.rs`) — 61 outbound dependencies
4. **service.rs** (`actix-http/src/h2/service.rs`) — 53 outbound dependencies
5. **resource.rs** (`actix-web/src/resource.rs`) — 53 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `set_headers` **(Many-Argument Workhorses)** (@ `actix-http/src/h1/decoder.rs`) -> Impact: **85.2** | LOC: 139
- `encode_headers` **(Many-Argument Workhorses)** (@ `actix-http/src/h1/encoder.rs`) -> Impact: **74.9** | LOC: 175
- `poll` **(Many-Argument Workhorses)** (@ `actix-multipart/src/multipart.rs`) -> Impact: **74.8** | LOC: 135
- `poll` **(Many-Argument Workhorses)** (@ `actix-http/src/h1/dispatcher.rs`) -> Impact: **73.4** | LOC: 187
- `into_response` **(Many-Argument Workhorses)** (@ `actix-files/src/named.rs`) -> Impact: **71.7** | LOC: 153
  * *Intent:* /// Creates an `HttpResponse` with file as a streaming body.
- `poll_response` **(Many-Argument Workhorses)** (@ `actix-http/src/h1/dispatcher.rs`) -> Impact: **71.0** | LOC: 208
- `send_request` **(Many-Argument Workhorses)** (@ `awc/src/client/h1proto.rs`) -> Impact: **59.0** | LOC: 140
- `connect` **(Defensive Guards)** (@ `awc/src/ws.rs`) -> Impact: **56.6** | LOC: 171
  * *Intent:* /// Complete request construction and connect to a WebSocket server.
- `read_stream` **(Many-Argument Workhorses)** (@ `actix-multipart/src/field.rs`) -> Impact: **53.9** | LOC: 73
  * *Intent:* /// Reads content chunk of body part with unknown length. /// /// The `Content-Length` header for body part is not necessary.
- `call` **(Many-Argument Workhorses)** (@ `actix-files/src/service.rs`) -> Impact: **53.6** | LOC: 102

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `actix-web/src` | 23 | 3903.82 | 14.54% | 7.66% |
| `actix-http/src/h1` | 14 | 2262.8 | 17.83% | 13.41% |
| `actix-http/src` | 14 | 1211.84 | 9.5% | 9.38% |
| `actix-files/src` | 10 | 1142.74 | 16.88% | 9.37% |
| `actix-web/src/middleware` | 11 | 1047.38 | 13.35% | 18.61% |
| `actix-web/src/http/header` | 27 | 1043.44 | 2.77% | 11.87% |
| `awc/src/client` | 8 | 1033.76 | 19.02% | 18.13% |
| `actix-router/src` | 10 | 1028.08 | 7.72% | 25.0% |
| `actix-web/src/types` | 10 | 968.14 | 18.57% | 14.96% |
| `awc/src` | 10 | 929.34 | 7.14% | 6.83% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `actix-http/src/header/into_value.rs` -> **100.0%** Exposure
- `actix-web/src/error/response_error.rs` -> **100.0%** Exposure
- `actix-http/src/header/as_name.rs` -> **99.9996%** Exposure
- `actix-web/src/http/header/macros.rs` -> **99.9985%** Exposure
- `actix-router/src/resource_path.rs` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scripts/bump` -> **100.0%** Exposure
- `scripts/unreleased` -> **100.0%** Exposure
- `actix-http/src/notify_on_drop.rs` -> **99.8341%** Exposure
- `actix-http/src/responses/head.rs` -> **99.6642%** Exposure
- `actix-router/src/path.rs` -> **99.4006%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `actix-files/src/lib.rs` -> **47** Orphaned Functions | **0** Duplicates
- `actix-web/tests/test_server.rs` -> **31** Orphaned Functions | **0** Duplicates
- `actix-http/tests/test_server.rs` -> **29** Orphaned Functions | **0** Duplicates
- `awc/tests/test_client.rs` -> **25** Orphaned Functions | **0** Duplicates
- `actix-http/tests/test_rustls.rs` -> **19** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `5091` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `actix-web/src/introspection.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.985)
- **Top Global Matches:** file_cluster_5: 8.985, file_cluster_0: 9.011, file_cluster_12: 9.11
- **Magnitude:** 585.3 | **LOC:** 1338 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **10**; blast radius 4.762; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.2%), Guard Balance (formerly Safety Score) (53.7%)
- **Documentation Coverage:** 84.2105% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `has_conflicting_methods` **(Many-Argument Workhorses)** (Impact: 44.0)
  * `shadowed_route_context` **(Compute Cores)** (Impact: 28.7)
  * `shadowed_scope_context` **(Compute Cores)** (Impact: 22.3)
  * `merge_guard_detail_reports` **(Defensive Guards)** (Impact: 20.9)
  * `guard_possible_methods` **(Defensive Guards)** (Impact: 19.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 54`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 75`, Test Assertions `test: 39`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.762
  * `Betweenness (structural):` 0.058584 | `Closeness (structural):` 0.249921
  * `Imports (Out-Degree: 3):` crate::dev::ResourceDef, crate::guard::Guard, crate::guard::GuardDetail, crate::http::Method, self::*, serde::Serialize, std::collections::BTreeMap, std::collections::BTreeSet...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `actix-web/src/server.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.968)
- **Top Global Matches:** file_cluster_5: 6.968, file_cluster_12: 8.563, file_cluster_0: 9.762
- **Magnitude:** 524.64 | **LOC:** 1305 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **36**; blast radius 1.784; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.7%), Guard Balance (formerly Safety Score) (53.9%)
- **Documentation Coverage:** 5.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listen_openssl_inner` **(Defensive Guards)** (Impact: 17.3)
  * `listen_rustls_0_20_inner` **(Defensive Guards)** (Impact: 17.1)
  * `listen_rustls_0_21_inner` **(Defensive Guards)** (Impact: 17.1)
  * `listen_rustls_0_22_inner` **(Defensive Guards)** (Impact: 17.1)
  * `listen_rustls_0_23_inner` **(Defensive Guards)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 66`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 330`, Locks & Synchronization `sync_locks: 21`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.784
  * `Betweenness (structural):` 0.001583 | `Closeness (structural):` 0.145294
  * `Imports (Out-Degree: 10):` actix_http::Extensions, actix_http::HttpService, actix_http::KeepAlive, actix_http::Protocol, actix_http::Request, actix_http::Response, actix_http::TlsAcceptorConfig, actix_http::body::MessageBody...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `actix-http/src/h1/dispatcher.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.97)
- **Top Global Matches:** file_cluster_6: 7.97, file_cluster_4: 9.61, file_cluster_0: 16.402
- **Magnitude:** 518.7 | **LOC:** 1319 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **48**; blast radius 1.624; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.6%), Concurrency Surface (formerly Concurrency) (28.7%)
- **Documentation Coverage:** 73.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll` **(Many-Argument Workhorses)** (Impact: 73.4)
  * `poll_response` **(Many-Argument Workhorses)** (Impact: 71.0)
  * `poll_request` **(Many-Argument Workhorses)** (Impact: 49.0)
    * *Intent:* /// Process one incoming request. /// /// Returns true if any meaningful work was done.
  * `read_available` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* /// Returns true when I/O stream can be disconnected after write to it. /// /// It covers these cond...
  * `handle_request` **(Many-Argument Workhorses)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 37 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 210`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 50`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 19`, Test Assertions `test: 6`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.624
  * `Betweenness (structural):` 0.000387 | `Closeness (structural):` 0.19978
  * `Imports (Out-Degree: 16):` actix_codec::Framed, actix_codec::FramedParts, actix_rt::time::sleep_until, actix_service::Service, bitflags::bitflags, bytes::Buf, bytes::BytesMut, crate::Error...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `actix-http/src/h1/decoder.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.83)
- **Top Global Matches:** file_cluster_5: 7.83, file_cluster_12: 9.728, file_cluster_7: 10.057
- **Magnitude:** 421.0 | **LOC:** 1186 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **26**; blast radius 2.338; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (68.8%), Connectivity (formerly Api Exposure) (56.2%), Mutation Surface (formerly State Flux) (50.6%), Concurrency Surface (formerly Concurrency) (17.0%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_headers` **(Many-Argument Workhorses)** (Impact: 85.2)
  * `decode` **(Compute Cores)** (Impact: 28.2)
  * `decode` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `decode` **(Compute Cores)** (Impact: 26.4)
  * `record` **(Stateful Encapsulated Methods)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 338`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 27`, Test Assertions `test: 110`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.338
  * `Betweenness (structural):` 0.001109 | `Closeness (structural):` 0.196072
  * `Imports (Out-Degree: 9):` actix_codec::Decoder, bytes::Bytes, bytes::BytesMut, crate::ConnectionType, crate::HttpMessage, crate::Request, crate::ResponseHead, crate::error::ParseError...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `actix-router/src/resource.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.266)
- **Top Global Matches:** file_cluster_5: 7.266, file_cluster_12: 7.575, file_cluster_0: 9.735
- **Magnitude:** 409.86 | **LOC:** 1781 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **18**; blast radius 6.594; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.3%), Connectivity (formerly Api Exposure) (62.1%), Guard Balance (formerly Safety Score) (39.1%), Complexity Load (formerly Cognitive Load) (8.4%)
- **Documentation Coverage:** 64.8148% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 37.5)
    * *Intent:* /// Parse `pattern` using `is_prefix` and `force_dynamic` flags. /// /// Parameters: /// - `is_prefi...
  * `capture_match_info_fn` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* /// /// let resource = ResourceDef::prefix("/user/{id}"); /// /// // path matches; segment values ar...
  * `static_match` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* /// Returns true if `prefix` acts as a proper prefix (i.e., separated by a slash) in `path`.
  * `pattern_iter` **(Generic / Templated Code)** (Impact: 12.3)
    * *Intent:* /// /// # Examples /// ``` /// # use actix_router::ResourceDef; /// let mut resource = ResourceDef::...
  * `construct` **(Many-Argument Workhorses)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 24 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 319`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 541`, Test Assertions `test: 275`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.594
  * `Betweenness (structural):` 0.005416 | `Closeness (structural):` 0.254473
  * `Imports (Out-Degree: 4):` crate::IntoPatterns, crate::Path, crate::Patterns, crate::Resource, crate::ResourcePath, crate::path::PathItem, crate::regex_set::Regex, crate::regex_set::RegexSet...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `actix-web/src/scope.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.831)
- **Top Global Matches:** file_cluster_5: 6.831, file_cluster_12: 9.088, file_cluster_7: 9.916
- **Magnitude:** 398.66 | **LOC:** 1257 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **53**; blast radius 1.884; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (65.1%), Guard Balance (formerly Safety Score) (52.8%), Complexity Load (formerly Cognitive Load) (34.2%)
- **Documentation Coverage:** 77.0115% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `register` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `new_service` **(Callbacks & Closures)** (Impact: 6.9)
  * `call` **(Callbacks & Closures)** (Impact: 6.2)
  * `configure` **(Generic / Templated Code)** (Impact: 4.5)
    * *Intent:* /// cfg.service(web::resource("/test") /// .route(web::get().to(|| HttpResponse::Ok())) /// .route(w...
  * `dynamic_scopes` **(Callbacks & Closures)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 170
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 336`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 26`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 135`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 174`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.884
  * `Betweenness (structural):` 0.001742 | `Closeness (structural):` 0.187195
  * `Imports (Out-Degree: 25):` actix_http::Extensions, actix_http::body::MessageBody, actix_router::ResourceDef, actix_router::Router, actix_service::IntoServiceFactory, actix_service::Service, actix_service::ServiceFactory, actix_service::ServiceFactoryExt...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `actix-multipart/src/multipart.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.756)
- **Top Global Matches:** file_cluster_5: 9.756, file_cluster_12: 10.578, file_cluster_4: 10.75
- **Magnitude:** 365.7 | **LOC:** 884 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **39**; blast radius 1.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.6%), Mutation Surface (formerly State Flux) (52.3%)
- **Documentation Coverage:** 72.3404% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll` **(Many-Argument Workhorses)** (Impact: 74.8)
  * `skip_until_boundary` **(Compute Cores)** (Impact: 31.5)
  * `read_boundary` **(Compute Cores)** (Impact: 19.5)
    * *Intent:* /// /// Reads "in-between" and "final" boundaries. E.g. for boundary = "foo": /// /// ```plain /// -...
  * `read_field_headers` **(Compute Cores)** (Impact: 15.8)
  * `poll_next` **(Defensive Guards)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 15 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, Process Exit, Eval & Shell Execution `high_risk_execution: 21`, State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 51`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 37`, Test Assertions `test: 21`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.448
  * `Betweenness (structural):` 0.002361 | `Closeness (structural):` 0.026868
  * `Imports (Out-Degree: 21):` actix_http::h1, actix_web::FromRequest, actix_web::HttpRequest, actix_web::dev, actix_web::error::ParseError, actix_web::error::PayloadError, actix_web::http::header, actix_web::http::header::ContentDisposition...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `actix-multipart/src/form/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.934)
- **Top Global Matches:** file_cluster_0: 7.934, file_cluster_5: 7.975, file_cluster_12: 9.902
- **Magnitude:** 358.52 | **LOC:** 926 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **42**; blast radius 4.084; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (87.2%), Guard Balance (formerly Safety Score) (49.9%), Complexity Load (formerly Cognitive Load) (35.6%)
- **Documentation Coverage:** 70.1754% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_request` **(Compute Cores)** (Impact: 18.5)
  * `try_consume_limits` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* /// This function should be called within a [`FieldReader`] when reading each chunk of a field /// t...
  * `handle_field` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `handle_field` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `read_field` **(Generic / Templated Code)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 126
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 260`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 86`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 67`, Test Assertions `test: 35`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.084
  * `Betweenness (structural):` 0.006218 | `Closeness (structural):` 0.03599
  * `Imports (Out-Degree: 25):` bytes, json, tempfile, text, actix_http::encoding::Decoder, actix_multipart_derive::MultipartForm, actix_multipart_rfc7578::client::multipart, actix_test::TestServer...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `actix-web/src/request.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.742)
- **Top Global Matches:** file_cluster_5: 6.742, file_cluster_12: 8.457, file_cluster_0: 10.204
- **Magnitude:** 355.8 | **LOC:** 1249 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **50** in-repo importer(s); it depends on **49**; blast radius 6.579; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (93.2%), Connectivity (formerly Api Exposure) (59.6%), Guard Balance (formerly Safety Score) (47.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.3%)
- **Documentation Coverage:** 56.7164% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fmt` **(Compute Cores)** (Impact: 20.7)
  * `cookies` **(Generic / Templated Code)** (Impact: 9.5)
    * *Intent:* /// Load request cookies. /// /// Any cookie that cannot be parsed is omitted from the result. /// T...
  * `cookie` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* /// Return request cookie.
  * `test_data` **(Annotated & Test Methods)** (Impact: 6.6)
  * `drop` **(Defensive Guards)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Api Near Db Sink:* 1 instances
* *Async & Concurrency (weighted view):* 51
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 22`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 221`, Test Assertions `test: 84`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.579
  * `Betweenness (structural):` 0.016816 | `Closeness (structural):` 0.212029
  * `Imports (Out-Degree: 29):` actix_http::Message, actix_http::RequestHead, actix_http::header::COOKIE, actix_router::Path, actix_router::Url, actix_utils::future::Ready, actix_utils::future::ok, bytes::Bytes...
  * `Imported By (In-Degree: 50):` (Excluded from Brief to save tokens)

### `actix-http/src/service.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.024)
- **Top Global Matches:** file_cluster_5: 7.024, file_cluster_0: 8.817, file_cluster_12: 10.031
- **Magnitude:** 348.62 | **LOC:** 1130 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **51**; blast radius 5.277; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.0%), Guard Balance (formerly Safety Score) (54.3%), Connectivity (formerly Api Exposure) (52.0%), Mutation Surface (formerly State Flux) (47.3%)
- **Documentation Coverage:** 29.6296% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rustls_with_config` **(Defensive Guards)** (Impact: 16.4)
    * *Intent:* /// Create Rustls v0.20 based service with custom TLS acceptor configuration.
  * `rustls_021_with_config` **(Defensive Guards)** (Impact: 16.4)
    * *Intent:* /// Create Rustls v0.21 based service with custom TLS acceptor configuration.
  * `rustls_0_22_with_config` **(Defensive Guards)** (Impact: 16.4)
    * *Intent:* /// Create Rustls v0.22 based service with custom TLS acceptor configuration.
  * `rustls_0_23_with_config` **(Defensive Guards)** (Impact: 16.4)
    * *Intent:* /// Create Rustls v0.23 based service with custom TLS acceptor configuration.
  * `openssl_with_config` **(Defensive Guards)** (Impact: 16.1)
    * *Intent:* /// Create OpenSSL based service with custom TLS acceptor configuration.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 4 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 78
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 45`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 53`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 64`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.277
  * `Betweenness (structural):` 0.00451 | `Closeness (structural):` 0.264889
  * `Imports (Out-Degree: 11):` actix_codec::AsyncRead, actix_codec::AsyncWrite, actix_codec::Framed, actix_rt::net::TcpStream, actix_service::IntoServiceFactory, actix_service::Service, actix_service::ServiceFactory, actix_service::ServiceFactoryExt...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `actix-web/src/service.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.573)
- **Top Global Matches:** file_cluster_5: 7.573, file_cluster_0: 8.896, file_cluster_12: 9.608
- **Magnitude:** 327.46 | **LOC:** 926 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **53**; blast radius 11.527; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (89.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.1%), Guard Balance (formerly Safety Score) (49.5%)
- **Documentation Coverage:** 33.9744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fmt` **(Compute Cores)** (Impact: 16.6)
  * `register` **(Defensive Guards)** (Impact: 13.1)
  * `app_data` **(Generic / Templated Code)** (Impact: 4.7)
    * *Intent:* /// Counterpart to [`HttpRequest::app_data`].
  * `fmt` **(Defensive Guards)** (Impact: 4.2)
  * `from_parts` **(State Mutators)** (Impact: 3.9)
    * *Intent:* /// Construct request from parts.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 79`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 123`, Test Assertions `test: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.527
  * `Betweenness (structural):` 0.022111 | `Closeness (structural):` 0.218609
  * `Imports (Out-Degree: 33):` actix_http::BoxedPayloadStream, actix_http::Extensions, actix_http::HttpMessage, actix_http::Method, actix_http::Payload, actix_http::RequestHead, actix_http::Response, actix_http::ResponseHead...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `awc/src/client/connector.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.489)
- **Top Global Matches:** file_cluster_0: 7.489, file_cluster_5: 9.783, file_cluster_12: 10.131
- **Magnitude:** 323.9 | **LOC:** 1154 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **71**; blast radius 2.022; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (87.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (52.6%), Guard Balance (formerly Safety Score) (51.5%)
- **Documentation Coverage:** 37.6812% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finish` **(Compute Cores)** (Impact: 41.8)
    * *Intent:* /// Finish configuration process and create connector service. /// /// The `Connector` builder alway...
  * `poll` **(Generic / Templated Code)** (Impact: 9.8)
  * `poll_ready` **(Generic / Templated Code)** (Impact: 7.3)
  * `build_tls` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* /// Build TLS connector with Rustls v0.23, based on supplied ALPN protocols. /// /// Note that if ot...
  * `build_tls` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* /// Build TLS connector with Rustls v0.22, based on supplied ALPN protocols.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 25`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 110`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.022
  * `Betweenness (structural):` 0.003349 | `Closeness (structural):` 0.179425
  * `Imports (Out-Degree: 12):` actix_http::HttpService, actix_http::Protocol, actix_http::Request, actix_http::Response, actix_http::Version, actix_http_test::test_server, actix_rt::net::ActixStream, actix_rt::net::TcpStream...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `actix-http/src/h1/encoder.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.123)
- **Top Global Matches:** file_cluster_12: 7.123, file_cluster_5: 8.465, file_cluster_15: 8.961
- **Magnitude:** 307.28 | **LOC:** 688 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **31**; blast radius 13.344; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.6%), Concurrency Surface (formerly Concurrency) (50.1%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode_headers` **(Many-Argument Workhorses)** (Impact: 74.9)
  * `encode` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* /// Encode message.
  * `encode` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* /// Encode message. Return `EOF` state of encoder
  * `write_camel_case` **(Defensive Guards)** (Impact: 11.5)
    * *Intent:* /// # Safety /// Callers must ensure that the given `len` matches the given `value` length and that ...
  * `encode_eof` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* /// Encode eof. Return `EOF` state of encoder
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 19`, Test Assertions `test: 25`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.344
  * `Betweenness (structural):` 0.031769 | `Closeness (structural):` 0.287731
  * `Imports (Out-Degree: 11):` bytes::BufMut, bytes::Bytes, bytes::BytesMut, crate::ConnectionType, crate::RequestHead, crate::RequestHeadType, crate::Response, crate::ServiceConfig...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `actix-http/src/header/map.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.012)
- **Top Global Matches:** file_cluster_5: 7.012, file_cluster_12: 9.145, file_cluster_0: 9.377
- **Magnitude:** 305.92 | **LOC:** 1206 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **15**; blast radius 12.548; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Connectivity (formerly Api Exposure) (55.9%), Guard Balance (formerly Safety Score) (46.0%), Debt Markers (formerly Tech Debt) (39.3%)
- **Documentation Coverage:** 50.5263% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `next` **(Defensive Guards)** (Impact: 8.1)
  * `next` **(Defensive Guards)** (Impact: 6.8)
  * `next` **(Defensive Guards)** (Impact: 6.7)
  * `get_value` **(Generic / Templated Code)** (Impact: 5.5)
  * `get_mut` **(Generic / Templated Code)** (Impact: 5.5)
    * *Intent:* /// # use actix_http::header::{self, HeaderMap, HeaderValue}; /// let mut map = HeaderMap::new(); //...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 77`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 458`, Test Assertions `test: 88`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.548
  * `Betweenness (structural):` 0.000537 | `Closeness (structural):` 0.324731
  * `Imports (Out-Degree: 1):` foldhash::HashMap, foldhash::HashMapExt, http::header, http::header::HeaderName, http::header::HeaderValue, self::*, smallvec::SmallVec, smallvec::smallvec...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `actix-web/src/middleware/logger.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.222)
- **Top Global Matches:** file_cluster_5: 6.222, file_cluster_12: 8.052, file_cluster_0: 9.275
- **Magnitude:** 302.56 | **LOC:** 1031 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **40**; blast radius 1.811; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (57.6%), Guard Balance (formerly Safety Score) (53.3%), Connectivity (formerly Api Exposure) (52.1%)
- **Documentation Coverage:** 32.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render_request` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `new` **(Compute Cores)** (Impact: 16.7)
    * *Intent:* /// Create a `Format` from a format string. /// /// Returns `None` if the format string syntax is in...
  * `poll` **(Defensive Guards)** (Impact: 12.7)
  * `call` **(Compute Cores)** (Impact: 10.4)
  * `render` **(Many-Argument Workhorses)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 132`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.811
  * `Betweenness (structural):` 0.001451 | `Closeness (structural):` 0.16625
  * `Imports (Out-Degree: 11):` actix_service::IntoService, actix_service::Service, actix_service::Transform, actix_utils::future::Ready, actix_utils::future::ok, actix_utils::future::ready, bytes::Bytes, crate::Error...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `actix-files/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.513)
- **Top Global Matches:** file_cluster_7: 7.513, file_cluster_5: 9.057, file_cluster_14: 10.08
- **Magnitude:** 294.6 | **LOC:** 1104 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **51**; blast radius 0.992; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (93.7%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (48.0%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_redirect_to_slash_directory` **(Annotated & Test Methods)** (Impact: 3.8)
  * `test_percent_encoding_2` **(Annotated & Test Methods)** (Impact: 3.2)
  * `test_named_file_empty_range_headers` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_named_file_content_length_headers` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_named_file_default_service` **(Annotated & Test Methods)** (Impact: 2.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 425`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 104`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 172`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 17`, Test Assertions `test: 110`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.992
  * `Betweenness (structural):` 0.001045 | `Closeness (structural):` 0.009254
  * `Imports (Out-Degree: 30):` chunked, directory, encoding, error, files, named, path_buf, range...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `actix-http/tests/test_server.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.271)
- **Top Global Matches:** file_cluster_7: 8.271, file_cluster_5: 9.168, file_cluster_14: 10.488
- **Magnitude:** 286.34 | **LOC:** 1024 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **39**; blast radius 0.765; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (29.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.2%)
- **Documentation Coverage:** 96.7742% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `h2_flow_control_window_sizes` **(Callbacks & Closures)** (Impact: 9.2)
  * `content_length_truncated` **(Annotated & Test Methods)** (Impact: 7.7)
  * `chunked_payload` **(Callbacks & Closures)** (Impact: 7.0)
  * `slow_request_408` **(Annotated & Test Methods)** (Impact: 6.8)
  * `not_modified_spec_h1` **(Annotated & Test Methods)** (Impact: 6.0)
    * *Intent:* /// Tests compliance with 304 Not Modified spec in RFC 7232 §4.1. /// https://datatracker.ietf.org/d...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 157
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 433`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 99`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 18`, Async & Concurrency `concurrency: 152`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Test Assertions `test: 76`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.765
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` actix_http::Error, actix_http::HttpService, actix_http::KeepAlive, actix_http::Request, actix_http::Response, actix_http::StatusCode, actix_http::Version, actix_http::body...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `actix-web-actors/src/ws.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.968)
- **Top Global Matches:** file_cluster_5: 6.968, file_cluster_0: 8.171, file_cluster_12: 9.034
- **Magnitude:** 275.94 | **LOC:** 1053 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **50**; blast radius 1.063; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.8%), Concurrency Surface (formerly Concurrency) (63.6%), Guard Balance (formerly Safety Score) (49.2%)
- **Documentation Coverage:** 34.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handshake_with_protocols` **(Defensive Guards)** (Impact: 29.9)
    * *Intent:* /// Prepare WebSocket handshake response. /// /// This function returns handshake `HttpResponse`, re...
  * `poll_next` **(Compute Cores)** (Impact: 23.0)
  * `poll_next` **(Defensive Guards)** (Impact: 22.0)
  * `test_handshake` **(I/O & Config Routines)** (Impact: 9.0)
  * `start_with_protocols` **(Generic / Templated Code)** (Impact: 5.3)
    * *Intent:* /// Do WebSocket handshake and start ws actor. /// /// `protocols` is a sequence of known protocols.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 198`, Test Assertions `test: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.063
  * `Betweenness (structural):` 0.000943 | `Closeness (structural):` 0.005141
  * `Imports (Out-Degree: 14):` actix::Actor, actix::ActorContext, actix::ActorState, actix::Addr, actix::AsyncContext, actix::Handler, actix::Message, actix::SpawnHandle...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `actix-web/src/resource.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.451)
- **Top Global Matches:** file_cluster_0: 7.451, file_cluster_5: 9.006, file_cluster_12: 9.473
- **Magnitude:** 265.9 | **LOC:** 926 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **53**; blast radius 5.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Connectivity (formerly Api Exposure) (58.0%), Guard Balance (formerly Safety Score) (48.2%), Mutation Surface (formerly State Flux) (48.0%)
- **Documentation Coverage:** 62.2642% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `register` **(Defensive Guards)** (Impact: 29.1)
  * `new_service` **(Generic / Templated Code)** (Impact: 6.0)
  * `new` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* /// Constructs new resource that matches a `path` pattern.
  * `call` **(Compute Cores)** (Impact: 5.6)
  * `can_be_returned_from_fn` **(Callbacks & Closures)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 81
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 188`, Test Assertions `test: 28`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.742
  * `Betweenness (structural):` 0.014054 | `Closeness (structural):` 0.207179
  * `Imports (Out-Degree: 26):` actix_http::Extensions, actix_http::body::MessageBody, actix_router::IntoPatterns, actix_router::Patterns, actix_rt::time::sleep, actix_service::IntoServiceFactory, actix_service::Service, actix_service::ServiceFactory...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `actix-web/src/http/header/content_disposition.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.008)
- **Top Global Matches:** file_cluster_5: 7.008, file_cluster_12: 8.476, file_cluster_7: 9.206
- **Magnitude:** 260.98 | **LOC:** 1013 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 1.629; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (63.0%), Guard Balance (formerly Safety Score) (54.7%), Mutation Surface (formerly State Flux) (44.7%), Dead Code Surface (formerly Dead Code) (7.4%)
- **Documentation Coverage:** 48.8636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_raw` **(Compute Cores)** (Impact: 43.9)
    * *Intent:* /// Parse a raw Content-Disposition header value.
  * `from` **(Compute Cores)** (Impact: 10.4)
  * `fmt` **(Many-Argument Workhorses)** (Impact: 6.6)
  * `as_unknown` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* /// Returns the value of the unrecognized regular parameter if it is /// [`Unknown`](DispositionPara...
  * `as_unknown_ext` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* /// Returns the value of the unrecognized extended parameter if it is /// [`Unknown`](DispositionPar...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 194`, Test Assertions `test: 61`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.629
  * `Betweenness (structural):` 5.3e-05 | `Closeness (structural):` 0.162974
  * `Imports (Out-Degree: 4):` crate::http::header, crate::http::header::Charset, crate::http::header::ExtendedValue, crate::http::header::HeaderValue, once_cell::sync::Lazy, regex::Regex, regex_lite::Regex, self::ContentDisposition...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `awc/src/middleware/redirect.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.596)
- **Top Global Matches:** file_cluster_5: 7.596, file_cluster_12: 8.99, file_cluster_7: 9.298
- **Magnitude:** 260.78 | **LOC:** 681 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **31**; blast radius 1.666; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.9%), Connectivity (formerly Api Exposure) (54.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `build_next_uri` **(Compute Cores)** (Impact: 15.9)
  * `test_redirect_cross_origin_headers` **(I/O & Config Routines)** (Impact: 12.2)
  * `test` **(Compute Cores)** (Impact: 9.1)
  * `call` **(Compute Cores)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 49`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.666
  * `Betweenness (structural):` 0.016698 | `Closeness (structural):` 0.121917
  * `Imports (Out-Degree: 18):` actix_http::Method, actix_http::RequestHead, actix_http::RequestHeadType, actix_http::StatusCode, actix_http::Uri, actix_http::header, actix_service::Service, actix_web::App...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `actix-files/src/named.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.995)
- **Top Global Matches:** file_cluster_0: 7.995, file_cluster_15: 8.813, file_cluster_13: 8.843
- **Magnitude:** 247.96 | **LOC:** 739 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **44**; blast radius 1.218; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (48.3%), Guard Balance (formerly Safety Score) (46.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.4%)
- **Documentation Coverage:** 25.4237% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `into_response` **(Many-Argument Workhorses)** (Impact: 71.7)
    * *Intent:* /// Creates an `HttpResponse` with file as a streaming body.
  * `get_content_type_and_disposition` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `none_match` **(Defensive Guards)** (Impact: 9.6)
    * *Intent:* /// Returns true if `req` doesn't have an `If-None-Match` header matching `req`.
  * `etag` **(Stateful Encapsulated Methods)** (Impact: 9.5)
    * *Intent:* /// Creates an `ETag` in a format is similar to Apache's.
  * `any_match` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* /// Returns true if `req` has no `If-Match` header or one which matches `etag`.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 132`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.218
  * `Betweenness (structural):` 0.00087 | `Closeness (structural):` 0.017352
  * `Imports (Out-Degree: 21):` actix_web::Error, actix_web::HttpMessage, actix_web::HttpRequest, actix_web::HttpResponse, actix_web::Responder, actix_web::body, actix_web::body::BoxBody, actix_web::body::SizedStream...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `actix-web/tests/test_server.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.343)
- **Top Global Matches:** file_cluster_5: 8.343, file_cluster_7: 8.534, file_cluster_12: 10.02
- **Magnitude:** 246.62 | **LOC:** 909 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **37**; blast radius 0.765; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (32.9%), Dead Code Surface (formerly Dead Code) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_server_cookies` **(Annotated & Test Methods)** (Impact: 7.8)
  * `poll_next` **(Generic / Templated Code)** (Impact: 5.8)
  * `test_data_drop` **(Annotated & Test Methods)** (Impact: 5.4)
    * *Intent:* // allow deprecated App::data
  * `openssl_config` **(Callbacks & Closures)** (Impact: 4.3)
  * `body_gzip_large` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* // .request(actix_web::http::Method::GET, srv.url("/raw")) // .no_decompress() // .append_header((AC...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 314`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 4`, Commented-Out Code `dead_code: 7`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 139`, Imports & Includes `import: 13`
* *Defense:* Test Assertions `test: 71`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.765
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` utils, actix_web::App, actix_web::Error, actix_web::HttpResponse, actix_web::cookie::Cookie, actix_web::http, actix_web::http::StatusCode, actix_web::http::header...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `actix-web/src/types/json.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.469)
- **Top Global Matches:** file_cluster_5: 6.469, file_cluster_12: 8.493, file_cluster_0: 9.159
- **Magnitude:** 225.46 | **LOC:** 771 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **37**; blast radius 1.412; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (59.8%), Guard Balance (formerly Safety Score) (49.6%), Complexity Load (formerly Cognitive Load) (22.6%)
- **Documentation Coverage:** 66.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 16.6)
    * *Intent:* /// Create a new future to decode a JSON request payload.
  * `poll` **(Generic / Templated Code)** (Impact: 15.4)
  * `limit` **(Compute Cores)** (Impact: 8.3)
    * *Intent:* /// Set maximum accepted payload size. The default limit is 2MB.
  * `poll` **(Generic / Templated Code)** (Impact: 8.2)
  * `respond_to` **(State Mutators)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Async & Concurrency (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 42`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 106`, Test Assertions `test: 21`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.412
  * `Betweenness (structural):` 0.000768 | `Closeness (structural):` 0.155511
  * `Imports (Out-Degree: 19):` actix_http::Payload, bytes::Bytes, bytes::BytesMut, crate::HttpMessage, crate::HttpResponse, crate::Responder, crate::body, crate::body::EitherBody...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `awc/src/request.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.308)
- **Top Global Matches:** file_cluster_5: 6.308, file_cluster_12: 8.175, file_cluster_0: 9.181
- **Magnitude:** 220.34 | **LOC:** 647 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **33**; blast radius 1.97; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.2%), Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%)
- **Documentation Coverage:** 21.0526% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prep_for_sending` **(Compute Cores)** (Impact: 21.0)
    * *Intent:* // allow unused mut when cookies feature is disabled
  * `fmt` **(Generic / Templated Code)** (Impact: 9.3)
  * `query` **(Generic / Templated Code)** (Impact: 7.7)
    * *Intent:* /// Sets the query part of the request
  * `test_basics` **(Annotated & Test Methods)** (Impact: 6.8)
  * `insert_header_if_none` **(Generic / Templated Code)** (Impact: 5.8)
    * *Intent:* /// Insert a header only if it is not yet set.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 88`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.97
  * `Betweenness (structural):` 0.00406 | `Closeness (structural):` 0.180618
  * `Imports (Out-Degree: 14):` actix_http::ConnectionType, actix_http::Method, actix_http::RequestHead, actix_http::Uri, actix_http::Version, actix_http::body::MessageBody, actix_http::error::HttpError, actix_http::header...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `actix-web/src/types/payload.rs` (RUST) | Magnitude: 211.78 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 384), Structural Keywords (return/def/void/export) (structural_boundaries: 176), Documentation Blocks (doc: 131), Variable Declarations (core_var_decl: 69)
- `actix-test/src/lib.rs` (RUST) | Magnitude: 198.32 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 493), Structural Keywords (return/def/void/export) (structural_boundaries: 162), Documentation Blocks (doc: 126), Calls & Signatures With Arguments (args: 92)
- `actix-multipart/src/form/mod.rs` (RUST) | Magnitude: 358.52 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 627), Structural Keywords (return/def/void/export) (structural_boundaries: 260), Generics & Type Parameters (generics: 140), Variable Declarations (core_var_decl: 87)
- `actix-http/src/lib.rs` (RUST) | Magnitude: 18.64 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 34), Documentation Blocks (doc: 29), Space Indentation (indent_spaces: 26), Public / Exported Surface (api: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `actix-http/examples/echo2.rs` (RUST) | Magnitude: 11.1 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 3), Calls & Signatures With Arguments (args: 3)
- `actix-http/src/h1/dispatcher_tests.rs` (RUST) | Magnitude: 207.04 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 935), Structural Keywords (return/def/void/export) (structural_boundaries: 243), Variable Declarations (core_var_decl: 127), snake_case Names (design_snake_case: 113)
- `actix-http/examples/actix-web.rs` (RUST) | Magnitude: 7.5 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 4), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `actix-http/src/ws/frame.rs` (RUST) | Magnitude: 186.04 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 330), Structural Keywords (return/def/void/export) (structural_boundaries: 134), Variable Declarations (core_var_decl: 61), snake_case Names (design_snake_case: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `actix-web/src/test/mod.rs` (RUST) | Magnitude: 10.4 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Documentation Blocks (doc: 34), Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 8)
- `actix-web-codegen/tests/trybuild/routes-missing-args-fail.rs` (RUST) | Magnitude: 4.72 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Decorators, Annotations & Attributes (decorators: 3), Space Indentation (indent_spaces: 3)
- `actix-http/src/ws/proto.rs` (RUST) | Magnitude: 52.28 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 217), Documentation Blocks (doc: 54), Test Assertions (test: 45), Variable Declarations (core_var_decl: 37)
- `awc/examples/client.rs` (RUST) | Magnitude: 10.2 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `actix-files/src/encoding.rs` (RUST) | Magnitude: 15.24 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Documentation Blocks (doc: 9), Branches & Conditionals (branch: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/labeler.yml` (YAML) | Magnitude: 15.26 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Immutability (const/readonly/final) (immutability_locks: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `actix-http/src/body/mod.rs` (RUST) | Magnitude: 17.38 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 8), Documentation Blocks (doc: 3), Public / Exported Surface (api: 2)
- `actix-web/src/types/mod.rs` (RUST) | Magnitude: 16.4 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 9), Public / Exported Surface (api: 1), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `actix-router/benches/quoter.rs` (RUST) | Magnitude: 10.28 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 10), Closures & Lambdas (closures: 9)
- `actix-web-actors/tests/test_ws.rs` (RUST) | Magnitude: 61.9 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Async & Concurrency (concurrency: 36), Calls & Signatures With Arguments (args: 26)
- `actix-web/src/introspection.rs` (RUST) | Magnitude: 585.3 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 975), Structural Keywords (return/def/void/export) (structural_boundaries: 231), Branches & Conditionals (branch: 112), Variable Declarations (core_var_decl: 106)
- `actix-web/src/error/response_error.rs` (RUST) | Magnitude: 35.8 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Generics & Type Parameters (generics: 23), Branches & Conditionals (branch: 20)
- `actix-http/src/date.rs` (RUST) | Magnitude: 30.44 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `actix-web-codegen/tests/trybuild/route-custom-method.rs` (RUST) | Magnitude: 12.06 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11)
- `actix-web/src/http/header/accept.rs` (RUST) | Magnitude: 46.76 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Documentation Blocks (doc: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 19)
- `actix-http/examples/tls_rustls.rs` (RUST) | Magnitude: 10.92 | Delta: **0.163** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Documentation Blocks (doc: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `actix-web/src/introspection.rs` -> **Guillermo Céspedes Tabárez** (100.0% isolated ownership) | Magnitude: 585.3
- `actix-multipart/src/form/mod.rs` -> **fasilmveloor** (100.0% isolated ownership) | Magnitude: 358.52
- `actix-http/src/service.rs` -> **Yuki Okushi** (100.0% isolated ownership) | Magnitude: 348.62
- `actix-web/src/service.rs` -> **Yuki Okushi** (100.0% isolated ownership) | Magnitude: 327.46
- `actix-http/src/h1/encoder.rs` -> **Ali Mirghasemi** (100.0% isolated ownership) | Magnitude: 307.28

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `actix-web/src/introspection.rs` -> **Severity: 5.462** (Bridge: 0.0586 * Flux: 93.2317%)
- `actix-http/src/responses/head.rs` -> **Severity: 3.841** (Bridge: 0.0385 * Flux: 99.6642%)
- `actix-http/src/h1/encoder.rs` -> **Severity: 2.84** (Bridge: 0.0318 * Flux: 89.3959%)
- `actix-web/src/app.rs` -> **Severity: 1.339** (Bridge: 0.0198 * Flux: 67.7893%)
- `actix-web/src/guard/mod.rs` -> **Severity: 1.118** (Bridge: 0.0534 * Flux: 20.9396%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `actix-http/src/responses/response.rs` -> **Severity: 21.063** (Embedded: 0.3331 * Error Risk: 63.237%)
- `actix-http/src/body/utils.rs` -> **Severity: 20.925** (Embedded: 0.2645 * Error Risk: 79.1071%)
- `actix-http/src/error.rs` -> **Severity: 19.699** (Embedded: 0.3987 * Error Risk: 49.4057%)
- `actix-http/src/test.rs` -> **Severity: 16.965** (Embedded: 0.286 * Error Risk: 59.3192%)
- `actix-http/src/responses/head.rs` -> **Severity: 16.87** (Embedded: 0.2873 * Error Risk: 58.7185%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `actix-http/src/error.rs` -> **Severity: 4134.7** (Blast Radius: 41.347 * Doc Risk: 100.0%)
- `actix-http/src/body/message_body.rs` -> **Severity: 2251.726** (Blast Radius: 23.687 * Doc Risk: 95.0617%)
- `actix-http/src/body/boxed.rs` -> **Severity: 1669.129** (Blast Radius: 23.646 * Doc Risk: 70.5882%)
- `actix-http/src/header/as_name.rs` -> **Severity: 1363.8** (Blast Radius: 13.638 * Doc Risk: 100.0%)
- `actix-http/src/body/utils.rs` -> **Severity: 1044.5** (Blast Radius: 14.623 * Doc Risk: 71.4286%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 155 literal sites + 5 sites through wrappers = 160

- `find_item` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `actix-web/tests/introspection.rs`
- `find_external` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `actix-web/tests/introspection.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 21434 call pairs -- scoped 37.0%, unique 0.0%, ambiguous 18.8%, external 44.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 21395 | 37.1% | 0.0% | 18.8% | 44.1% |
| shell | 39 | 2.6% | 0.0% | 0.0% | 97.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 293 source files by call graph, 0 headers by include count, 97 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `actix-http/src/h1/decoder.rs` | 167 | 724 | 230 |
| `actix-http/src/header/map.rs` | 61 (+25 possible) | 100 | 84 |
| `actix-http/src/responses/response.rs` | 54 (+11 possible) | 138 | 71 |
| `actix-web/src/web.rs` | 37 (+12 possible) | 171 | 6 |
| `actix-web/src/server.rs` | 25 (+1 possible) | 30 | 65 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| futures_core | 72 | 94 | 0 |
| actix_service | 53 | 153 | 0 |
| actix_utils | 50 | 89 | 0 |
| futures_util | 38 | 55 | 0 |
| actix_rt | 35 | 69 | 0 |
| derive_more | 29 | 65 | 0 |
| pin_project_lite | 29 | 29 | 0 |
| actix_codec | 23 | 48 | 0 |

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
