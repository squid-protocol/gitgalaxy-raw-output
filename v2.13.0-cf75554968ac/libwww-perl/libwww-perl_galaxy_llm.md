# ARCHITECTURAL_BRIEF: libwww-perl
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/libwww-perl/libwww-perl.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 87 analyzed artifact(s), 9011 LOC.
- **Load-bearing artifact:** `lib/LWP/UserAgent.pm` -- 42 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/LWP/UserAgent.pm` -- pulls in 22 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/LWP/UserAgent.pm` at magnitude 1086.18 (structural weight, not risk).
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
| Total Artifacts | 100 |
| Analyzed Artifacts (Scanned) | 87 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 13 |
| Total LOC | 9011 |
| Volatility Index | 0.034 |
| % Scanned of codebase = | 87.0% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3194 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5705 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8706 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 77 | 8787 | 88.5% |
| YAML | 4 | 218 | 4.6% |
| MARKDOWN | 3 | 0 | 3.4% |
| SHELL | 2 | 6 | 2.3% |
| PLAINTEXT | 1 | 0 | 1.1% |

## 4.1 SOURCE ENCODINGS
All 87 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 46%, Data / Markup / Trivial 14%, Many-Argument Workhorses Files 11%, Parameter Forwarders Files 11%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 83 | 95.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 4.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 13*

