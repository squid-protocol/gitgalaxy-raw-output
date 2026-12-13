# ARCHITECTURAL_BRIEF: mojo
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/mojolicious/mojo.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 328 analyzed artifact(s), 58472 LOC.
- **Load-bearing artifact:** `lib/Mojo/Base.pm` -- 260 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/Mojo/Util.pm` -- pulls in 28 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/Mojolicious/Guides/Rendering.pod` at magnitude 7463.29 (structural weight, not risk).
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
| Total Artifacts | 405 |
| Analyzed Artifacts (Scanned) | 328 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 77 |
| Total LOC | 58472 |
| Volatility Index | 0.009 |
| % Scanned of codebase = | 81.0% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3533 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3449 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1718 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 290 | 58167 | 88.4% |
| PLAINTEXT | 18 | 6 | 5.5% |
| JSON | 6 | 30 | 1.8% |
| CSS | 4 | 254 | 1.2% |
| JAVASCRIPT | 4 | 0 | 1.2% |
| YAML | 4 | 14 | 1.2% |
| MARKDOWN | 1 | 0 | 0.3% |
| HTML | 1 | 1 | 0.3% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 321 |
| unknown | unknown | 6 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 36%, Data / Markup / Trivial 20%, Large Core Modules (3) 16%, Parameter Forwarders Files 10%, Compute Cores Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 309 | 94.2% |
| Unknown | 6 | 1.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 13 | 4.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 77*

