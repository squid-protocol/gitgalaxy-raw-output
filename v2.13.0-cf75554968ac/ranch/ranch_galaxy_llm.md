# ARCHITECTURAL_BRIEF: ranch
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ninenines/ranch.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 112 analyzed artifact(s), 12965 LOC.
- **Load-bearing artifact:** `src/ranch_protocol.erl` -- 17 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `erlang.mk` -- pulls in 7 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `erlang.mk` at magnitude 1703.92 (structural weight, not risk).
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
| Total Artifacts | 117 |
| Analyzed Artifacts (Scanned) | 112 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 12965 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 95.7% |
| Dominant Lang | ERLANG |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6046 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4349 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4301 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 55 | 0 | 49.1% |
| ERLANG | 50 | 8811 | 44.6% |
| MAKEFILE | 4 | 4139 | 3.6% |
| XML | 2 | 0 | 1.8% |
| YAML | 1 | 15 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 112 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 55%, Large Core Modules (2) 34%, Large Core Modules (3) 5%, Parameter Forwarders Files 4%, Large Core Modules 1%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 57 | 50.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 55 | 49.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.app`: 1x Excluded (Unsupported Extension: '.app')
- `.appup`: 1x Unsupported Format (.appup)
- `.spec`: 1x Excluded (Unsupported Extension: '.spec')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 81.5 | 10.6 | 5.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 59.5 | 6.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 66.3 | 1.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 67.4 | 1.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.9 | 38.3 | 28.2 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 98.4 | 4.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.9 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 89.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 72 | 7 | 0 | `src/ranch_proxy_header.erl` |
| cleanup | 211 | 19 | 2 | `test/acceptor_SUITE.erl` |
| guards | 1758 | 52 | 61 | `test/acceptor_SUITE.erl` |
| danger | 215 | 17 | 2 | `erlang.mk` |
| concurrency | 320 | 39 | 4 | `test/acceptor_SUITE.erl` |
| connectivity | 79 | 2 | 0 | `erlang.mk` |
| io | 913 | 12 | 1 | `erlang.mk` |
| crypto | 0 | 0 | 0 | - |
| ipc | 38 | 2 | 0 | `erlang.mk` |
| time | 6 | 2 | 0 | `src/ranch.erl` |
| serialization | 4 | 1 | 0 | `erlang.mk` |
| regex | 136 | 3 | 0 | `erlang.mk` |
| events | 179 | 15 | 1 | `test/acceptor_SUITE.erl` |
| tests | 135 | 8 | 0 | `test/acceptor_SUITE.erl` |
| docs | 2 | 1 | 0 | `.github/workflows/ci.yaml` |
| debt | 48 | 3 | 0 | `erlang.mk` |
| mutation | 2603 | 43 | 22 | `test/acceptor_SUITE.erl` |
| dead_code | 15 | 2 | 0 | `erlang.mk` |
| credential | 3 | 1 | 0 | `erlang.mk` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 8 | 5 | 0 | `erlang.mk` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `erlang.mk` (Hits: 502)
- `test/acceptor_SUITE.erl` (Hits: 225)
- `src/ranch_ssl.erl` (Hits: 68)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **ranch_protocol.erl** (`src/ranch_protocol.erl`) — 17 inbound connections
2. **ranch.erl** (`src/ranch.erl`) — 15 inbound connections
3. **ranch_server.erl** (`src/ranch_server.erl`) — 8 inbound connections
4. **ranch_transport.erl** (`src/ranch_transport.erl`) — 5 inbound connections
5. **erlang.mk** (`erlang.mk`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **erlang.mk** (`erlang.mk`) — 7 outbound dependencies
2. **reverse_protocol.erl** (`examples/tcp_reverse/src/reverse_protocol.erl`) — 2 outbound dependencies
3. **ranch_ssl.erl** (`src/ranch_ssl.erl`) — 2 outbound dependencies
4. **ranch_tcp.erl** (`src/ranch_tcp.erl`) — 2 outbound dependencies
5. **acceptor_SUITE.erl** (`test/acceptor_SUITE.erl`) — 2 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `deps` **(Many-Argument Workhorses)** (@ `erlang.mk`) -> Impact: **298.1** | LOC: 800
- `app-build` **(Many-Argument Workhorses)** (@ `erlang.mk`) -> Impact: **99.9** | LOC: 265
- `search` **(Defensive Guards)** (@ `erlang.mk`) -> Impact: **72.7** | LOC: 173
- `validate_transport_opt` **(Defensive Guards)** (@ `src/ranch.erl`) -> Impact: **56.3** | LOC: 46
- `sendfile` **(Defensive Guards)** (@ `src/ranch_transport.erl`) -> Impact: **52.1** | LOC: 36
- `parse_tlv` **(Defensive Guards)** (@ `src/ranch_proxy_header.erl`) -> Impact: **50.7** | LOC: 74
- `loop` **(I/O & Config Routines)** (@ `src/ranch_conns_sup.erl`) -> Impact: **49.5** | LOC: 131
- `clean-app` **(Many-Argument Workhorses)** (@ `erlang.mk`) -> Impact: **48.3** | LOC: 273
- `sendfile` **(Defensive Guards)** (@ `src/ranch_tcp.erl`) -> Impact: **45.5** | LOC: 28
- `start_listener` **(Many-Argument Workhorses)** (@ `src/ranch.erl`) -> Impact: **38.8** | LOC: 41

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 17 | 2904.92 | 21.13% | 0.47% |
| `test` | 27 | 2052.2 | 4.49% | 0.0% |
| `__monolith__` | 3 | 1722.78 | 30.88% | 22.08% |
| `examples/tcp_reverse/src` | 3 | 77.14 | 5.69% | 0.0% |
| `doc/src/manual` | 34 | 70.86 | 0.0% | 0.0% |
| `doc/src/guide` | 18 | 40.08 | 0.0% | 0.0% |
| `examples/tcp_echo/src` | 3 | 34.66 | 2.48% | 0.0% |
| `examples/tcp_echo` | 3 | 24.12 | 0.0% | 0.0% |
| `examples/tcp_reverse` | 3 | 24.12 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 17.3 | 3.85% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Makefile` -> **66.2533%** Exposure
- `src/ranch.erl` -> **8.0081%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/ranch_server.erl` -> **98.4091%** Exposure
- `Makefile` -> **96.4916%** Exposure
- `src/ranch_conns_sup.erl` -> **35.1284%** Exposure
- `src/ranch_acceptors_sup.erl` -> **20.6301%** Exposure
- `erlang.mk` -> **13.0303%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Makefile` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `57` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `erlang.mk` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.518)
- **Top Global Matches:** file_cluster_15: 10.518, file_cluster_4: 10.848, file_cluster_12: 10.989
- **Magnitude:** 1703.92 | **LOC:** 5235 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 15.585; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Connectivity (formerly Api Exposure) (67.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deps` **(Many-Argument Workhorses)** (Impact: 298.1)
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
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.585
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.027027
  * `Imports (Out-Degree: 0):` $$(patsubst, $(C_SRC_ENV), $1, $(ERLANG_MK_LOCK_FILE), $(wildcard, erlang.mk, erlang.mk
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test/acceptor_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.126)
- **Top Global Matches:** file_cluster_15: 7.126, file_cluster_11: 8.546, file_cluster_10: 8.585
- **Magnitude:** 864.6 | **LOC:** 2918 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (76.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.0%), Complexity Load (formerly Cognitive Load) (7.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `supervisor_upgrade_marks_embedded` **(Defensive Guards)** (Impact: 24.5)
  * `supervisor_restarting_already_present` **(Defensive Guards)** (Impact: 20.5)
  * `supervisor_clean_child_restart` **(Defensive Guards)** (Impact: 16.1)
  * `supervisor_clean_restart` **(Defensive Guards)** (Impact: 14.4)
  * `misc_bad_child_spec` **(Defensive Guards)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 243`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 159`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 225`, Async & Concurrency `concurrency: 113`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 384`, Test Assertions `test: 59`, Locks & Synchronization `sync_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ct_helper, assert.hrl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ranch.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.736)