**Composition by Extension & Reason:**
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.pm`: 1x Excluded (ignored directory: Dist), 1x Excluded (ignored directory: Debug)
- `.json`: 1x Excluded (Static Asset Blob without Intent: 1050 LOC)
- `.ssl`: 1x Excluded (Unsupported Extension: '.SSL')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.pl_dist`: 1x Excluded (Unsupported Extension: '.pl_dist')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.3 | 16.0 | 6.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 67.6 | 34.4 | 47.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.9 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 11.6 | 2.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 45.8 | 31.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 52.6 | 1.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.8 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 16.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 185 | 34 | 4 | `lib/LWP/UserAgent.pm` |
| cleanup | 26 | 14 | 1 | `t/local/http.t` |
| guards | 192 | 74 | 2 | `lib/LWP/UserAgent.pm` |
| danger | 170 | 30 | 7 | `lib/LWP/UserAgent.pm` |
| concurrency | 6 | 4 | 0 | `lib/LWP/RobotUA.pm` |
| connectivity | 185 | 38 | 7 | `lib/LWP/UserAgent.pm` |
| io | 338 | 61 | 7 | `lib/LWP/UserAgent.pm` |
| crypto | 0 | 0 | 0 | - |
| ipc | 5 | 4 | 0 | `bin/lwp-request` |
| time | 30 | 14 | 1 | `lib/LWP/UserAgent.pm` |
| serialization | 0 | 0 | 0 | - |
| regex | 244 | 39 | 6 | `lib/LWP/UserAgent.pm` |
| events | 10 | 4 | 0 | `lib/LWP/UserAgent.pm` |
| tests | 367 | 40 | 9 | `t/local/http.t` |
| docs | 27 | 17 | 1 | `.github/workflows/dzil-build-and-test.yml` |
| debt | 158 | 33 | 5 | `t/local/http.t` |
| mutation | 817 | 72 | 20 | `lib/LWP/UserAgent.pm` |
| dead_code | 36 | 24 | 1 | `t/local/httpsub.t` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 13 | 7 | 0 | `bin/lwp-download` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lib/LWP/UserAgent.pm` (Hits: 85)
- `lib/LWP/Protocol/http.pm` (Hits: 34)
- `t/base/ua.t` (Hits: 22)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **UserAgent.pm** (`lib/LWP/UserAgent.pm`) — 42 inbound connections
2. **LWP.pm** (`lib/LWP.pm`) — 4 inbound connections
3. **Simple.pm** (`lib/LWP/Simple.pm`) — 4 inbound connections
4. **Protocol.pm** (`lib/LWP/Protocol.pm`) — 3 inbound connections
5. **RobotUA.pm** (`lib/LWP/RobotUA.pm`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **UserAgent.pm** (`lib/LWP/UserAgent.pm`) — 22 outbound dependencies
2. **lwp-request** (`bin/lwp-request`) — 16 outbound dependencies
3. **http.t** (`t/local/http.t`) — 13 outbound dependencies
4. **lwp-download** (`bin/lwp-download`) — 12 outbound dependencies
5. **ua.t** (`t/robot/ua.t`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `request` **(Many-Argument Workhorses)** (@ `lib/LWP/Protocol/http.pm`) -> Impact: **378.6** | LOC: 373
- `daemonize` **(Many-Argument Workhorses)** (@ `t/local/http.t`) -> Impact: **258.4** | LOC: 213
- `request` **(Many-Argument Workhorses)** (@ `lib/LWP/Protocol/ftp.pm`) -> Impact: **211.9** | LOC: 322
- `request` **(Many-Argument Workhorses)** (@ `lib/LWP/Protocol/mailto.pm`) -> Impact: **105.5** | LOC: 150
- `request` **(Many-Argument Workhorses)** (@ `lib/LWP/Protocol/nntp.pm`) -> Impact: **91.3** | LOC: 133
- `new` **(Many-Argument Workhorses)** (@ `lib/LWP/UserAgent.pm`) -> Impact: **86.0** | LOC: 127
- `request` **(Many-Argument Workhorses)** (@ `lib/LWP/UserAgent.pm`) -> Impact: **85.3** | LOC: 139
- `request` **(Many-Argument Workhorses)** (@ `lib/LWP/Protocol/gopher.pm`) -> Impact: **82.9** | LOC: 123
- `authenticate` **(Many-Argument Workhorses)** (@ `lib/LWP/Authen/Ntlm.pm`) -> Impact: **64.0** | LOC: 80
- `authenticate` **(Many-Argument Workhorses)** (@ `lib/LWP/Authen/Basic.pm`) -> Impact: **54.6** | LOC: 53

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/LWP` | 8 | 1681.96 | 32.11% | 15.73% |
| `lib/LWP/Protocol` | 10 | 1520.88 | 42.81% | 34.4% |
| `t/local` | 8 | 540.24 | 6.43% | 17.22% |
| `lib/LWP/Authen` | 3 | 250.3 | 45.91% | 19.36% |
| `__monolith__` | 9 | 203.42 | 5.9% | 1.61% |
| `t/base` | 7 | 183.68 | 9.94% | 0.0% |
| `bin` | 4 | 176.24 | 19.7% | 2.34% |
| `xt/author/live/jigsaw` | 9 | 132.4 | 3.84% | 8.39% |
| `xt/author/net` | 7 | 117.28 | 7.5% | 0.0% |
| `t/robot` | 2 | 108.08 | 24.2% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `t/local/httpsub.t` -> **99.9788%** Exposure
- `lib/LWP/Protocol/file.pm` -> **74.4868%** Exposure
- `lib/LWP/Protocol.pm` -> **49.7407%** Exposure
- `lib/LWP/Protocol/gopher.pm` -> **47.985%** Exposure
- `lib/LWP/Protocol/data.pm` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/LWP/Authen/Digest.pm` -> **100.0%** Exposure
- `lib/LWP/Protocol/http.pm` -> **99.9998%** Exposure
- `t/base/ua.t` -> **99.9981%** Exposure
- `lib/LWP/Protocol.pm` -> **99.9916%** Exposure
- `lib/LWP/Protocol/nntp.pm` -> **99.9914%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `t/local/httpsub.t` -> **8** Orphaned Functions | **0** Duplicates
- `lib/LWP/Protocol/http.pm` -> **2** Orphaned Functions | **0** Duplicates
- `bin/lwp-request` -> **1** Orphaned Functions | **0** Duplicates
- `lib/LWP/Authen/Basic.pm` -> **1** Orphaned Functions | **0** Duplicates
- `lib/LWP/Authen/Digest.pm` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `450` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/LWP/UserAgent.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.032)
- **Top Global Matches:** file_cluster_4: 6.032, file_cluster_6: 9.771, file_cluster_15: 11.763
- **Magnitude:** 1086.18 | **LOC:** 2257 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **22**; blast radius 265.951; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 86.0)
  * `request` **(Many-Argument Workhorses)** (Impact: 85.3)
  * `send_request` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `_process_colonic_headers` **(Defensive Guards)** (Impact: 36.5)
  * `env_proxy` **(Compute Cores)** (Impact: 30.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 107 instances
* *Manual Memory Allocation (weighted view):* 20
* *State Mutation (weighted view):* 331
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 373`, Structural Keywords (return/def/void/export) `structural_boundaries: 616`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 117`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 85`, Public / Exported Surface `api: 47`, Imports & Includes `import: 70`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 265.951
  * `Betweenness (structural):` 0.025855 | `Closeness (structural):` 0.498547
  * `Imports (Out-Degree: 4):` Carp, Encode, Encode::Locale, File::Copy, File::Temp, HTML::HeadParser, HTTP::Config, HTTP::Date...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `lib/LWP/Protocol/http.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.922)
- **Top Global Matches:** file_cluster_4: 6.922, file_cluster_6: 10.805, file_cluster_15: 11.734
- **Magnitude:** 615.8 | **LOC:** 522 | **CtrlFlow:** 34.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 378.6)
  * `_new_socket` **(Many-Argument Workhorses)** (Impact: 24.4)
  * `_fixup_header` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `hlist_remove` **(Compute Cores)** (Impact: 7.3)
  * `_get_sock_info` **(Parameter Forwarders)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 52 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 54`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 8`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HTTP::Response, HTTP::Status, Net::HTTP, URI::Escape, bytes, content, parent, strict...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/local/http.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.223)
- **Top Global Matches:** file_cluster_6: 8.223, file_cluster_4: 9.573, file_cluster_15: 15.972
- **Magnitude:** 421.58 | **LOC:** 749 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 5.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.6%), Guard Balance (formerly Safety Score) (51.0%), Complexity Load (formerly Cognitive Load) (28.0%), Connectivity (formerly Api Exposure) (7.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `daemonize` **(Many-Argument Workhorses)** (Impact: 258.4)
  * `_test` **(I/O & Config Routines)** (Impact: 27.6)
  * `get_basic_credentials` **(Parameter Forwarders)** (Impact: 7.1)
  * `get_basic_credentials` **(Parameter Forwarders)** (Impact: 7.1)
  * `get_basic_credentials` **(Parameter Forwarders)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 17 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 53`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 10`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 94`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Config, FindBin, HTTP::Cookies, HTTP::Daemon, HTTP::Request, LWP::UserAgent, Test::Fatal, Test::More...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/Protocol/ftp.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.11)
