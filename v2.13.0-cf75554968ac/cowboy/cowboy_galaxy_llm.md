# ARCHITECTURAL_BRIEF: cowboy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ninenines/cowboy.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 399 analyzed artifact(s), 43789 LOC.
- **Load-bearing artifact:** `src/cowboy.erl` -- 41 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `erlang.mk` -- pulls in 7 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `examples/ssl_hello_world/priv/ssl/key.pem` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 425 |
| Analyzed Artifacts (Scanned) | 399 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 26 |
| Total LOC | 43789 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 93.9% |
| Dominant Lang | ERLANG |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.542 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1585 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2829 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ERLANG | 190 | 39238 | 47.6% |
| MARKDOWN | 153 | 0 | 38.3% |
| XML | 23 | 0 | 5.8% |
| MAKEFILE | 18 | 4317 | 4.5% |
| PLAINTEXT | 8 | 3 | 2.0% |
| HTML | 6 | 183 | 1.5% |
| YAML | 1 | 48 | 0.3% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 396 |
| unknown | unknown | 3 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 53%, Parameter Forwarders Files 25%, Large Core Modules (2) 15%, Large Core Modules (3) 4%, Declarative / Non-Code 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 238 | 59.6% |
| Unknown | 3 | 0.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 158 | 39.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 26*