- **Top Global Matches:** file_cluster_0: 8.736, file_cluster_16: 9.242, file_cluster_15: 9.252
- **Magnitude:** 778.92 | **LOC:** 994 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); blast radius 115.375; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (78.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_transport_opt` **(Defensive Guards)** (Impact: 56.3)
  * `start_listener` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `log` **(Defensive Guards)** (Impact: 27.8)
  * `trace_acceptors_run` **(Defensive Guards)** (Impact: 23.9)
  * `do_acceptor` **(Defensive Guards)** (Impact: 18.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 115.375
  * `Betweenness (structural):` 0.002007 | `Closeness (structural):` 0.141402
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/ranch_proxy_header.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.06)
- **Top Global Matches:** file_cluster_4: 7.06, file_cluster_15: 8.03, file_cluster_16: 9.058
- **Magnitude:** 571.14 | **LOC:** 1588 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 7.5; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_tlv` **(Defensive Guards)** (Impact: 50.7)
  * `header` **(Compute Cores)** (Impact: 35.7)
  * `parse_v2` **(Defensive Guards)** (Impact: 28.5)
    * *Intent:* %% Binary header format (version 2). %% LOCAL.
  * `to_connection_info` **(Compute Cores)** (Impact: 27.1)
  * `parse_v2` **(Many-Argument Workhorses)** (Impact: 24.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 200`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 157`, Test Assertions `test: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.5
  * `Betweenness (structural):` 0.000164 | `Closeness (structural):` 0.018018
  * `Imports (Out-Degree: 1):` assert.hrl
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/ranch_conns_sup.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.164)
- **Top Global Matches:** file_cluster_4: 8.164, file_cluster_15: 8.672, file_cluster_16: 9.139
- **Magnitude:** 304.66 | **LOC:** 505 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 169.499; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loop` **(I/O & Config Routines)** (Impact: 49.5)
  * `active_connections` **(Defensive Guards)** (Impact: 13.7)
    * *Intent:* %% We can't make the above assumptions here. This function might be %% called from anywhere.
  * `wait_children` **(Compute Cores)** (Impact: 13.6)
  * `merge_alarms` **(Compute Cores)** (Impact: 12.7)
  * `trigger_alarm` **(Compute Cores)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Async & Concurrency `concurrency: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 169.499
  * `Betweenness (structural):` 8.2e-05 | `Closeness (structural):` 0.085586
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/ranch_server.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.666)
- **Top Global Matches:** file_cluster_0: 8.666, file_cluster_13: 9.721, file_cluster_16: 9.982
- **Magnitude:** 293.54 | **LOC:** 374 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **1**; blast radius 135.484; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Mutation Surface (formerly State Flux) (98.4%), Complexity Load (formerly Cognitive Load) (81.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_call` **(Compute Cores)** (Impact: 28.2)
  * `handle_info` **(Compute Cores)** (Impact: 14.8)
  * `code_change` **(Defensive Guards)** (Impact: 12.9)
  * `get_proxy_opts` **(Compute Cores)** (Impact: 10.6)
  * `set_monitored_process` **(Many-Argument Workhorses)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* Async & Concurrency `concurrency: 15`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 135.484
  * `Betweenness (structural):` 0.000205 | `Closeness (structural):` 0.098553
  * `Imports (Out-Degree: 1):` gen_server
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/ranch_tcp.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.793)
- **Top Global Matches:** file_cluster_0: 8.793, file_cluster_13: 9.856, file_cluster_16: 10.322
- **Magnitude:** 242.5 | **LOC:** 332 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.2%), Test Surface (formerly Verification) (2.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sendfile` **(Defensive Guards)** (Impact: 45.5)
  * `recv_proxy_header` **(Defensive Guards)** (Impact: 16.4)
  * `recv_proxy_rest` **(Defensive Guards)** (Impact: 14.6)
    * *Intent:* %% A version 2 header's length is in its first 16 bytes. A client %% certificate can make the header...
  * `parse_proxy_header` **(Defensive Guards)** (Impact: 14.6)
  * `cleanup` **(Defensive Guards)** (Impact: 4.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 14`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` file.hrl, ranch_transport
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ranch_ssl.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.385)
- **Top Global Matches:** file_cluster_0: 8.385, file_cluster_13: 9.453, file_cluster_16: 10.075
- **Magnitude:** 237.06 | **LOC:** 405 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.634; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (11.8%), Test Surface (formerly Verification) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listen` **(Defensive Guards)** (Impact: 13.5)
  * `handshake` **(Defensive Guards)** (Impact: 10.4)
  * `prepare_socket_opts` **(Compute Cores)** (Impact: 9.6)
  * `handshake_continue` **(Defensive Guards)** (Impact: 8.3)
  * `unsupported_tls_version_options` **(Compute Cores)** (Impact: 7.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 68`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.634
  * `Betweenness (structural):` 8.2e-05 | `Closeness (structural):` 0.009009
  * `Imports (Out-Degree: 2):` file.hrl, ranch_transport
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/ranch_transport.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.048)
- **Top Global Matches:** file_cluster_8: 13.048, file_cluster_6: 14.51, file_cluster_4: 21.099
- **Magnitude:** 161.14 | **LOC:** 167 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 13.626; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.2%), Test Surface (formerly Verification) (3.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sendfile` **(Defensive Guards)** (Impact: 52.1)
  * `sendfile_loop` **(Defensive Guards)** (Impact: 27.5)
  * `chunk_size` **(Defensive Guards)** (Impact: 9.0)
  * `read_size` **(Parameter Forwarders)** (Impact: 4.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.046332
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `test/proxy_header_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.033)
- **Top Global Matches:** file_cluster_15: 7.033, file_cluster_10: 7.502, file_cluster_11: 7.976
- **Magnitude:** 156.74 | **LOC:** 558 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (31.3%), Complexity Load (formerly Cognitive Load) (4.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `trusted_proxy_set_transport_options` **(Defensive Guards)** (Impact: 14.3)
  * `do_proxy_result` **(Defensive Guards)** (Impact: 14.3)
  * `do_proxy_header_ssl` **(Defensive Guards)** (Impact: 10.0)
  * `do_proxy_header_tcp` **(Defensive Guards)** (Impact: 9.9)
  * `trusted_proxy_ssl` **(Defensive Guards)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* File & Network I/O `io: 35`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/ranch_listen_error_transport.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.567)
- **Top Global Matches:** file_cluster_0: 8.567, file_cluster_13: 10.115, file_cluster_16: 11.148
- **Magnitude:** 140.78 | **LOC:** 192 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (3.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format_error` **(Annotated & Test Methods)** (Impact: 3.0)
  * `sendfile` **(Parameter Forwarders)** (Impact: 2.5)
  * `connect` **(Defensive Guards)** (Impact: 2.3)
  * `sendfile` **(Annotated & Test Methods)** (Impact: 2.3)
  * `handshake` **(Annotated & Test Methods)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ranch_transport
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/ranch_erlang_transport.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.592)
- **Top Global Matches:** file_cluster_0: 8.592, file_cluster_13: 10.179, file_cluster_16: 11.18
- **Magnitude:** 138.0 | **LOC:** 175 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (18.5%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sendfile` **(Defensive Guards)** (Impact: 10.0)
  * `accept` **(Defensive Guards)** (Impact: 3.6)
  * `connect` **(Defensive Guards)** (Impact: 2.3)
  * `sendfile` **(Annotated & Test Methods)** (Impact: 2.3)
  * `handshake` **(Defensive Guards)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ranch_transport
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/ranch_accept_error_transport.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.614)
- **Top Global Matches:** file_cluster_0: 8.614, file_cluster_13: 10.18, file_cluster_16: 11.203
- **Magnitude:** 135.2 | **LOC:** 176 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sendfile` **(Defensive Guards)** (Impact: 10.0)
  * `connect` **(Defensive Guards)** (Impact: 2.3)
  * `sendfile` **(Annotated & Test Methods)** (Impact: 2.3)
  * `handshake` **(Defensive Guards)** (Impact: 2.1)
  * `handshake_continue` **(Annotated & Test Methods)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ranch_transport
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/sendfile_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.005)
- **Top Global Matches:** file_cluster_15: 7.005, file_cluster_11: 7.429, file_cluster_10: 7.992
- **Magnitude:** 103.92 | **LOC:** 335 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (78.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_per_group` **(Compute Cores)** (Impact: 11.1)
  * `recv_send_trace` **(Defensive Guards)** (Impact: 10.9)
  * `result` **(Defensive Guards)** (Impact: 7.5)
  * `sockets` **(Defensive Guards)** (Impact: 6.7)
    * *Intent:* %% Internal.
  * `ssl_chunk_size` **(Defensive Guards)** (Impact: 5.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 30`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ranch_acceptors_sup.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.426)
- **Top Global Matches:** file_cluster_0: 8.426, file_cluster_15: 8.752, file_cluster_16: 8.837
- **Magnitude:** 94.28 | **LOC:** 149 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 5.323; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.4%), Concurrency Surface (formerly Concurrency) (43.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start_listen_socket` **(Defensive Guards)** (Impact: 16.3)
  * `hide_socket_opts` **(Defensive Guards)** (Impact: 13.8)
  * `start_listen_sockets` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `format_error` **(Compute Cores)** (Impact: 10.9)
    * *Intent:* %% Handling of no_cert really should be done in ranch_ssl. We leave it here for %% backwards compati...
  * `init` **(Defensive Guards)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009009
  * `Imports (Out-Degree: 2):` supervisor
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/upgrade_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.236)
- **Top Global Matches:** file_cluster_15: 6.236, file_cluster_11: 7.256, file_cluster_13: 8.18
- **Magnitude:** 70.68 | **LOC:** 261 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.4%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_build_relup` **(Type Conversions)** (Impact: 8.2)
    * *Intent:* %% Remove Ranch and rebuild, this time generating a relup.
  * `do_find_make_cmd` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* %% Find GNU Make.
  * `do_require_permanent` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* %% The release script prints this only after make_permanent succeeds. %% Without the check, a failed...
  * `upgrade_ranch_one_conn` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* %% Tests.
  * `do_upgrade_ranch_one_conn` **(I/O & Config Routines)** (Impact: 4.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* File & Network I/O `io: 14`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/tcp_reverse/src/reverse_protocol.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.109)
- **Top Global Matches:** file_cluster_16: 7.109, file_cluster_11: 7.154, file_cluster_15: 7.543
- **Magnitude:** 59.74 | **LOC:** 88 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (46.0%), Complexity Load (formerly Cognitive Load) (17.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connected` **(Defensive Guards)** (Impact: 21.2)
  * `terminate` **(Defensive Guards)** (Impact: 8.4)
  * `reverse_binary` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* %% Internal.
  * `code_change` **(Defensive Guards)** (Impact: 2.3)
  * `start_link` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* %% API.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` gen_statem, ranch_protocol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/transport_capabilities_protocol.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.943)
- **Top Global Matches:** file_cluster_9: 7.943, file_cluster_16: 8.213, file_cluster_11: 9.0
- **Magnitude:** 50.94 | **LOC:** 60 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (27.7%), Complexity Load (formerly Cognitive Load) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check` **(Defensive Guards)** (Impact: 27.4)
  * `loop` **(Defensive Guards)** (Impact: 12.9)
  * `start_link` **(Defensive Guards)** (Impact: 2.1)
  * `init` **(Defensive Guards)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ranch_protocol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ranch_acceptor.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.063)
- **Top Global Matches:** file_cluster_0: 9.063, file_cluster_16: 9.559, file_cluster_13: 9.712
- **Magnitude:** 50.9 | **LOC:** 77 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (90.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.9%), Test Surface (formerly Verification) (2.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loop` **(Defensive Guards)** (Impact: 26.0)
  * `flush` **(Defensive Guards)** (Impact: 4.7)
  * `init` **(Parameter Forwarders)** (Impact: 2.8)
  * `start_link` **(Defensive Guards)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/shutdown_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.575)
- **Top Global Matches:** file_cluster_11: 7.575, file_cluster_15: 7.95, file_cluster_13: 8.219
- **Magnitude:** 49.78 | **LOC:** 157 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 9.988; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `infinity_trap_exit` **(Defensive Guards)** (Impact: 5.7)
  * `timeout_trap_exit` **(Defensive Guards)** (Impact: 5.7)
  * `brutal_kill` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* %% Tests.
  * `infinity` **(Defensive Guards)** (Impact: 3.7)
  * `timeout` **(Defensive Guards)** (Impact: 3.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 8`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.988
  * `Betweenness (structural):` 0.000737 | `Closeness (structural):` 0.027027
  * `Imports (Out-Degree: 1):` ct_helper
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/ranch_server_proxy.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.77)
- **Top Global Matches:** file_cluster_0: 8.77, file_cluster_13: 9.946, file_cluster_16: 10.674
- **Magnitude:** 45.08 | **LOC:** 68 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.4%), Test Surface (formerly Verification) (2.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wait_ranch_server` **(Defensive Guards)** (Impact: 9.0)
  * `init` **(Defensive Guards)** (Impact: 6.0)
  * `handle_info` **(Annotated & Test Methods)** (Impact: 3.7)
  * `handle_call` **(Annotated & Test Methods)** (Impact: 2.1)
  * `code_change` **(Defensive Guards)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` gen_server
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/stampede_SUITE.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.125)
- **Top Global Matches:** file_cluster_15: 7.125, file_cluster_10: 7.294, file_cluster_11: 7.496
- **Magnitude:** 44.36 | **LOC:** 185 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_per_group` **(Compute Cores)** (Impact: 9.2)
  * `do_connect` **(Defensive Guards)** (Impact: 4.7)
  * `do_log` **(Defensive Guards)** (Impact: 3.1)
  * `stampede_embedded` **(Defensive Guards)** (Impact: 2.9)
  * `stampede_ssl` **(Defensive Guards)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ct_helper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/proxy_header_result.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.681)
- **Top Global Matches:** file_cluster_16: 7.681, file_cluster_11: 8.105, file_cluster_15: 8.54
- **Magnitude:** 30.22 | **LOC:** 36 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (90.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (10.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recv_peer` **(Defensive Guards)** (Impact: 10.5)
  * `init` **(Defensive Guards)** (Impact: 8.6)
  * `start_link` **(Defensive Guards)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ranch_protocol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/remove_conn_and_wait_protocol.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.034)
- **Top Global Matches:** file_cluster_16: 8.034, file_cluster_15: 8.212, file_cluster_11: 8.28
- **Magnitude:** 29.9 | **LOC:** 32 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Defensive Guards)** (Impact: 14.0)
  * `start_link` **(Defensive Guards)** (Impact: 4.3)
  * `remove_connection` **(Parameter Forwarders)** (Impact: 3.7)
    * *Intent:* %% `self` keeps the worker tests on remove_connection/1. %% A pid is the supervised parent and uses ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ranch_protocol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/batch_echo_protocol.erl` (ERLANG | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.115)
- **Top Global Matches:** file_cluster_16: 7.115, file_cluster_11: 7.732, file_cluster_15: 8.072
- **Magnitude:** 25.42 | **LOC:** 31 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 4.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loop` **(Many-Argument Workhorses)** (Impact: 14.2)
  * `init` **(Defensive Guards)** (Impact: 2.2)
  * `start_link` **(Defensive Guards)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.39
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ranch_protocol
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/ranch_crc32c.erl` (ERLANG) | Magnitude: 20.66 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Explicit Casts & Conversions (explicit_casts: 6), Bitwise Operations (bitwise_ops: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `examples/tcp_reverse/src/reverse_protocol.erl` (ERLANG) | Magnitude: 59.74 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Branches & Conditionals (branch: 16), Calls & Signatures With Arguments (args: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `erlang.mk` -> **Loïc Hoguin** (100.0% isolated ownership) | Magnitude: 1703.92
- `test/acceptor_SUITE.erl` -> **Loïc Hoguin** (100.0% isolated ownership) | Magnitude: 864.6
- `src/ranch.erl` -> **Loïc Hoguin** (100.0% isolated ownership) | Magnitude: 778.92
- `src/ranch_proxy_header.erl` -> **Loïc Hoguin** (100.0% isolated ownership) | Magnitude: 571.14
- `src/ranch_conns_sup.erl` -> **Loïc Hoguin** (100.0% isolated ownership) | Magnitude: 304.66

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/ranch_server.erl` -> **Severity: 0.02** (Bridge: 0.0002 * Flux: 98.4091%)
- `src/ranch.erl` -> **Severity: 0.019** (Bridge: 0.002 * Flux: 9.4577%)
- `src/ranch_conns_sup.erl` -> **Severity: 0.003** (Bridge: 0.0001 * Flux: 35.1284%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/ranch.erl` -> **Severity: 5.575** (Embedded: 0.1414 * Error Risk: 39.4272%)
- `src/ranch_server.erl` -> **Severity: 5.448** (Embedded: 0.0986 * Error Risk: 55.2783%)
- `src/ranch_conns_sup.erl` -> **Severity: 4.097** (Embedded: 0.0856 * Error Risk: 47.8736%)
- `erlang.mk` -> **Severity: 1.288** (Embedded: 0.027 * Error Risk: 47.64%)
- `src/ranch_acceptors_sup.erl` -> **Severity: 0.4** (Embedded: 0.009 * Error Risk: 44.4262%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/ranch_conns_sup.erl` -> **Severity: 16949.9** (Blast Radius: 169.499 * Doc Risk: 100.0%)
- `src/ranch_server.erl` -> **Severity: 13548.4** (Blast Radius: 135.484 * Doc Risk: 100.0%)
- `src/ranch.erl` -> **Severity: 11537.5** (Blast Radius: 115.375 * Doc Risk: 100.0%)
- `erlang.mk` -> **Severity: 1558.5** (Blast Radius: 15.585 * Doc Risk: 100.0%)
- `src/ranch_transport.erl` -> **Severity: 1362.6** (Blast Radius: 13.626 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2632 call pairs -- scoped 18.3%, unique 8.4%, ambiguous 18.1%, external 55.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| erlang | 2478 | 19.4% | 8.9% | 19.2% | 52.4% |
| makefile | 154 | 0.6% | 0.0% | 0.0% | 99.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 51 source files by call graph, 0 headers by include count, 61 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/ranch.erl` | 15 | 98 | 109 |
| `src/ranch_server.erl` | 8 | 54 | 62 |
| `src/ranch_conns_sup.erl` | 3 | 3 | 16 |
| `src/ranch_proxy_header.erl` | 2 | 13 | 62 |
| `src/ranch_acceptors_sup.erl` | 1 | 1 | 6 |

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