- **Top Global Matches:** file_cluster_4: 7.11, file_cluster_6: 7.561, file_cluster_15: 13.658
- **Magnitude:** 353.02 | **LOC:** 556 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.1%), Guard Balance (formerly Safety Score) (61.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 211.9)
  * `_connect` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `new` **(Compute Cores)** (Impact: 5.1)
  * `home` **(Parameter Forwarders)** (Impact: 3.9)
  * `http_server` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 29`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Carp, File::Listing, HTTP::Negotiate, HTTP::Response, HTTP::Status, LWP::MediaTypes, parent, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/Protocol.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.067)
- **Top Global Matches:** file_cluster_4: 8.067, file_cluster_6: 8.491, file_cluster_15: 14.358
- **Magnitude:** 176.22 | **LOC:** 327 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 66.506; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.7%), Guard Balance (formerly Safety Score) (61.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collect` **(Many-Argument Workhorses)** (Impact: 53.8)
  * `implementor` **(Defensive Guards)** (Impact: 21.2)
  * `collect_once` **(Callbacks & Closures)** (Impact: 4.5)
  * `request` **(Defensive Guards)** (Impact: 2.9)
  * `new` **(Type Conversions)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 25`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 66.506
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.279517
  * `Imports (Out-Degree: 0):` Carp, HTTP::Response, HTTP::Status, Scalar::Util, Try::Tiny, parent, strict
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/LWP/ConnCache.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.072)
- **Top Global Matches:** file_cluster_15: 6.072, file_cluster_10: 7.872, file_cluster_11: 7.946
- **Magnitude:** 170.16 | **LOC:** 351 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 64.211; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drop` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `enforce_limits` **(Compute Cores)** (Impact: 23.7)
  * `withdraw` **(Compute Cores)** (Impact: 10.6)
  * `get_connections` **(Compute Cores)** (Impact: 9.1)
  * `new` **(Type Conversions)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 64.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.276855
  * `Imports (Out-Degree: 0):` Carp, strict
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/LWP/Protocol/mailto.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.383)
- **Top Global Matches:** file_cluster_1: 4.383, file_cluster_3: 48.115, file_cluster_8: 69.989
- **Magnitude:** 149.68 | **LOC:** 185 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%), Complexity Load (formerly Cognitive Load) (51.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 105.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Carp, HTTP::Request, HTTP::Response, HTTP::Status, Mail::Internet, parent, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/Protocol/gopher.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.105)
- **Top Global Matches:** file_cluster_8: 6.105, file_cluster_6: 17.25, file_cluster_3: 19.54
- **Magnitude:** 146.3 | **LOC:** 214 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 82.9)
  * `gopher2url` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `menu2html` **(Compute Cores)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HTTP::Response, HTTP::Status, IO::Select, IO::Socket, parent, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/RobotUA.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.811)