**Composition by Extension & Reason:**
- `.png`: 8x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ezdoc`: 3x Unsupported Format (.ezdoc)
- `.pem`: 3x Excluded (Unsupported Extension: '.pem')
- `.mp4`: 2x Excluded (Explicitly Denied Extension: '.mp4')
- `.ogv`: 2x Excluded (Unsupported Extension: '.ogv')
- `.sty`: 1x Unsupported Format (.sty)
- `.svg`: 1x Excluded (Massive Static Asset Blob: 3144 LOC)
- `.app`: 1x Excluded (Unsupported Extension: '.app')
- `.dtl`: 1x Excluded (Unsupported Extension: '.dtl')
- `.spec`: 1x Excluded (Unsupported Extension: '.spec')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 79.6 | 4.8 | 2.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 65.0 | 5.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 95.9 | 2.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 80.5 | 2.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 11.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 99.7 | 0.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.9 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 77.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 356 | 61 | 2 | `src/cowboy_req.erl` |
| cleanup | 664 | 61 | 2 | `test/stream_handler_SUITE.erl` |
| guards | 4351 | 186 | 16 | `test/rfc7540_SUITE.erl` |
| danger | 413 | 55 | 1 | `erlang.mk` |
| concurrency | 591 | 77 | 2 | `test/sys_SUITE.erl` |
| connectivity | 820 | 99 | 2 | `test/handlers/resp_h.erl` |
| io | 1876 | 40 | 0 | `test/rfc7540_SUITE.erl` |
| crypto | 0 | 0 | 0 | - |
| ipc | 37 | 1 | 0 | `erlang.mk` |
| time | 48 | 10 | 0 | `src/cowboy_metrics_h.erl` |
| serialization | 17 | 10 | 0 | `erlang.mk` |
| regex | 136 | 3 | 0 | `erlang.mk` |
| events | 162 | 31 | 0 | `test/http_SUITE.erl` |
| tests | 142 | 45 | 1 | `test/examples_SUITE.erl` |
| docs | 21 | 17 | 0 | `.github/workflows/ci.yaml` |
| debt | 688 | 52 | 1 | `test/rfc7540_SUITE.erl` |
| mutation | 8488 | 173 | 32 | `test/rfc6455_SUITE.erl` |
| dead_code | 16 | 2 | 0 | `erlang.mk` |
| credential | 3 | 1 | 0 | `erlang.mk` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 62 | 8 | 0 | `test/rfc9114_SUITE.erl` |
| ui | 10 | 3 | 0 | `examples/websocket/priv/index.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/rfc7540_SUITE.erl` (Hits: 709)
- `erlang.mk` (Hits: 502)
- `test/sys_SUITE.erl` (Hits: 189)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **cowboy.erl** (`src/cowboy.erl`) — 41 inbound connections
2. **cowboy_req.erl** (`src/cowboy_req.erl`) — 37 inbound connections
3. **cowboy_router.erl** (`src/cowboy_router.erl`) — 36 inbound connections
4. **cowboy_test.erl** (`test/cowboy_test.erl`) — 34 inbound connections
5. **erlang.mk** (`erlang.mk`) — 16 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **erlang.mk** (`erlang.mk`) — 7 outbound dependencies
2. **ci.yaml** (`.github/workflows/ci.yaml`) — 4 outbound dependencies
3. **cowboy_http.erl** (`src/cowboy_http.erl`) — 3 outbound dependencies
4. **draft_h3_webtransport_SUITE.erl** (`test/draft_h3_webtransport_SUITE.erl`) — 3 outbound dependencies
5. **http_SUITE.erl** (`test/http_SUITE.erl`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `deps` **(Many-Argument Workhorses)** (@ `erlang.mk`) -> Impact: **298.0** | LOC: 799
- `do` **(Many-Argument Workhorses)** (@ `test/handlers/resp_h.erl`) -> Impact: **259.9** | LOC: 477
- `commands` **(Many-Argument Workhorses)** (@ `src/cowboy_http.erl`) -> Impact: **172.9** | LOC: 306
  * *Intent:* %% Commands. %% %% The order in which the commands are given matters. Cowboy may %% stop processing commands after the 'stop' command or when an %% er...
- `commands` **(Many-Argument Workhorses)** (@ `src/cowboy_http2.erl`) -> Impact: **129.0** | LOC: 220
  * *Intent:* %% Stream handler commands. %% %% @todo Kill the stream if it tries to send a response, headers, %% data or push promise when the stream is closed or ...
- `parse1` **(Many-Argument Workhorses)** (@ `src/cowboy_http3.erl`) -> Impact: **124.5** | LOC: 164
- `echo` **(Defensive Guards)** (@ `test/handlers/echo_h.erl`) -> Impact: **121.2** | LOC: 103
- `app-build` **(Many-Argument Workhorses)** (@ `erlang.mk`) -> Impact: **99.9** | LOC: 265
- `info` **(Many-Argument Workhorses)** (@ `src/cowboy_stream_h.erl`) -> Impact: **95.1** | LOC: 142
- `encode_etag` **(Compute Cores)** (@ `src/cowboy_rest.erl`) -> Impact: **77.3** | LOC: 132
- `search` **(Defensive Guards)** (@ `erlang.mk`) -> Impact: **72.7** | LOC: 173

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test/rfc9114_SUITE_data` | 2 | 10000.0 | 0.0% | 0.0% |
| `test` | 37 | 8258.04 | 4.95% | 0.0% |
| `src` | 29 | 7756.16 | 15.03% | 15.62% |
| `examples/ssl_hello_world/priv/ssl` | 1 | 5000.0 | 0.0% | 0.0% |
| `test/handlers` | 70 | 2505.86 | 4.0% | 0.0% |
| `__monolith__` | 7 | 1777.04 | 14.37% | 13.7% |
| `doc/src/guide` | 58 | 214.34 | 0.0% | 0.0% |
| `doc/src/manual` | 82 | 178.62 | 0.0% | 0.0% |
| `examples/rest_pastebin/src` | 3 | 119.12 | 4.35% | 0.0% |
| `test/ws_SUITE_data` | 8 | 103.44 | 1.41% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Makefile` -> **95.8718%** Exposure
- `src/cowboy_webtransport.erl` -> **90.5672%** Exposure
- `src/cowboy_http3.erl` -> **67.6939%** Exposure
- `src/cowboy.erl` -> **49.2285%** Exposure
- `src/cowboy_quicer.erl` -> **31.9556%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Makefile` -> **99.6896%** Exposure
- `src/cowboy_quicer.erl` -> **26.8028%** Exposure
- `src/cowboy_clock.erl` -> **17.9536%** Exposure
- `erlang.mk` -> **13.0317%** Exposure
- `src/cowboy.erl` -> **12.9411%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Makefile` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `152` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `examples/ssl_hello_world/priv/ssl/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/rfc9114_SUITE_data/client.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/rfc9114_SUITE_data/server.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `erlang.mk` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.518)
- **Top Global Matches:** file_cluster_15: 10.518, file_cluster_4: 10.848, file_cluster_12: 10.989
- **Magnitude:** 1703.8 | **LOC:** 5234 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **7**; blast radius 24.082; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (80.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deps` **(Many-Argument Workhorses)** (Impact: 298.0)
  * `app-build` **(Many-Argument Workhorses)** (Impact: 99.9)
  * `search` **(Defensive Guards)** (Impact: 72.7)
  * `clean-app` **(Many-Argument Workhorses)** (Impact: 48.3)
  * `help` **(Many-Argument Workhorses)** (Impact: 35.6)
    * *Intent:* # Core targets.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 533`, Structural Keywords (return/def/void/export) `structural_boundaries: 908`, Calls & Signatures With Arguments `args: 778`, Function Declarations `func_start: 209`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 27`, Commented-Out Code `dead_code: 13`
* *Architecture:* File & Network I/O `io: 502`, Public / Exported Surface `api: 78`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 146`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.082
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.040201
  * `Imports (Out-Degree: 0):` $$(patsubst, $(C_SRC_ENV), $1, $(ERLANG_MK_LOCK_FILE), $(wildcard, erlang.mk, erlang.mk
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `src/cowboy_rest.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.625)
- **Top Global Matches:** file_cluster_4: 7.625, file_cluster_15: 10.842, file_cluster_9: 11.484
- **Magnitude:** 1221.74 | **LOC:** 1697 | **CtrlFlow:** 35.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.4%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode_etag` **(Compute Cores)** (Impact: 77.3)
  * `maybe_set_ranged_body_auto` **(Compute Cores)** (Impact: 33.4)
  * `content_types_provided` **(Defensive Guards)** (Impact: 33.2)
    * *Intent:* %% Type and SubType are the media type as binary. Params is a list of %% Key/Value tuple, with Key a...
  * `ranged_partition` **(Compute Cores)** (Impact: 33.0)
    * *Intent:* %% A last-pos past the end stops at the last byte. A suffix %% that runs past the start selects the ...
  * `process_content_type` **(Many-Argument Workhorses)** (Impact: 31.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 473`, Structural Keywords (return/def/void/export) `structural_boundaries: 200`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 89`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` cowboy_sub_protocol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cowboy_http.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.795)
- **Top Global Matches:** file_cluster_4: 6.795, file_cluster_15: 10.613, file_cluster_9: 11.027
- **Magnitude:** 1118.98 | **LOC:** 1827 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **3**; blast radius 27.387; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.9%), Concurrency Surface (formerly Concurrency) (15.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `commands` **(Many-Argument Workhorses)** (Impact: 172.9)
    * *Intent:* %% Commands. %% %% The order in which the commands are given matters. Cowboy may %% stop processing ...
  * `parse_request` **(Many-Argument Workhorses)** (Impact: 42.8)
    * *Intent:* %% Empty lines must be using \r\n.
  * `parse_uri` **(Compute Cores)** (Impact: 39.6)
  * `maybe_req_close` **(Defensive Guards)** (Impact: 31.1)
  * `request` **(I/O & Config Routines)** (Impact: 30.2)
    * *Intent:* %% End of request parsing.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 460`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* TODO / Stub Markers `planned_debt: 22`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.387
  * `Betweenness (structural):` 0.002207 | `Closeness (structural):` 0.096665
  * `Imports (Out-Degree: 5):` cowboy_dynamic_buffer.hrl, cow_inline.hrl, cow_parse.hrl
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/cowboy_http2.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.418)
- **Top Global Matches:** file_cluster_15: 8.418, file_cluster_4: 8.449, file_cluster_16: 9.201
- **Magnitude:** 951.3 | **LOC:** 1647 | **CtrlFlow:** 31.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.3%), Debt Markers (formerly Tech Debt) (14.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `commands` **(Many-Argument Workhorses)** (Impact: 129.0)
    * *Intent:* %% Stream handler commands. %% %% @todo Kill the stream if it tries to send a response, headers, %% ...
  * `headers_frame` **(Many-Argument Workhorses)** (Impact: 41.3)
  * `prepare_data` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `loop` **(I/O & Config Routines)** (Impact: 27.1)
  * `data_frame` **(Many-Argument Workhorses)** (Impact: 27.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 402`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* TODO / Stub Markers `planned_debt: 18`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` cowboy_dynamic_buffer.hrl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cowboy_req.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.168)
- **Top Global Matches:** file_cluster_0: 9.168, file_cluster_16: 9.926, file_cluster_13: 10.041
- **Magnitude:** 830.22 | **LOC:** 1131 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **1**; blast radius 52.489; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (14.9%), Complexity Load (formerly Cognitive Load) (13.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_header_fun` **(Callbacks & Closures)** (Impact: 43.9)
  * `filter` **(Defensive Guards)** (Impact: 33.3)
    * *Intent:* %% Loop through fields, if value is missing and no default, %% record the error; else if value is mi...
  * `reply` **(Defensive Guards)** (Impact: 26.1)
  * `kvlist_to_map` **(Defensive Guards)** (Impact: 25.2)
  * `read_part_body` **(Defensive Guards)** (Impact: 23.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Calls & Signatures With Arguments `args: 188`, Function Declarations `func_start: 188`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 11`
* *Architecture:* Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 52.489
  * `Betweenness (structural):` 0.00307 | `Closeness (structural):` 0.138815
  * `Imports (Out-Degree: 2):` assert.hrl
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `test/rfc7540_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.454)
- **Top Global Matches:** file_cluster_15: 7.454, file_cluster_11: 8.123, file_cluster_2: 8.383
- **Magnitude:** 702.02 | **LOC:** 4524 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (12.5%), Complexity Load (formerly Cognitive Load) (2.9%), Connectivity (formerly Api Exposure) (1.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `http_upgrade_response_half_closed` **(Defensive Guards)** (Impact: 19.6)
  * `http_upgrade_client_preface_settings_ack_timeout` **(Defensive Guards)** (Impact: 17.7)
  * `http_upgrade_reject_reuse_streamid_1` **(Defensive Guards)** (Impact: 15.1)
    * *Intent:* %% See the comment for reject_streamid_lower for the rationale behind %% having a STREAM_CLOSED conn...
  * `http_upgrade_response` **(Defensive Guards)** (Impact: 14.7)
    * *Intent:* %% 3.2 %% Requests that contain a payload body MUST be sent in their entirety %% before the client c...
  * `http_upgrade_reject_missing_client_preface` **(Defensive Guards)** (Impact: 14.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 207`, Function Declarations `func_start: 207`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 137`
* *Architecture:* File & Network I/O `io: 709`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 646`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` cowboy_test, ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cowboy_http3.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.644)
- **Top Global Matches:** file_cluster_4: 6.644, file_cluster_15: 9.287, file_cluster_16: 10.179
- **Magnitude:** 697.92 | **LOC:** 1308 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.825; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (67.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse1` **(Many-Argument Workhorses)** (Impact: 124.5)
  * `wt_commands` **(Many-Argument Workhorses)** (Impact: 63.6)
  * `commands` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* %% Stream handler commands.
  * `stream_closed` **(Compute Cores)** (Impact: 30.0)
    * *Intent:* %% Stream closed message for a local (write-only) unidi stream.
  * `headers_frame` **(Many-Argument Workhorses)** (Impact: 24.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 289`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* TODO / Stub Markers `planned_debt: 60`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.825
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002513
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/rfc6455_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.19)
- **Top Global Matches:** file_cluster_15: 7.19, file_cluster_11: 8.549, file_cluster_2: 8.862
- **Magnitude:** 667.12 | **LOC:** 3805 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_recv_until_closed` **(Defensive Guards)** (Impact: 12.6)
  * `do_mask` **(Compute Cores)** (Impact: 10.7)
  * `do_handshake` **(Defensive Guards)** (Impact: 8.1)
  * `text_fragment_1300` **(Defensive Guards)** (Impact: 5.4)
  * `utf8_fragment_per_octet` **(Defensive Guards)** (Impact: 5.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 277`, Calls & Signatures With Arguments `args: 275`, Function Declarations `func_start: 275`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 121`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/req_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.863)
- **Top Global Matches:** file_cluster_15: 4.863, file_cluster_11: 6.986, file_cluster_12: 7.685
- **Magnitude:** 548.32 | **LOC:** 1548 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.117; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.8%), Concurrency Surface (formerly Concurrency) (12.6%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_get_inform` **(Defensive Guards)** (Impact: 20.3)
  * `stream_body_content_length_nofin_error` **(Defensive Guards)** (Impact: 16.8)
  * `read_and_match_urlencoded_body` **(Compute Cores)** (Impact: 15.5)
  * `match_qs` **(Compute Cores)** (Impact: 15.4)
    * *Intent:* %% @todo Actually write the related unit tests.
  * `do_get` **(Defensive Guards)** (Impact: 14.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, TODO / Stub Markers `planned_debt: 21`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.117
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.002513
  * `Imports (Out-Degree: 3):` cowboy_test, ct_helper
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/http_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.078)
- **Top Global Matches:** file_cluster_15: 7.078, file_cluster_11: 7.519, file_cluster_16: 8.542
- **Magnitude:** 532.64 | **LOC:** 1550 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.93; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (39.0%), Guard Balance (formerly Safety Score) (35.3%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_idle_timeout_recv_loop` **(Many-Argument Workhorses)** (Impact: 20.4)
  * `send_timeout_close` **(Defensive Guards)** (Impact: 17.1)
  * `graceful_shutdown_listener` **(Defensive Guards)** (Impact: 16.9)
  * `set_options_idle_timeout_only_applies_to_current_request` **(Defensive Guards)** (Impact: 14.7)
  * `do_idle_timeout_reset_on_send` **(Defensive Guards)** (Impact: 11.6)
    * *Intent:* %% Also used by http2_SUITE.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 51`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 215`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.93
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.002513
  * `Imports (Out-Degree: 5):` cowboy_test, ct_helper, assert.hrl
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/cowboy_websocket.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.772)
- **Top Global Matches:** file_cluster_4: 7.772, file_cluster_15: 11.551, file_cluster_16: 11.792
- **Magnitude:** 474.76 | **LOC:** 779 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **2**; blast radius 17.773; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (43.0%), Concurrency Surface (formerly Concurrency) (29.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `commands` **(Compute Cores)** (Impact: 36.0)
  * `upgrade` **(Defensive Guards)** (Impact: 30.8)
    * *Intent:* %% @todo Immediately crash if a response has already been sent.
  * `websocket_extensions` **(Defensive Guards)** (Impact: 25.8)
  * `handler_call` **(Defensive Guards)** (Impact: 24.1)
  * `loop` **(I/O & Config Routines)** (Impact: 18.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* TODO / Stub Markers `planned_debt: 17`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.773
  * `Betweenness (structural):` 0.000759 | `Closeness (structural):` 0.030151
  * `Imports (Out-Degree: 5):` cowboy_dynamic_buffer.hrl, cowboy_sub_protocol
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `test/handlers/resp_h.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.92)
- **Top Global Matches:** file_cluster_8: 7.92, file_cluster_6: 17.603, file_cluster_3: 20.598
- **Magnitude:** 472.1 | **LOC:** 495 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (17.9%), Connectivity (formerly Api Exposure) (16.9%), Complexity Load (formerly Cognitive Load) (7.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do` **(Many-Argument Workhorses)** (Impact: 259.9)
  * `init` **(Parameter Forwarders)** (Impact: 1.8)
  * `stream_body` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 193`, Async & Concurrency `concurrency: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/rfc9114_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.264)
- **Top Global Matches:** file_cluster_15: 6.264, file_cluster_11: 7.475, file_cluster_2: 8.102
- **Magnitude:** 463.98 | **LOC:** 2431 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 3.052; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (23.7%), Complexity Load (formerly Cognitive Load) (3.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unidi_allow_at_least_three` **(Defensive Guards)** (Impact: 14.6)
  * `do_accept_qpack_stream` **(Defensive Guards)** (Impact: 13.5)
  * `do_wait_settings` **(Defensive Guards)** (Impact: 10.7)
  * `do_guess_int_encoding` **(Compute Cores)** (Impact: 9.1)
  * `goaway_frame_can_span_multiple_packets` **(Defensive Guards)** (Impact: 8.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 137`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 70`
* *Architecture:* Async & Concurrency `concurrency: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 245`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.052
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007538
  * `Imports (Out-Degree: 2):` ct_helper, quicer.hrl
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test/http2_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.636)
- **Top Global Matches:** file_cluster_15: 7.636, file_cluster_11: 8.04, file_cluster_2: 8.622
- **Magnitude:** 423.3 | **LOC:** 1409 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (29.5%), Guard Balance (formerly Safety Score) (28.8%), Connectivity (formerly Api Exposure) (10.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_timeout_close` **(Defensive Guards)** (Impact: 17.6)
  * `graceful_shutdown_timeout` **(Defensive Guards)** (Impact: 11.8)
  * `max_frame_size_sent` **(Defensive Guards)** (Impact: 10.6)
  * `graceful_shutdown_connection` **(Defensive Guards)** (Impact: 10.3)
  * `preface_timeout_infinity` **(Defensive Guards)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Manual Memory Allocation (weighted view):* 2
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 132`, Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 287`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 76`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` cowboy_test, ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/rfc7230_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.406)
- **Top Global Matches:** file_cluster_15: 6.406, file_cluster_11: 7.312, file_cluster_2: 8.042
- **Magnitude:** 419.64 | **LOC:** 2734 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (12.8%), Complexity Load (formerly Cognitive Load) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_raw` **(Type Conversions)** (Impact: 7.5)
  * `ignore_requests_after_response_connection_close` **(Defensive Guards)** (Impact: 6.9)
  * `ignore_requests_after_request_connection_close` **(Defensive Guards)** (Impact: 6.7)
    * *Intent:* %@todo %The server must monitor connections for the close signal %and close the socket on its end ac...
  * `empty_host` **(Defensive Guards)** (Impact: 5.1)
  * `http10_allow_missing_host` **(Defensive Guards)** (Impact: 4.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 68`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` cowboy_test, ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/rest_handler_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.566)
- **Top Global Matches:** file_cluster_15: 7.566, file_cluster_11: 8.847, file_cluster_16: 9.463
- **Magnitude:** 395.92 | **LOC:** 1686 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.0%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_provide_range_callback_multipart_body` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `do_decode` **(Compute Cores)** (Impact: 7.2)
    * *Intent:* %% Internal.
  * `do_maybe_h3_error` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* %% See do_maybe_h3_error2 comment.
  * `init_dispatch` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* %% Dispatch configuration.
  * `do_generate_etag` **(Parameter Forwarders)** (Impact: 2.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 180`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` cowboy_test, ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/ws_perf_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.074)
- **Top Global Matches:** file_cluster_15: 5.074, file_cluster_11: 6.933, file_cluster_16: 7.791
- **Magnitude:** 367.48 | **LOC:** 626 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (20.1%), Complexity Load (formerly Cognitive Load) (7.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_echo_frag_frames` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `do_tcp_send` **(Many-Argument Workhorses)** (Impact: 25.8)
  * `do_tcp_send_loop_h2` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `init_per_group` **(Compute Cores)** (Impact: 19.1)
  * `do_gun_open_ws` **(Defensive Guards)** (Impact: 17.3)
    * *Intent:* %% Support functions for testing using Gun.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 20`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` cowboy_test, ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/sys_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.331)
- **Top Global Matches:** file_cluster_15: 7.331, file_cluster_11: 7.4, file_cluster_2: 8.031
- **Magnitude:** 335.42 | **LOC:** 1498 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (87.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.0%), Connectivity (formerly Api Exposure) (3.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bad_system_message_ws` **(Defensive Guards)** (Impact: 6.9)
  * `good_system_message_ws` **(Defensive Guards)** (Impact: 6.9)
  * `sys_get_state_ws` **(Defensive Guards)** (Impact: 6.8)
  * `sys_replace_state_ws` **(Defensive Guards)** (Impact: 6.8)
  * `bad_system_message_loop` **(Defensive Guards)** (Impact: 6.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 18`
* *Architecture:* File & Network I/O `io: 189`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 73`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 202`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/stream_handler_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.283)
- **Top Global Matches:** file_cluster_15: 8.283, file_cluster_11: 9.07, file_cluster_9: 9.691
- **Magnitude:** 321.12 | **LOC:** 561 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (24.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_switch_protocol_after_response` **(Defensive Guards)** (Impact: 19.0)
  * `init_per_group` **(Compute Cores)** (Impact: 18.4)
    * *Intent:* %% We set this module as a logger in order to silence expected errors.
  * `shutdown_timeout_on_socket_close` **(Defensive Guards)** (Impact: 13.0)
  * `early_error_stream_error_reason` **(Defensive Guards)** (Impact: 12.7)
  * `terminate_on_stop` **(Defensive Guards)** (Impact: 12.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 64`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 77`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` cowboy_test, ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/static_handler_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.192)
- **Top Global Matches:** file_cluster_15: 5.192, file_cluster_11: 6.688, file_cluster_13: 7.676
- **Magnitude:** 320.72 | **LOC:** 951 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.7%), Concurrency Surface (formerly Concurrency) (13.0%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute` **(Defensive Guards)** (Impact: 21.5)
    * *Intent:* %% Middleware interface to silence expected errors.
  * `do_dir_large_file` **(Defensive Guards)** (Impact: 14.7)
  * `init_per_group` **(Compute Cores)** (Impact: 13.9)
  * `unicode_basic_error` **(Defensive Guards)** (Impact: 13.9)
  * `init_per_suite` **(Defensive Guards)** (Impact: 11.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 10`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` cowboy_test, ct_helper, req_SUITE
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cowboy_router.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.21)
- **Top Global Matches:** file_cluster_15: 8.21, file_cluster_0: 8.596, file_cluster_16: 8.711
- **Magnitude:** 290.82 | **LOC:** 604 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **1**; blast radius 22.299; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.7%), Complexity Load (formerly Cognitive Load) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match_path` **(Defensive Guards)** (Impact: 30.4)
  * `match` **(Defensive Guards)** (Impact: 27.2)
  * `execute` **(Defensive Guards)** (Impact: 16.7)
  * `compile_paths` **(Type Conversions)** (Impact: 16.6)
  * `check_constraints` **(Defensive Guards)** (Impact: 16.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.299
  * `Betweenness (structural):` 0.001655 | `Closeness (structural):` 0.090452
  * `Imports (Out-Degree: 3):` cowboy_middleware
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `test/handlers/echo_h.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.744)
- **Top Global Matches:** file_cluster_4: 9.744, file_cluster_6: 9.988, file_cluster_12: 14.466
- **Magnitude:** 237.72 | **LOC:** 160 | **CtrlFlow:** 53.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (46.8%), Guard Balance (formerly Safety Score) (38.8%), Complexity Load (formerly Cognitive Load) (16.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `echo` **(Defensive Guards)** (Impact: 121.2)
  * `echo_arg` **(Type Conversions)** (Impact: 14.6)
  * `read_body_auto_async` **(Defensive Guards)** (Impact: 8.4)
  * `init` **(Compute Cores)** (Impact: 7.3)
  * `read_body` **(Defensive Guards)** (Impact: 7.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`
* *Architecture:* Public / Exported Surface `api: 55`, Async & Concurrency `concurrency: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `test/rfc8441_SUITE.erl` (ERLANG) | Magnitude: 68.48 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 292), File & Network I/O (io: 44), Defensive Checks (assert/try/guards) (safety: 42), Variable Declarations (core_var_decl: 35)
- `test/rfc9204_SUITE.erl` (ERLANG) | Magnitude: 53.92 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 16), Function Declarations (func_start: 16)
- `test/handlers/content_types_provided_h.erl` (ERLANG) | Magnitude: 19.52 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 5), Calls & Signatures With Arguments (args: 5)
- `test/handlers/loop_handler_timeout_hibernate_h.erl` (ERLANG) | Magnitude: 20.38 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Tab Indentation (indent_tabs: 9), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)
- `test/handlers/rate_limited_h.erl` (ERLANG) | Magnitude: 16.74 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6), Tab Indentation (indent_tabs: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/cowboy_constraints.erl` (ERLANG) | Magnitude: 122.5 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 157), Defensive Checks (assert/try/guards) (safety: 56), Branches & Conditionals (branch: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/cowboy_http2.erl` (ERLANG) | Magnitude: 951.3 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1112), Branches & Conditionals (branch: 402), Variable Declarations (core_var_decl: 283), Structural Keywords (return/def/void/export) (structural_boundaries: 157)
- `test/handlers/decompress_h.erl` (ERLANG) | Magnitude: 66.32 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 58), Public / Exported Surface (api: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 16)
- `test/handlers/switch_protocol_flush_h.erl` (ERLANG) | Magnitude: 36.0 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Async & Concurrency (concurrency: 9), Calls & Signatures With Arguments (args: 6)
- `test/h2spec_SUITE.erl` (ERLANG) | Magnitude: 42.18 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), Branches & Conditionals (branch: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 7)
- `test/sys_SUITE.erl` (ERLANG) | Magnitude: 335.42 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1130), Variable Declarations (core_var_decl: 215), Defensive Checks (assert/try/guards) (safety: 202), File & Network I/O (io: 189)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `test/handlers/content_types_accepted_h.erl` (ERLANG) | Magnitude: 22.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Tab Indentation (indent_tabs: 11), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `test/handlers/multipart_h.erl` (ERLANG) | Magnitude: 65.9 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 46), Branches & Conditionals (branch: 23), Defensive Checks (assert/try/guards) (safety: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `test/handlers/ws_deflate_opts_h.erl` (ERLANG) | Magnitude: 33.28 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Branches & Conditionals (branch: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 5)
- `test/handlers/ws_shutdown_reason_commands_h.erl` (ERLANG) | Magnitude: 26.38 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/cowboy_dynamic_buffer.hrl` (ERLANG) | Magnitude: 21.5 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Branches & Conditionals (branch: 8), Variable Declarations (core_var_decl: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `erlang.mk` -> **Loïc Hoguin** (100.0% isolated ownership) | Magnitude: 1703.8

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/cowboy.erl` -> **Severity: 0.002** (Bridge: 0.0002 * Flux: 12.9411%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/cowboy.erl` -> **Severity: 4.927** (Embedded: 0.1209 * Error Risk: 40.7665%)
- `src/cowboy_clock.erl` -> **Severity: 4.052** (Embedded: 0.0869 * Error Risk: 46.6531%)
- `test/cowboy_test.erl` -> **Severity: 3.794** (Embedded: 0.0854 * Error Risk: 44.4137%)
- `src/cowboy_quicer.erl` -> **Severity: 3.784** (Embedded: 0.1085 * Error Risk: 34.8645%)
- `src/cowboy_router.erl` -> **Severity: 3.322** (Embedded: 0.0905 * Error Risk: 36.725%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/cowboy_req.erl` -> **Severity: 5248.9** (Blast Radius: 52.489 * Doc Risk: 100.0%)
- `src/cowboy_quicer.erl` -> **Severity: 5052.9** (Blast Radius: 50.529 * Doc Risk: 100.0%)
- `src/cowboy.erl` -> **Severity: 3728.4** (Blast Radius: 37.284 * Doc Risk: 100.0%)
- `src/cowboy_http.erl` -> **Severity: 2738.7** (Blast Radius: 27.387 * Doc Risk: 100.0%)
- `src/cowboy_clock.erl` -> **Severity: 2424.6** (Blast Radius: 24.246 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 13375 call pairs -- scoped 34.8%, unique 5.5%, ambiguous 8.1%, external 51.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| erlang | 13196 | 35.2% | 5.5% | 8.2% | 51.1% |
| makefile | 154 | 0.6% | 0.0% | 0.0% | 99.4% |
| html | 25 | 56.0% | 0.0% | 0.0% | 44.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 193 source files by call graph, 0 headers by include count, 206 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/cowboy.erl` | 41 | 210 | 212 |
| `src/cowboy_req.erl` | 37 (+4 possible) | 48 | 73 |
| `src/cowboy_router.erl` | 36 | 66 | 76 |
| `src/cowboy_constraints.erl` | 16 (+1 possible) | 37 | 146 |
| `src/cowboy_quicer.erl` | 11 | 113 | 101 |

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