**Composition by Extension & Reason:**
- `.ep`: 16x Excluded (Unsupported Extension: '.ep')
- `.epl`: 9x Excluded (Unsupported Extension: '.epl')
- `.png`: 8x Excluded (Explicitly Denied Extension: '.png')
- `.conf`: 7x Excluded (Unsupported Extension: '.conf')
- `.yml`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.crt`: 6x Excluded (Unsupported Extension: '.crt')
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.js`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 5 exceeds 500 chars)
- `.txt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2232 LOC), 1x Excluded (Machine-Generated Source Code Signature: 11 LOC)
- `.md`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mt`: 3x Excluded (Unsupported Extension: '.mt')
- `.skip`: 1x Excluded (Unsupported Extension: '.SKIP')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.css`: 1x Excluded (Saturation: Line 5 exceeds 500 chars)
- `.map`: 1x Excluded (Saturation: Line 1 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 20.4 | 7.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 72.0 | 35.1 | 47.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 60.6 | 5.6 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 13.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 39.9 | 22.7 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1362 | 152 | 10 | `t/mojo/dom.t` |
| cleanup | 193 | 52 | 1 | `t/mojo/ioloop.t` |
| guards | 428 | 108 | 3 | `t/mojo/promise.t` |
| danger | 322 | 101 | 3 | `t/mojolicious/exception_lite_app.t` |
| concurrency | 840 | 66 | 5 | `t/mojo/promise.t` |
| connectivity | 1898 | 217 | 14 | `t/mojolicious/lite_app.t` |
| io | 308 | 58 | 2 | `t/mojolicious/commands.t` |
| crypto | 0 | 0 | 0 | - |
| ipc | 44 | 33 | 0 | `lib/Mojo/IOLoop/Subprocess.pm` |
| time | 88 | 29 | 0 | `t/mojo/log.t` |
| serialization | 5 | 4 | 0 | `lib/Mojolicious/Guides/Tutorial.pod` |
| regex | 1463 | 148 | 11 | `t/mojolicious/app.t` |
| events | 866 | 98 | 7 | `t/mojo/eventemitter.t` |
| tests | 3198 | 113 | 28 | `t/mojo/dom.t` |
| docs | 136 | 130 | 1 | `lib/Mojolicious/Guides/Cookbook.pod` |
| debt | 120 | 38 | 1 | `t/mojo/promise.t` |
| mutation | 5521 | 236 | 40 | `t/mojo/dom.t` |
| dead_code | 117 | 60 | 1 | `t/mojolicious/lib/MojoliciousTest/Foo.pm` |
| credential | 8 | 2 | 0 | `t/mojo/request.t` |
| threat | 230 | 28 | 0 | `t/mojo/request.t` |
| ml_ai | 339 | 55 | 1 | `t/mojo/log.t` |
| ui | 984 | 89 | 4 | `t/mojo/template.t` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `t/mojolicious/commands.t` (Hits: 34)
- `t/mojo/user_agent.t` (Hits: 32)
- `t/mojo/cookiejar.t` (Hits: 30)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Base.pm** (`lib/Mojo/Base.pm`) — 260 inbound connections
2. **Util.pm** (`lib/Mojo/Util.pm`) — 85 inbound connections
3. **File.pm** (`lib/Mojo/File.pm`) — 62 inbound connections
4. **Lite.pm** (`lib/Mojolicious/Lite.pm`) — 55 inbound connections
5. **IOLoop.pm** (`lib/Mojo/IOLoop.pm`) — 37 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Util.pm** (`lib/Mojo/Util.pm`) — 28 outbound dependencies
2. **dom.t** (`t/mojo/dom.t`) — 26 outbound dependencies
3. **request.t** (`t/mojo/request.t`) — 26 outbound dependencies
4. **response.t** (`t/mojo/response.t`) — 26 outbound dependencies
5. **commands.t** (`t/mojolicious/commands.t`) — 23 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_pc` **(Many-Argument Workhorses)** (@ `lib/Mojo/DOM/CSS.pm`) -> Impact: **88.8** | LOC: 61
- `parse` **(Compute Cores)** (@ `lib/Mojo/Template.pm`) -> Impact: **88.7** | LOC: 112
- `attr` **(Many-Argument Workhorses)** (@ `lib/Mojo/Base.pm`) -> Impact: **76.9** | LOC: 69
- `_listen` **(Many-Argument Workhorses)** (@ `lib/Mojo/Server/Daemon.pm`) -> Impact: **61.2** | LOC: 49
- `parse` **(Compute Cores)** (@ `lib/Mojo/DOM/HTML.pm`) -> Impact: **60.2** | LOC: 73
- `_match` **(Many-Argument Workhorses)** (@ `lib/Mojolicious/Routes/Match.pm`) -> Impact: **58.6** | LOC: 54
- `_compile` **(Compute Cores)** (@ `lib/Mojo/DOM/CSS.pm`) -> Impact: **56.6** | LOC: 58
- `run` **(Many-Argument Workhorses)** (@ `lib/Mojolicious/Command/get.pm`) -> Impact: **52.7** | LOC: 70
- `_tokenize` **(Compute Cores)** (@ `lib/Mojolicious/Routes/Pattern.pm`) -> Impact: **51.1** | LOC: 52
- `build_frame` **(Many-Argument Workhorses)** (@ `lib/Mojo/WebSocket.pm`) -> Impact: **50.0** | LOC: 39

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `t/mojo/certs` | 5 | 25000.0 | 0.0% | 0.0% |
| `lib/Mojolicious/Guides` | 8 | 14709.23 | 9.12% | 2.37% |
| `t/mojo` | 63 | 6088.24 | 32.2% | 1.42% |
| `lib/Mojo` | 35 | 5066.68 | 33.13% | 3.67% |
| `lib/Mojo/IOLoop/resources` | 1 | 5000.0 | 0.0% | 0.0% |
| `t/mojolicious` | 54 | 1699.6 | 5.7% | 0.6% |
| `lib/Mojolicious` | 13 | 1330.14 | 21.4% | 2.37% |
| `lib/Mojolicious/Plugin` | 9 | 755.06 | 20.09% | 9.82% |
| `lib/Mojo/Server` | 6 | 692.68 | 38.94% | 12.79% |
| `lib/Mojo/DOM` | 2 | 686.26 | 65.12% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `t/mojolicious/lib/MojoliciousTest/Foo.pm` -> **100.0%** Exposure
- `t/mojolicious/lib/MojoliciousTest/Controller/Foo/Bar.pm` -> **81.7574%** Exposure
- `t/mojolicious/lib/MojoliciousTest/Exceptional.pm` -> **81.7574%** Exposure
- `lib/Mojo/Promise.pm` -> **66.0658%** Exposure
- `t/mojolicious/lib/SingleFileTestApp.pm` -> **60.8539%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/Mojo/Cookie/Response.pm` -> **100.0%** Exposure
- `lib/Mojo/Parameters.pm` -> **100.0%** Exposure
- `lib/Mojo/SSE.pm` -> **100.0%** Exposure
- `lib/Mojolicious/Command/routes.pm` -> **100.0%** Exposure
- `lib/Mojolicious/Routes/Pattern.pm` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `t/mojolicious/lib/MojoliciousTest/Foo.pm` -> **16** Orphaned Functions | **0** Duplicates
- `lib/Mojo/Promise.pm` -> **12** Orphaned Functions | **0** Duplicates
- `lib/Mojolicious/Plugin/DefaultHelpers.pm` -> **12** Orphaned Functions | **0** Duplicates
- `lib/Mojolicious/Plugin/TagHelpers.pm` -> **8** Orphaned Functions | **0** Duplicates
- `lib/Mojo/Util.pm` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1555` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/Mojolicious/Guides/Rendering.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.259)
- **Top Global Matches:** file_cluster_2: 3.259, file_cluster_13: 4.922, file_cluster_17: 5.067
- **Magnitude:** 7463.29 | **LOC:** 1512 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.1%), Mutation Surface (formerly State Flux) (9.9%), Complexity Load (formerly Cognitive Load) (7.2%), Connectivity (formerly Api Exposure) (7.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 12`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojo/IOLoop/resources/server.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/mojo/certs/bad.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/mojo/certs/ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/mojo/certs/client.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/mojo/certs/domain.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/mojo/certs/server.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojolicious/Guides/Routing.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.986)
- **Top Global Matches:** file_cluster_2: 3.986, file_cluster_13: 5.161, file_cluster_17: 5.735
- **Magnitude:** 4291.45 | **LOC:** 995 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (7.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojolicious/Guides/Growing.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.913)
- **Top Global Matches:** file_cluster_2: 2.913, file_cluster_17: 5.147, file_cluster_13: 5.352
- **Magnitude:** 1660.32 | **LOC:** 777 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (6.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojolicious/Guides/Testing.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.623)
- **Top Global Matches:** file_cluster_2: 3.623, file_cluster_13: 5.557, file_cluster_17: 5.693
- **Magnitude:** 1109.19 | **LOC:** 650 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (6.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/mojo/promise.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.547)
- **Top Global Matches:** file_cluster_10: 6.547, file_cluster_2: 9.228, file_cluster_13: 9.659
- **Magnitude:** 767.98 | **LOC:** 558 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (45.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Race Conditions:* 101 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 640
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 317`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* State Mutation `state_mutation: 95`
* *Architecture:* Async & Concurrency `concurrency: 135`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 111`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Mojo::Base, Mojo::IOLoop, Scalar::Util, Test::More, more, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojo/Util.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.181)
- **Top Global Matches:** file_cluster_15: 6.181, file_cluster_11: 7.863, file_cluster_12: 8.006
- **Magnitude:** 498.32 | **LOC:** 1064 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **85** in-repo importer(s); it depends on **28**; blast radius 65.94; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `punycode_encode` **(Compute Cores)** (Impact: 23.5)
    * *Intent:* # Direct translation of RFC 3492
  * `_entity` **(Compute Cores)** (Impact: 22.8)
  * `_header` **(Compute Cores)** (Impact: 20.4)
  * `network_contains` **(Compute Cores)** (Impact: 18.3)
  * `punycode_decode` **(Compute Cores)** (Impact: 14.3)
    * *Intent:* # Direct translation of RFC 3492
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 63`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 39`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 65.94
  * `Betweenness (structural):` 0.001049 | `Closeness (structural):` 0.394838
  * `Imports (Out-Degree: 2):` Carp, Crypt::AuthEnc::ChaCha20Poly1305, Crypt::KeyDerivation, Crypt::Misc, Crypt::PRNG, CryptX, Data::Dumper, Digest::MD5...
  * `Imported By (In-Degree: 85):` (Excluded from Brief to save tokens)

### `lib/Test/Mojo.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.148)
- **Top Global Matches:** file_cluster_15: 5.148, file_cluster_10: 7.534, file_cluster_16: 7.671
- **Magnitude:** 483.58 | **LOC:** 1354 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **12**; blast radius 8.138; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.5%), Guard Balance (formerly Safety Score) (53.0%), Complexity Load (formerly Cognitive Load) (19.1%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_message` **(Compute Cores)** (Impact: 23.2)
  * `_request_ok` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `new` **(Defensive Guards)** (Impact: 12.5)
  * `_sse_ok` **(Many-Argument Workhorses)** (Impact: 8.7)
  * `_attr` **(Parameter Forwarders)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 60
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 291`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 31`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 72`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.138
  * `Betweenness (structural):` 0.007183 | `Closeness (structural):` 0.11315
  * `Imports (Out-Degree: 7):` Mojo::Base, Mojo::IOLoop, Mojo::JSON, Mojo::JSON::Pointer, Mojo::Server, Mojo::UserAgent, Mojo::Util, Test::More...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `t/mojo/ioloop.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.116)
- **Top Global Matches:** file_cluster_10: 5.116, file_cluster_2: 7.878, file_cluster_13: 8.348
- **Magnitude:** 467.36 | **LOC:** 394 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (97.8%), Guard Balance (formerly Safety Score) (53.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 60 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 388
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 28`
* *Risk/State:* State Mutation `state_mutation: 47`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 88`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 28`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` IO::Socket::IP, Mojo::Base, Mojo::IOLoop, Mojo::IOLoop::Client, Mojo::IOLoop::Server, Mojo::IOLoop::Stream, Mojo::Promise, Test::More...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojo/DOM/CSS.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.037)
- **Top Global Matches:** file_cluster_4: 8.037, file_cluster_6: 10.706, file_cluster_9: 12.391
- **Magnitude:** 455.52 | **LOC:** 759 | **CtrlFlow:** 42.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.214; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.1%), Complexity Load (formerly Cognitive Load) (55.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_pc` **(Many-Argument Workhorses)** (Impact: 88.8)
  * `_compile` **(Compute Cores)** (Impact: 56.6)
  * `_selector` **(Compute Cores)** (Impact: 32.6)
  * `_ancestor` **(Compute Cores)** (Impact: 21.7)
  * `_select` **(Compute Cores)** (Impact: 20.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.013296
  * `Imports (Out-Degree: 2):` Carp, Mojo::Base, Mojo::Util, constant
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `t/mojo/user_agent.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.873)
- **Top Global Matches:** file_cluster_10: 4.873, file_cluster_2: 6.569, file_cluster_17: 7.373
- **Magnitude:** 391.84 | **LOC:** 743 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.3%), Complexity Load (formerly Cognitive Load) (95.1%), Guard Balance (formerly Safety Score) (56.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 39 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 236
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 38`
* *Risk/State:* State Mutation `state_mutation: 106`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 25`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` Mojo::Base, Mojo::IOLoop, Mojo::Message::Request, Mojo::Promise, Mojo::Server::Daemon, Mojo::UserAgent, Mojo::UserAgent::Server, Mojo::Util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojo/DOM.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.34)
- **Top Global Matches:** file_cluster_15: 5.34, file_cluster_11: 6.389, file_cluster_16: 7.888
- **Magnitude:** 391.4 | **LOC:** 1109 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 1.602; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.6%), Complexity Load (formerly Cognitive Load) (38.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_siblings` **(Compute Cores)** (Impact: 25.4)
  * `_text` **(Compute Cores)** (Impact: 20.9)
  * `val` **(Compute Cores)** (Impact: 19.3)
  * `_wrap` **(Compute Cores)** (Impact: 19.2)
  * `_content` **(Compute Cores)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.602
  * `Betweenness (structural):` 0.000197 | `Closeness (structural):` 0.019054
  * `Imports (Out-Degree: 4):` Mojo::Base, Mojo::Collection, Mojo::DOM::CSS, Mojo::DOM::HTML, Scalar::Util, Storable, overload
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/Mojo/Content.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.052)
- **Top Global Matches:** file_cluster_15: 6.052, file_cluster_4: 7.903, file_cluster_11: 8.038
- **Magnitude:** 375.88 | **LOC:** 608 | **CtrlFlow:** 31.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Compute Cores)** (Impact: 38.3)
  * `_parse_chunked` **(Compute Cores)** (Impact: 22.8)
  * `_decompress` **(Compute Cores)** (Impact: 14.8)
  * `generate_body_chunk` **(Compute Cores)** (Impact: 12.6)
  * `write_chunk` **(Compute Cores)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Carp, Compress::Raw::Zlib, Mojo::Base, Mojo::Headers, Mojo::SSE, Scalar::Util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojo/UserAgent.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.923)
- **Top Global Matches:** file_cluster_15: 6.923, file_cluster_9: 7.654, file_cluster_10: 8.466
- **Magnitude:** 370.12 | **LOC:** 997 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **10**; blast radius 8.747; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.8%), Complexity Load (formerly Cognitive Load) (30.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_connect` **(Many-Argument Workhorses)** (Impact: 39.1)
  * `_finish` **(Compute Cores)** (Impact: 25.4)
  * `_start` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `_dequeue` **(Compute Cores)** (Impact: 23.2)
  * `_connection` **(Many-Argument Workhorses)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 10
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.747
  * `Betweenness (structural):` 0.039572 | `Closeness (structural):` 0.213133
  * `Imports (Out-Degree: 8):` Mojo::Base, Mojo::IOLoop, Mojo::Promise, Mojo::UserAgent::CookieJar, Mojo::UserAgent::Proxy, Mojo::UserAgent::Server, Mojo::UserAgent::Transactor, Mojo::Util...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `t/mojo/websocket.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.871)
- **Top Global Matches:** file_cluster_10: 4.871, file_cluster_2: 7.725, file_cluster_13: 8.18
- **Magnitude:** 338.72 | **LOC:** 481 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (99.4%), Mutation Surface (formerly State Flux) (98.5%), Guard Balance (formerly Safety Score) (54.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Race Conditions:* 39 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 241
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 66`
* *Risk/State:* State Mutation `state_mutation: 48`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 23`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` Mojo::Base, Mojo::ByteStream, Mojo::IOLoop, Mojo::Promise, Mojo::Transaction::WebSocket, Mojo::UserAgent, Mojolicious::Lite, Test::More...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojo/UserAgent/Transactor.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.964)
- **Top Global Matches:** file_cluster_4: 6.964, file_cluster_6: 8.645, file_cluster_15: 13.277
- **Magnitude:** 328.46 | **LOC:** 595 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 1.877; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.9%), Complexity Load (formerly Cognitive Load) (40.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parts` **(Many-Argument Workhorses)** (Impact: 40.4)
  * `redirect` **(Compute Cores)** (Impact: 36.6)
  * `download` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `_form` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `tx` **(Many-Argument Workhorses)** (Impact: 23.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 23`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.877
  * `Betweenness (structural):` 0.020386 | `Closeness (structural):` 0.170662
  * `Imports (Out-Degree: 13):` Mojo::Asset::File, Mojo::Asset::Memory, Mojo::Base, Mojo::Content::MultiPart, Mojo::Content::Single, Mojo::File, Mojo::JSON, Mojo::Parameters...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `t/mojo/template.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.945)
- **Top Global Matches:** file_cluster_11: 6.945, file_cluster_2: 7.276, file_cluster_10: 7.496
- **Magnitude:** 316.0 | **LOC:** 1196 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.7%), Complexity Load (formerly Cognitive Load) (40.1%), Debt Markers (formerly Tech Debt) (8.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `import` **(Callbacks & Closures)** (Impact: 1.2)
  * `exception` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 293
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 221`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Mojo::Base, Mojo::File, Mojo::Template, Test::More, ambiguity, at, lines, newline...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mojo/Template.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.521)
- **Top Global Matches:** file_cluster_8: 8.521, file_cluster_6: 9.907, file_cluster_4: 17.851
- **Magnitude:** 315.44 | **LOC:** 673 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **8**; blast radius 2.055; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.9%), Complexity Load (formerly Cognitive Load) (60.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Compute Cores)** (Impact: 88.7)
  * `_compile` **(Compute Cores)** (Impact: 49.6)
  * `process` **(Defensive Guards)** (Impact: 9.8)
  * `_wrap` **(Compute Cores)** (Impact: 9.0)
  * `_trim` **(Compute Cores)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.055
  * `Betweenness (structural):` 0.000653 | `Closeness (structural):` 0.015727
  * `Imports (Out-Degree: 5):` Carp, Mojo::Base, Mojo::ByteStream, Mojo::Exception, Mojo::File, Mojo::Util, constant, warnings
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `t/mojo/ioloop_tls.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.479)
- **Top Global Matches:** file_cluster_10: 4.479, file_cluster_2: 6.5, file_cluster_17: 7.279
- **Magnitude:** 312.94 | **LOC:** 394 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (99.8%), Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (58.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 222
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 30`
* *Risk/State:* State Mutation `state_mutation: 65`
* *Architecture:* Async & Concurrency `concurrency: 42`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Mojo::Base, Mojo::IOLoop, Mojo::IOLoop::TLS, Mojo::Promise, Test::More, cert, error
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/mojo/dom.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.641)
- **Top Global Matches:** file_cluster_10: 4.641, file_cluster_2: 5.805, file_cluster_13: 6.64
- **Magnitude:** 308.12 | **LOC:** 3104 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (68.3%), Guard Balance (formerly Safety Score) (49.5%), Complexity Load (formerly Cognitive Load) (9.3%), Debt Markers (formerly Tech Debt) (7.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 512`, Calls & Signatures With Arguments `args: 94`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 228`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 260`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Mojo::Base, Mojo::DOM, Mojo::DOM::HTML, Test::More, attribute, attributes, changes, children...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `lib/Mojolicious/Guides/Tutorial.pod` (PERL) | Magnitude: 45.48 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 432), Structural Keywords (return/def/void/export) (structural_boundaries: 69), UI Components (ui_framework: 54), Calls & Signatures With Arguments (args: 45)
- `lib/Mojo/IOLoop/Subprocess.pm` (PERL) | Magnitude: 80.38 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Calls & Signatures With Arguments (args: 24), Branches & Conditionals (branch: 20)
- `t/mojolicious/rebased_lite_app.t` (PERL) | Magnitude: 22.04 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib/Mojo/Log.pm` (PERL) | Magnitude: 89.28 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 78), Branches & Conditionals (branch: 26), Calls & Signatures With Arguments (args: 22)
- `t/mojo/roles.t` (PERL) | Magnitude: 14.12 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 54), Space Indentation (indent_spaces: 54), Test Assertions (test: 13), Closures & Lambdas (closures: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `t/mojo/signatures.t` (PERL) | Magnitude: 6.54 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 9), Space Indentation (indent_spaces: 8), Closures & Lambdas (closures: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/Mojo/Promise.pm` (PERL) | Magnitude: 268.38 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 235), Structural Keywords (return/def/void/export) (structural_boundaries: 153), Branches & Conditionals (branch: 56), Calls & Signatures With Arguments (args: 46)
- `t/mojo/base.t` (PERL) | Magnitude: 17.32 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Imports & Includes (import: 16), Closures & Lambdas (closures: 14)
- `lib/Mojo/Reactor.pm` (PERL) | Magnitude: 38.78 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Function Declarations (func_start: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `t/mojo/daemon_ipv6_tls.t` (PERL) | Magnitude: 45.96 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 10), State Mutation (state_mutation: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `lib/Mojo/Util.pm` -> Churn: **100.0%** | Cog Load: 51.7632% | Debt: 15.0338%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/Mojo/Util.pm` -> **Sebastian Riedel** (100.0% isolated ownership) | Magnitude: 498.32

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/Mojo/Base.pm` -> **Severity: 4.058** (Bridge: 0.0407 * Flux: 99.756%)
- `lib/Mojo/UserAgent.pm` -> **Severity: 3.827** (Bridge: 0.0396 * Flux: 96.715%)
- `lib/Mojo/IOLoop.pm` -> **Severity: 3.791** (Bridge: 0.0415 * Flux: 91.3663%)
- `lib/Mojo/Promise.pm` -> **Severity: 3.669** (Bridge: 0.0371 * Flux: 98.9704%)
- `lib/Mojo/IOLoop/Server.pm` -> **Severity: 2.64** (Bridge: 0.0264 * Flux: 99.9955%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/Mojo/Base.pm` -> **Severity: 45.58** (Embedded: 0.7978 * Error Risk: 57.1331%)
- `lib/Mojo/Util.pm` -> **Severity: 24.551** (Embedded: 0.3948 * Error Risk: 62.1794%)
- `lib/Mojo/Promise.pm` -> **Severity: 23.512** (Embedded: 0.422 * Error Risk: 55.7143%)
- `lib/Mojo/BaseUtil.pm` -> **Severity: 21.299** (Embedded: 0.4153 * Error Risk: 51.2854%)
- `lib/Mojo/IOLoop.pm` -> **Severity: 18.0** (Embedded: 0.3286 * Error Risk: 54.7842%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/Mojo/Base.pm` -> **Severity: 20659.3** (Blast Radius: 206.593 * Doc Risk: 100.0%)
- `lib/Mojo/BaseUtil.pm` -> **Severity: 11706.4** (Blast Radius: 117.064 * Doc Risk: 100.0%)
- `lib/Mojo/Promise.pm` -> **Severity: 9261.8** (Blast Radius: 92.618 * Doc Risk: 100.0%)
- `lib/Mojo/Util.pm` -> **Severity: 6594.0** (Blast Radius: 65.94 * Doc Risk: 100.0%)
- `lib/Mojo/IOLoop.pm` -> **Severity: 4405.2** (Blast Radius: 44.052 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 118 literal sites + 5 sites through wrappers = 123
- **`panics_and_aborts`:** 253 literal sites + 5 sites through wrappers = 258

- `_exit` (function, debug_prints, primitive): 5 call sites in 1 files -- `lib/Mojo/Server/Hypnotoad.pm`
- `_exit` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `lib/Mojo/Server/Hypnotoad.pm`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6154 call pairs -- scoped 9.7%, unique 0.0%, ambiguous 4.8%, external 85.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 6154 | 9.7% | 0.0% | 4.8% | 85.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 161 source files by call graph, 0 headers by include count, 167 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/Mojo/Util.pm` | 38 (+11 possible) | 52 | 11 |
| `lib/Mojo/ByteStream.pm` | 11 (+5 possible) | 10 | 5 |
| `lib/Mojo/JSON.pm` | 8 | 10 | 17 |
| `t/mojo/lib/Mojo/TestConnectProxy.pm` | 8 | 13 | 2 |
| `lib/Mojo/BaseUtil.pm` | 7 | 9 | 1 |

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