- **Top Global Matches:** file_cluster_15: 5.811, file_cluster_16: 8.167, file_cluster_9: 8.169
- **Magnitude:** 139.84 | **LOC:** 313 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 19.17; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simple_request` **(Many-Argument Workhorses)** (Impact: 25.5)
  * `new` **(Defensive Guards)** (Impact: 16.0)
    * *Intent:* # # Additional attributes in addition to those found in LWP::UserAgent: # # $self->{'delay'} Require...
  * `host_wait` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* *host_count = \&no_visits; # backwards compatibility with LWP-5.02
  * `no_visits` **(Parameter Forwarders)** (Impact: 3.7)
  * `agent` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.17
  * `Betweenness (structural):` 0.002052 | `Closeness (structural):` 0.034884
  * `Imports (Out-Degree: 1):` Carp, HTTP::Date, HTTP::Request, HTTP::Response, HTTP::Status, WWW::RobotRules, parent, strict
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/LWP/Protocol/nntp.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.749)
- **Top Global Matches:** file_cluster_1: 4.749, file_cluster_3: 48.151, file_cluster_8: 70.012
- **Magnitude:** 125.34 | **LOC:** 151 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.8%), Guard Balance (formerly Safety Score) (61.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 91.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HTTP::Response, HTTP::Status, Net::NNTP, parent, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bin/lwp-request` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.992)
- **Top Global Matches:** file_cluster_15: 6.992, file_cluster_11: 7.331, file_cluster_9: 7.858
- **Magnitude:** 106.56 | **LOC:** 566 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 5.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Guard Balance (formerly Safety Score) (58.8%), Complexity Load (formerly Cognitive Load) (34.5%), Debt Markers (formerly Tech Debt) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `show` **(Compute Cores)** (Impact: 12.5)
  * `get_basic_credentials` **(Compute Cores)** (Impact: 11.2)
  * `new` **(Interface Declarations)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Encode, Encode::Locale, Getopt::Long, HTML::FormatPS, HTML::FormatText, HTML::Parse, HTTP::Date, HTTP::Status...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/Authen/Ntlm.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.78)
- **Top Global Matches:** file_cluster_1: 4.78, file_cluster_3: 48.151, file_cluster_8: 70.011
- **Magnitude:** 87.5 | **LOC:** 184 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `authenticate` **(Many-Argument Workhorses)** (Impact: 64.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Authen::NTLM, MIME::Base64, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/Authen/Basic.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.481)
- **Top Global Matches:** file_cluster_15: 6.481, file_cluster_11: 7.196, file_cluster_16: 8.02
- **Magnitude:** 83.52 | **LOC:** 87 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `authenticate` **(Many-Argument Workhorses)** (Impact: 54.6)
  * `auth_header` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `add_path` **(Parameter Forwarders)** (Impact: 2.0)
  * `_reauth_requested` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Encode, MIME::Base64, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/Authen/Digest.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.93)
- **Top Global Matches:** file_cluster_9: 6.93, file_cluster_15: 8.568, file_cluster_16: 8.658
- **Magnitude:** 79.28 | **LOC:** 81 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (72.1%), Guard Balance (formerly Safety Score) (67.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `auth_header` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `_reauth_requested` **(Many-Argument Workhorses)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Digest::MD5, parent, strict
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.024)
- **Top Global Matches:** file_cluster_2: 3.024, file_cluster_17: 5.063, file_cluster_13: 5.43
- **Magnitude:** 74.96 | **LOC:** 670 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 71.096; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.6%), Guard Balance (formerly Safety Score) (55.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Complexity Load (formerly Cognitive Load) (16.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 17`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 71.096
  * `Betweenness (structural):` 0.000821 | `Closeness (structural):` 0.282006
  * `Imports (Out-Degree: 1):` LWP::UserAgent
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/LWP/Protocol/file.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.88)
- **Top Global Matches:** file_cluster_1: 4.88, file_cluster_3: 48.152, file_cluster_8: 70.006
- **Magnitude:** 72.7 | **LOC:** 148 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (74.5%), Guard Balance (formerly Safety Score) (56.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 50.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HTML::Entities, HTTP::Date, HTTP::Request, HTTP::Response, HTTP::Status, LWP::MediaTypes, URI::Escape, parent...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/base/ua.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.478)
- **Top Global Matches:** file_cluster_13: 6.478, file_cluster_2: 6.748, file_cluster_10: 6.897
- **Magnitude:** 71.2 | **LOC:** 207 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 5.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (48.6%), Complexity Load (formerly Cognitive Load) (44.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* State Mutation `state_mutation: 39`
* *Architecture:* File & Network I/O `io: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` HTTP::Request, LWP::UserAgent, Test::More, strict, undef, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bin/lwp-download` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.276)
- **Top Global Matches:** file_cluster_15: 6.276, file_cluster_2: 7.158, file_cluster_11: 7.921
- **Magnitude:** 55.42 | **LOC:** 336 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 5.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.7%), Guard Balance (formerly Safety Score) (59.5%), Complexity Load (formerly Cognitive Load) (23.2%), Connectivity (formerly Api Exposure) (4.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fduration` **(Type Conversions)** (Impact: 6.6)
  * `fbytes` **(Type Conversions)** (Impact: 6.3)
  * `show` **(Parameter Forwarders)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Encode, Encode::Locale, Fcntl, File::Spec, Getopt::Long, HTTP::Date, LWP::MediaTypes, LWP::UserAgent...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/robot/ua-get.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.001)
- **Top Global Matches:** file_cluster_11: 8.001, file_cluster_15: 8.404, file_cluster_10: 8.612
- **Magnitude:** 54.16 | **LOC:** 149 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 5.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.9%), Guard Balance (formerly Safety Score) (59.0%), Complexity Load (formerly Cognitive Load) (23.9%), Connectivity (formerly Api Exposure) (4.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `daemonize` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `_test` **(I/O & Config Routines)** (Impact: 8.0)
  * `url` **(Interface Declarations)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Config, FindBin, HTTP::Daemon, LWP::RobotUA, Test::More, URI, strict, utf8...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lwpcook.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.85)
- **Top Global Matches:** file_cluster_2: 4.85, file_cluster_13: 5.141, file_cluster_17: 6.296
- **Magnitude:** 54.14 | **LOC:** 311 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Guard Balance (formerly Safety Score) (56.7%), Complexity Load (formerly Cognitive Load) (25.4%), Debt Markers (formerly Tech Debt) (14.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* State Mutation `state_mutation: 19`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 19`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/robot/ua.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.965)
- **Top Global Matches:** file_cluster_11: 7.965, file_cluster_15: 8.366, file_cluster_10: 8.586
- **Magnitude:** 53.92 | **LOC:** 146 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 5.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Guard Balance (formerly Safety Score) (59.8%), Complexity Load (formerly Cognitive Load) (24.5%), Connectivity (formerly Api Exposure) (4.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `daemonize` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `_test` **(I/O & Config Routines)** (Impact: 7.8)
  * `url` **(Interface Declarations)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Config, FindBin, HTTP::Daemon, HTTP::Request, LWP::RobotUA, Test::More, URI, strict...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/Debug.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.415)
- **Top Global Matches:** file_cluster_15: 6.415, file_cluster_11: 6.504, file_cluster_10: 7.957
- **Magnitude:** 50.16 | **LOC:** 113 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 5.4; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (58.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Complexity Load (formerly Cognitive Load) (34.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `level` **(I/O & Config Routines)** (Impact: 6.8)
  * `import` **(Compute Cores)** (Impact: 6.5)
  * `_log` **(Parameter Forwarders)** (Impact: 3.2)
  * `trace` **(Interface Declarations)** (Impact: 2.0)
  * `debug` **(Interface Declarations)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Carp, Exporter
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Changes` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 49.36 | **LOC:** 2468 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/LWP/Simple.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.208)
- **Top Global Matches:** file_cluster_15: 5.208, file_cluster_10: 6.63, file_cluster_2: 7.307
- **Magnitude:** 38.92 | **LOC:** 271 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 19.17; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Mutation Surface (formerly State Flux) (27.5%), Debt Markers (formerly Tech Debt) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `head` **(Compute Cores)** (Impact: 5.1)
  * `getprint` **(Callbacks & Closures)** (Impact: 5.0)
  * `get` **(Parameter Forwarders)** (Impact: 3.1)
  * `getstore` **(Parameter Forwarders)** (Impact: 2.1)
  * `mirror` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 9`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.17
  * `Betweenness (structural):` 0.001642 | `Closeness (structural):` 0.046512
  * `Imports (Out-Degree: 1):` Exporter, HTTP::Date, HTTP::Status, LWP::UserAgent, strict
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `t/local/httpsub.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.588)
- **Top Global Matches:** file_cluster_15: 5.588, file_cluster_11: 5.589, file_cluster_13: 7.373
- **Magnitude:** 33.56 | **LOC:** 93 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 5.4; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (47.9%), Mutation Surface (formerly State Flux) (21.3%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Type Conversions)** (Impact: 1.6)
  * `format_request` **(Parameter Forwarders)** (Impact: 1.6)
  * `syswrite` **(Parameter Forwarders)** (Impact: 1.6)
  * `read_response_headers` **(Parameter Forwarders)** (Impact: 1.6)
  * `read_entity_body` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.4
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` HTTP::Request, LWP::Protocol, LWP::UserAgent, Test::More, parent, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `t/local/httpsub.t` (PERL) | Magnitude: 33.56 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Public / Exported Surface (api: 13), Function Declarations (func_start: 11)
- `lib/LWP/Debug.pm` (PERL) | Magnitude: 50.16 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Branches & Conditionals (branch: 15), Global State (globals: 9)
- `lib/LWP/Protocol/loopback.pm` (PERL) | Magnitude: 8.34 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 8), Imports & Includes (import: 3), Public / Exported Surface (api: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `xt/author/live/jigsaw/auth-d.t` (PERL) | Magnitude: 6.0 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 15), Imports & Includes (import: 6), Defensive Checks (assert/try/guards) (safety: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/LWP/Protocol/http.pm` -> **Olaf Alders** (100.0% isolated ownership) | Magnitude: 615.8
- `lib/LWP/Protocol/ftp.pm` -> **Olaf Alders** (100.0% isolated ownership) | Magnitude: 353.02
- `lib/LWP/Protocol.pm` -> **Olaf Alders** (100.0% isolated ownership) | Magnitude: 176.22
- `lib/LWP/ConnCache.pm` -> **Olaf Alders** (100.0% isolated ownership) | Magnitude: 170.16
- `lib/LWP/Protocol/mailto.pm` -> **Olaf Alders** (100.0% isolated ownership) | Magnitude: 149.68

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/LWP/UserAgent.pm` -> **Severity: 2.574** (Bridge: 0.0259 * Flux: 99.5471%)
- `lib/LWP/RobotUA.pm` -> **Severity: 0.205** (Bridge: 0.0021 * Flux: 99.9657%)
- `lib/LWP.pm` -> **Severity: 0.074** (Bridge: 0.0008 * Flux: 89.6002%)
- `lib/LWP/Simple.pm` -> **Severity: 0.045** (Bridge: 0.0016 * Flux: 27.4596%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/LWP/UserAgent.pm` -> **Severity: 28.524** (Embedded: 0.4985 * Error Risk: 57.2151%)
- `lib/LWP/Protocol.pm` -> **Severity: 17.225** (Embedded: 0.2795 * Error Risk: 61.6227%)
- `lib/LWP/ConnCache.pm` -> **Severity: 16.438** (Embedded: 0.2769 * Error Risk: 59.3749%)
- `lib/LWP.pm` -> **Severity: 15.506** (Embedded: 0.282 * Error Risk: 54.9834%)
- `lib/LWP/Simple.pm` -> **Severity: 2.377** (Embedded: 0.0465 * Error Risk: 51.1109%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/LWP/UserAgent.pm` -> **Severity: 26595.1** (Blast Radius: 265.951 * Doc Risk: 100.0%)
- `lib/LWP/Protocol.pm` -> **Severity: 6650.6** (Blast Radius: 66.506 * Doc Risk: 100.0%)
- `lib/LWP/ConnCache.pm` -> **Severity: 6421.1** (Blast Radius: 64.211 * Doc Risk: 100.0%)
- `lib/LWP/Protocol/nogo.pm` -> **Severity: 6191.6** (Blast Radius: 61.916 * Doc Risk: 100.0%)
- `lib/LWP/RobotUA.pm` -> **Severity: 1917.0** (Blast Radius: 19.17 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1039 call pairs -- scoped 6.4%, unique 0.0%, ambiguous 4.2%, external 89.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 1038 | 6.4% | 0.0% | 4.2% | 89.4% |
| shell | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 37 source files by call graph, 0 headers by include count, 50 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/LWP/MemberMixin.pm` | 3 | 14 | 0 |
| `t/local/httpsub.t` | 2 | 2 | 0 |
| `lib/LWP/Protocol.pm` | 1 | 3 | 0 |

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
